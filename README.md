<!-- omit in toc -->
# 📚 Ascender on Single Node K3s

An example implementation of Ascender on single node K3s using Ascender Operator, with easy-to-use simplified configuration with ownership of data and passwords.

- Accessible over HTTPS from remote host
- All data will be stored under `/data`
- Fixed (configurable) passwords for Ascender and PostgreSQL
- Fixed (configurable) versions of Ascender

This guide follows [awx-on-k3s](https://github.com/luapenguin/ascender-on-k3s) and deploys the versions from [CIQ Ascender Installer 25.6.3](https://github.com/ctrliq/ascender-install/tree/25.6.3) without running its installer.

<!-- omit in toc -->
## 📝 Table of Contents

- [📝 Environment](#-environment)
- [📝 References](#-references)
- [📝 Requirements](#-requirements)
- [📝 Deployment Instruction](#-deployment-instruction)
  - [✅ Prepare CentOS Stream 9 host](#-prepare-centos-stream-9-host)
  - [✅ Install K3s](#-install-k3s)
  - [✅ Install Ascender Operator](#-install-ascender-operator)
  - [✅ Prepare required files to deploy Ascender](#-prepare-required-files-to-deploy-ascender)
  - [✅ Deploy Ascender](#-deploy-ascender)
- [📝 Back up and Restore Ascender using Ascender Operator](#-back-up-and-restore-ascender-using-ascender-operator)
- [📝 Additional Guides](#-additional-guides)

## 📝 Environment

- Reference environment for a fresh K3s host:
  - CentOS Stream 9 (Minimal)
  - K3s v1.29.6+k3s2
- Products that will be deployed:
  - Ascender Operator 25.6.3
  - Ascender 25.6.3
  - PostgreSQL 15

## 📝 References

- [K3s - Lightweight Kubernetes](https://docs.k3s.io/)
- [CIQ Ascender Installer 25.6.3](https://github.com/ctrliq/ascender-install/tree/25.6.3)
- [CIQ Ascender Operator 25.6.3](https://github.com/ctrliq/ascender-operator/tree/25.6.3)

## 📝 Requirements

- **Computing resources**
  - **2 CPUs minimum**.
    - Use **AMD64** (x86_64), as specified by the CIQ installer.
  - **4 GiB RAM minimum**.
  - It's recommended to add more CPUs and RAM (like 4 CPUs and 8 GiB RAM or more) to avoid performance issue and job scheduling issue.
- **Storage resources**
  - At least **10 GiB for `/var/lib/rancher`** and **10 GiB for `/data`** are safe for fresh install.
    - `/var/lib/rancher` will be created and consumed by K3s and related data like container images and overlayfs.
    - `/data` will be created in this guide and used to store Ascender-related databases and files.
  - **Both will be grown during lifetime** and **actual consumption highly depends on your environment and your use case**, so you should to pay attention to the consumption and add more capacity if required.

## 📝 Deployment Instruction

If K3s is already running, skip the host preparation and K3s installation sections.

### ✅ Prepare CentOS Stream 9 host

Disable firewalld and nm-cloud-setup if enabled. This is [recommended by K3s](https://docs.k3s.io/installation/requirements?os=rhel#operating-systems).

```bash
# Disable firewalld
sudo systemctl disable firewalld --now

# Disable nm-cloud-setup if exists and enabled
sudo systemctl disable nm-cloud-setup.service nm-cloud-setup.timer
sudo reboot
```

Install the required packages to deploy Ascender Operator and Ascender.

```bash
sudo dnf install -y git curl openssl
```

### ✅ Install K3s

Install a specific version of K3s with `--write-kubeconfig-mode 644` to make the config file (`/etc/rancher/k3s/k3s.yaml`) readable by non-root users.

<!-- shell: k3s: install -->
```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.35.7+k3s1 sh -s - --write-kubeconfig-mode 644
```

### ✅ Install Ascender Operator

Clone this repository and change directory.

```bash
cd ~
git clone https://github.com/luapenguin/ascender-on-k3s.git
cd ascender-on-k3s
```

Then invoke `kubectl apply -k operator` to deploy Ascender Operator.

<!-- shell: operator: deploy -->
```bash
kubectl apply -k operator
```

The operator and all namespaced resources run in `ascender`. The operator watches only its own namespace. PersistentVolumes and metrics RBAC are cluster-scoped but have dedicated Ascender names; the volumes use dedicated directories under `/data/ascender`. The `awx.ansible.com` CRDs are cluster-wide and are shared with AWX in CIQ 25.6.3. Do not apply this operator bundle over an existing AWX installation without checking CRD compatibility first. Use a separate cluster if the CRDs must also be isolated.

Before continuing, use the following command to confirm the controller is running (example output):

<!-- shell: operator: get resources -->
```bash
$ kubectl -n ascender get all
NAME                                                   READY   STATUS    RESTARTS   AGE
pod/ascender-operator-controller-manager-68d787cfbd-kjfg7   2/2     Running   0          16s

NAME                                                      TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
service/ascender-operator-controller-manager-metrics-service   ClusterIP   10.43.150.245   <none>        8443/TCP   16s

NAME                                              READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/ascender-operator-controller-manager   1/1     1            1           16s

NAME                                                         DESIRED   CURRENT   READY   AGE
replicaset.apps/ascender-operator-controller-manager-68d787cfbd   1         1         1       16s
```

### ✅ Prepare required files to deploy Ascender

Generate a Self-Signed certificate. Note that an IP address can't be specified. If you want to use a certificate from a public ACME CA such as Let's Encrypt or ZeroSSL instead of a Self-Signed certificate, place its certificate and key in `base/tls.crt` and `base/tls.key` instead.

<!-- shell: instance: generate certificates -->
```bash
ASCENDER_HOST="ascender.example.com"
openssl req -x509 -nodes -days 3650 -newkey rsa:2048 -out ./base/tls.crt -keyout ./base/tls.key -subj "/CN=${ASCENDER_HOST}/O=${ASCENDER_HOST}" -addext "subjectAltName = DNS:${ASCENDER_HOST}"
```

Modify `hostname` in `base/ascender.yaml`.

```yaml
...
spec:
  ...
  ingress_type: ingress
  ingress_hosts:
    - hostname: ascender.example.com   👈👈👈
      tls_secret: ascender-tls-secret
...
```

Modify the two `password` entries in `base/kustomization.yaml`. Use different strong passwords and never commit the file with real passwords. Note that the `password` under `ascender-app-postgres-configuration` should not contain single or double quotes (`'`, `"`) or backslashes (`\`) to avoid any issues during deployment, backup or restoration.

```yaml
...
  - name: ascender-app-postgres-configuration
    type: Opaque
    literals:
      - host=ascender-app-postgres-15
      - port=5432
      - database=ascender
      - username=ascender
      - password=CHANGE_ME_POSTGRES   👈👈👈
      - type=managed

  - name: ascender-app-admin-password
    type: Opaque
    literals:
      - password=CHANGE_ME_ADMIN   👈👈👈
...
```

Prepare directories for Persistent Volumes defined in `base/pv.yaml`. These directories will be used to store your databases and project files. Note that the size of the PVs and PVCs are specified in some of the files in this repository, but since their backends are `hostPath`, its value is just like a label and there is no actual capacity limitation.

<!-- shell: instance: create directories -->
```bash
sudo mkdir -p /data/ascender/postgres-15
sudo mkdir -p /data/ascender/projects
sudo chown 1000:0 /data/ascender/projects
```

### ✅ Deploy Ascender

Deploy Ascender, this takes a few minutes to complete. CIQ 25.6.3 uses `kind: AWX` and `awx.ansible.com/v1beta1` to reconcile the Ascender images.

<!-- shell: instance: deploy -->
```bash
kubectl apply -k base
```

To monitor the progress of the deployment, check the logs of `deployments/ascender-operator-controller-manager`:

<!-- shell: instance: gather logs -->
```bash
kubectl -n ascender logs -f deployments/ascender-operator-controller-manager -c awx-manager
```

Example of a successful reconciliation log:

```txt
$ kubectl -n ascender logs -f deployments/ascender-operator-controller-manager -c awx-manager
...
----- Ansible Task Status Event StdOut (awx.ansible.com/v1beta1, Kind=AWX, ascender/ascender-app) -----
PLAY RECAP *********************************************************************
localhost                  : ok=90   changed=0    unreachable=0    failed=0    skipped=83   rescued=0    ignored=1
```

The following output is illustrative. The required objects should now have been deployed next to Ascender Operator in the `ascender` namespace.

<!-- shell: instance: get resources -->
```bash
$ kubectl -n ascender get awx,all,ingress,secrets
NAME                      AGE
awx.awx.ansible.com/ascender-app   6m48s

NAME                                                  READY   STATUS      RESTARTS   AGE
pod/ascender-operator-controller-manager-59b86c6fb-4zz9r   2/2     Running     0          7m22s
pod/ascender-app-postgres-15-0                                 1/1     Running     0          6m33s
pod/ascender-app-web-549f7fdbc5-htpl9                          3/3     Running     0          6m5s
pod/ascender-app-migration-25.6.3-kglht                        0/1     Completed   0          4m36s
pod/ascender-app-task-7d4fcdd449-mqkp2                         4/4     Running     0          6m4s

NAME                                                      TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
service/ascender-operator-controller-manager-metrics-service   ClusterIP   10.43.58.194    <none>        8443/TCP   7m33s
service/ascender-app-postgres-15                                   ClusterIP   None            <none>        5432/TCP   6m33s
service/ascender-app-service                                       ClusterIP   10.43.180.226   <none>        80/TCP     6m7s

NAME                                              READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/ascender-operator-controller-manager   1/1     1            1           7m33s
deployment.apps/ascender-app-web                           1/1     1            1           6m5s
deployment.apps/ascender-app-task                          1/1     1            1           6m4s

NAME                                                        DESIRED   CURRENT   READY   AGE
replicaset.apps/ascender-operator-controller-manager-59b86c6fb   1         1         1       7m22s
replicaset.apps/ascender-app-web-549f7fdbc5                          1         1         1       6m5s
replicaset.apps/ascender-app-task-7d4fcdd449                         1         1         1       6m4s

NAME                               READY   AGE
statefulset.apps/ascender-app-postgres-15   1/1     6m33s

NAME                             COMPLETIONS   DURATION   AGE
job.batch/ascender-app-migration-25.6.3   1/1           2m4s       4m36s

NAME                                    CLASS     HOSTS             ADDRESS         PORTS     AGE
ingress.networking.k8s.io/ascender-app-ingress   traefik   ascender.example.com   192.168.0.221   80, 443   6m6s

NAME                                  TYPE                DATA   AGE
secret/ascender-app-admin-password             Opaque              1      6m48s
secret/ascender-app-postgres-configuration     Opaque              6      6m48s
secret/ascender-tls-secret                 kubernetes.io/tls   2      6m48s
secret/ascender-app-app-credentials            Opaque              3      6m9s
secret/ascender-app-secret-key                 Opaque              1      6m41s
secret/ascender-app-broadcast-websocket        Opaque              1      6m38s
secret/ascender-app-receptor-ca                kubernetes.io/tls   2      6m14s
secret/ascender-app-receptor-work-signing      Opaque              2      6m12s
```

Now your Ascender is available at `https://ascender.example.com/` or the hostname you specified.

Note that you have to access via the hostname that you specified in `base/ascender.yaml`, instead of by IP address, since this guide uses Ingress. So you should configure your DNS or `hosts` file on your client where the browser is running.

Use HTTPS to sign in with `admin` and the password configured above. If you generated a self-signed certificate, trust it on the client first.

## 📝 Back up and Restore Ascender using Ascender Operator

The manual backup and restore-from-files procedure was validated on K3s with Ascender 25.6.3. Run these procedures separately from the base deployment.

Refer [📁 **Back up Ascender using Ascender Operator**](backup) and [📁 **Restore Ascender using Ascender Operator**](restore) for details.

## 📝 Additional Guides

Except for the manual backup and restore-from-files guides, these supplementary guides are retained from the original layout and were not validated with this deployment.

- [📁 **Back up Ascender using Ascender Operator**](backup)
  - The guide to make backup of your Ascender using Ascender Operator.
  - This guide includes not only the way to make backup manually, but also an example simple playbook for Ansible, which can be use with scheduling feature on Ascender.
- [📁 **Restore Ascender using Ascender Operator**](restore)
  - The guide to restore your Ascender using Ascender Operator.
- [📁 **Build and Use your own Execution Environment**](builder)
  - The guide to use Ansible Builder to build our own Execution Environment.
- [📁 **Deploy Private Git Repository on Kubernetes**](git)
  - The guide to use Ascender with SCM. This repository includes the manifests to deploy [Gitea](https://gitea.io/en-us/).
- [📁 **Deploy Private Container Registry on Kubernetes**](registry)
  - The guide to use Execution Environments in Ascender (Ascender-EE).
  - If we want to use our own Execution Environment built with Ansible Builder and don't want to push it to the public container registry e.g. Docker Hub, we can deploy a private container registry on K3s.
- [📁 **Integrate Ascender with EDA Controller** (Experimental)](rulebooks)
  - The guide to deploy and use Event Driven Ansible Controller (EDA Controller) with Ascender on K3s.
  - **Note that EDA Controller Operator that used in this guide is not a fully supported installation method for EDA Controller.**
- [📁 **Deploy Private Galaxy NG on Kubernetes** (Experimental)](galaxy)
  - The guide to deploy our own Galaxy NG instance.
- [📁 **Use SSL Certificate from Public ACME CA**](acme)
  - The guide to use a certificate from public ACME CA such as Let's Encrypt or ZeroSSL instead of Self-Signed certificate.
- [📁 **Use Ansible Runner**](runner)
  - The guide to use Ansible Runner to run playbook using Execution Environment.
- [📁 **Use Customized Pod Specification for your Execution Environment**](containergroup)
  - The guide to use customized Pod of the Execution Environment using **Container Group**.
- [📁 **Enable Continuous Delivery (CD) for Ascender using Argo CD**](argocd)
  - The guide to deploy Argo CD and use it to enable continuous delivery for Ascender.
- [📁 **Tips**](tips)
  - [📝Create "Manual" type project](tips/manual-project.md)
  - [📝Deploy Ascender using external PostgreSQL database](tips/external-db.md)
  - [📝Trust custom Certificate Authority](tips/trust-custom-ca.md)
  - [📝Expose `/etc/hosts` to Pods on K3s](tips/expose-hosts.md)
  - [📝Enable HTTP Strict Transport Security (HSTS)](tips/enable-hsts.md)
  - [📝Pass values from Secrets to `extra_settings`](tips/extra-settings.md)
  - [📝Use HTTP proxy](tips/use-http-proxy.md)
  - [📝Uninstall deployed resources](tips/uninstall.md)
  - [📝Deploy older version of Ascender Operator](tips/deploy-older-operator.md)
  - [📝Upgrade Ascender Operator and Ascender](tips/upgrade-operator.md)
  - [📝Workaround for the rate limit on Docker Hub](tips/dockerhub-rate-limit.md)
  - [📝Version Mapping for Ascender Operator and Ascender](tips/version-mapping.md)
  - [📝Use Kerberos authentication to connect to Windows hosts](tips/use-kerberos.md)
  - [📝Use Helm or Operator Lifecycle Manager to manage Ascender Operator and Ascender](tips/alternative-methods.md)
  - [📝Troubleshooting Guide](tips/troubleshooting.md)
