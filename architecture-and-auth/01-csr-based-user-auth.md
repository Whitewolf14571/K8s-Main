# User Authentication via CSR + RBAC

## The problem this solves

By default, cluster-admin (via `kubectl`'s admin kubeconfig) is the only identity available. In a real team, you don't want every engineer sharing the admin credential — you want individual identities with scoped permissions, so access can be audited and revoked per person.

Kubernetes doesn't manage user accounts itself (no built-in user database). Instead, it trusts identities presented via client certificates signed by the cluster's own CA. So "creating a user" really means: generate a keypair, get the cluster CA to sign it, then bind that identity to permissions with RBAC.

## Step 1 — Generate a keypair and certificate request

```bash
openssl genrsa -out user.key 2048
openssl req -new -key user.key -out user.csr -subj "/CN=<username>/O=<group>"
```

`CN` becomes the Kubernetes username. `O` becomes the group — useful if you want to bind permissions to a group rather than one user at a time.

## Step 2 — Get the cluster CA to sign it

Kubernetes has a built-in `CertificateSigningRequest` API object. Submit the CSR (base64-encoded) as a cluster resource, then approve it:

```yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: <username>
spec:
  request: <base64-encoded CSR>
  signerName: kubernetes.io/kube-apiserver-client
  usages:
  - client auth
```

```bash
kubectl apply -f csr.yaml
kubectl certificate approve <username>
kubectl get csr <username> -o jsonpath='{.status.certificate}' | base64 --decode > user.crt
```

This is the part that's easy to skip past with managed IAM auth (EKS, for example, uses AWS IAM instead) — but understanding the raw flow makes it clear what IAM integrations are doing under the hood.

## Step 3 — Scope permissions with RBAC

A signed certificate only proves identity — it grants zero permissions on its own. Permissions come from RBAC:

```yaml
kind: Role
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  namespace: default
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "watch", "list"]
---
kind: RoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: read-pods
  namespace: default
subjects:
- kind: User
  name: <username>
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

`Role` = what's allowed. `RoleBinding` = who gets it. This user can now only read pods in `default` — nothing else, no matter what they try.

## Step 4 — Wire it into kubeconfig

```bash
kubectl config set-credentials <username> \
  --client-certificate=user.crt \
  --client-key=user.key
kubectl config set-context <username>-context \
  --cluster=<cluster-name> \
  --namespace=default \
  --user=<username>
kubectl config use-context <username>-context
```

Now `kubectl` presents this cert on every request, and the API server enforces the RBAC rules bound to it.

## Merging multiple kubeconfig files (multi-cluster setups)

When working across clusters (dev/staging/prod, or multiple cloud accounts), point `KUBECONFIG` at several files at once instead of manually swapping:

```bash
export KUBECONFIG=~/.kube/dev-config:~/.kube/staging-config:~/.kube/prod-config
kubectl config get-contexts
kubectl config use-context <context-name>
```

`kubectl` merges them into one view and lets you switch contexts without editing files.

## Bonus — talking to the API server without kubectl

`kubectl` is just a client hitting the REST API. Worth doing once to see what's under the abstraction — using a ServiceAccount token directly with `curl`:

```bash
kubectl create serviceaccount sam --namespace default
kubectl create clusterrolebinding sam-admin --clusterrole=cluster-admin --serviceaccount=default:sam
TOKEN=$(kubectl create token sam)
APISERVER=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')

curl -X GET $APISERVER/api/v1/namespaces/default/pods \
  -H "Authorization: Bearer $TOKEN" -k
```

Same auth model as CSR-based users, just token-based instead of cert-based — this is also exactly how CI/CD pipelines (GitHub Actions, Jenkins) authenticate to a cluster without a human's kubeconfig.

## Why this matters in practice

- Onboarding a new team member securely: give them a scoped identity, not shared admin creds
- Debugging "why can't this user/pipeline do X": understanding RBAC evaluation means you can read a permission error and fix the actual Role/RoleBinding instead of guessing
- CI/CD auth: pipelines authenticate the same way as the `curl` example above — a ServiceAccount token, scoped to only what the pipeline needs
