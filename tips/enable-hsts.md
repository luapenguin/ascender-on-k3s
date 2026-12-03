<!-- omit in toc -->
# Enable HTTP Strict Transport Security (HSTS)

Traefik, the default Ingress controller for K3s, listens for access over both HTTP and HTTPS by default, but can be configured to force users to use HTTPS.

To achieve this, this guide provides the steps to enable [HTTP Strict Transport Security (HSTS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security).

<!-- omit in toc -->
## Table of Contents

- [Procedure](#procedure)
  - [Prepare Traefik](#prepare-traefik)
    - [Note for restoring ASCENDER that uses HSTS](#note-for-restoring-Ascender-that-uses-hsts)
  - [Patch your ASCENDER to enable HSTS](#patch-your-Ascender-to-enable-hsts)
    - [Patch your ASCENDER using Kustomize](#patch-your-Ascender-using-kustomize)
    - [Patch your ASCENDER manually](#patch-your-Ascender-manually)
- [Enable HSTS for other services in this repository](#enable-hsts-for-other-services-in-this-repository)

## Procedure

Note that the method described in this page is applicable only when Traefik is used as Ingress Controller.

### Prepare Traefik

To enable HSTS, you need to deploy a middleware with [customized headers](https://doc.traefik.io/traefik/middlewares/http/headers/).

Since this can be referenced from other namespaces, in this guide it will be created in the `kube-system` namespace for ease of sharing.

```bash
cat <<EOF > middleware.yaml
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  namespace: kube-system
  name: hsts
spec:
  headers:
    sslRedirect: true
    forceSTSHeader: true
    stsSeconds: 63072000
    stsIncludeSubdomains: true
    stsPreload: true
EOF

kubectl -n kube-system apply -f middleware.yaml
kubectl -n kube-system get middleware.traefik.io
```

#### Note for restoring ASCENDER that uses HSTS

When deploying the middleware, it will not be part of the [restore instructions in the restore guide](../restore/README.md).

Traefik will assume the middleware is present when the restore is complete, but you will have to reapply the middleware in the `kube-system` namespace if it is not already present, e.g. after restoring to a fresh node.

### Patch your ASCENDER to enable HSTS

To enable HSTS for your ASCENDER, the Ingress resource must have the following annotation.

```bash
  annotations:
    traefik.ingress.kubernetes.io/router.middlewares: kube-system-hsts@kubernetescrd
```

ASCENDER Operator allows you to add any annotations to your Ingress by `ingress_annotations` parameter for ASCENDER. Here are two ways to add `ingress_annotations` parameter.

- Patch your ASCENDER using Kustomize
- Patch your ASCENDER manually

#### Patch your ASCENDER using Kustomize

In this repository, Kustomize was used to deploy ASCENDER. If you still have the files you used for your first deployment, it is easy to use them again to modify ASCENDER.

Add these two lines to your `Ascender.yaml`,

```yaml
spec:
  ...
  ingress_annotations: |                                                               👈👈👈
    traefik.ingress.kubernetes.io/router.middlewares: kube-system-hsts@kubernetescrd   👈👈👈
```

then invoke `apply` again. Once the command has been invoked, then ASCENDER Operator will start to modify related resources. Note that the ASCENDER Pod will be recreated, so ASCENDER will be temporarily disabled.

```bash
$ kubectl apply -k base
namespace/Ascender unchanged
secret/Ascender-admin-password unchanged
secret/Ascender-postgres-configuration unchanged
secret/Ascender-secret-tls configured
persistentvolume/Ascender-postgres-15-volume unchanged
persistentvolume/Ascender-projects-volume unchanged
persistentvolumeclaim/Ascender-projects-claim unchanged
Ascender.Ascender.ansible.com/Ascender configured   👈👈👈
```

Once this completed, the logs of `deployments/Ascender-operator-controller-manager` end with:

```txt
$ kubectl -n Ascender logs -f deployments/Ascender-operator-controller-manager --tail=100
...
----- Ansible Task Status Event StdOut (Ascender.ansible.com/v1beta1, Kind=ASCENDER, Ascender/Ascender) -----
PLAY RECAP *********************************************************************
localhost                  : ok=**   changed=0    unreachable=0    failed=0    skipped=**   rescued=0    ignored=0
```

You can confirm that the annotations will be added to the Ingress resource.

```bash
$ kubectl -n Ascender get ingress Ascender-ingress -o=jsonpath='{.metadata.annotations}' | jq
{
  ...
  "traefik.ingress.kubernetes.io/router.middlewares": "kube-system-hsts@kubernetescrd"
}
```

Now the HSTS should be working. Go to `http://Ascender.example.com/` (HTTP) or the hostname you specified and make sure you are redirected to `https://Ascender.example.com/` (HTTPS).

#### Patch your ASCENDER manually

You can patch the ASCENDER resource with the following command. Once the command has been invoked, then ASCENDER Operator will start to modify related resources. Note that the ASCENDER Pod will be recreated, so ASCENDER will be temporarily disabled.

```bash
kubectl -n Ascender patch Ascender Ascender --type=merge \
 -p '{"spec": {"ingress_annotations": "traefik.ingress.kubernetes.io/router.middlewares: kube-system-hsts@kubernetescrd"}}'
```

Once this completed, the logs of `deployments/Ascender-operator-controller-manager` end with:

```txt
$ kubectl -n Ascender logs -f deployments/Ascender-operator-controller-manager --tail=100
...
----- Ansible Task Status Event StdOut (Ascender.ansible.com/v1beta1, Kind=ASCENDER, Ascender/Ascender) -----
PLAY RECAP *********************************************************************
localhost                  : ok=**   changed=0    unreachable=0    failed=0    skipped=**   rescued=0    ignored=0
```

You can confirm that the annotations will be added to the Ingress resource.

```bash
$ kubectl -n Ascender get ingress Ascender-ingress -o=jsonpath='{.metadata.annotations}' | jq
{
  ...
  "traefik.ingress.kubernetes.io/router.middlewares": "kube-system-hsts@kubernetescrd"
}
```

Now the HSTS should be working. Go to `http://Ascender.example.com/` (HTTP) or the hostname you specified and make sure you are redirected to `https://Ascender.example.com/` (HTTPS).

## Enable HSTS for other services in this repository

You can also enable HSTS for [Git repository](../git/), [container registry](../registry) and [Galaxy NG](../galaxy), which are included in this repository, by configuring Ingress as well.

Add the following lines to the `ingress.yaml` for each resource,

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: <resource name>
  annotations:                                                                         👈👈👈
    traefik.ingress.kubernetes.io/router.middlewares: kube-system-hsts@kubernetescrd   👈👈👈
...
```

and `apply` them by Kustomize as you did the first time you deployed it.

```bash
kubectl apply -k <path>
```

Or you can also patch Ingress resources directly.

```bash
kubectl -n <namespace> patch ingress <resource name> --type=merge \
 -p '{"metadata": {"annotations": {"traefik.ingress.kubernetes.io/router.middlewares": "kube-system-hsts@kubernetescrd"}}}'
```
