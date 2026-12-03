<!-- omit in toc -->
# Back up ASCENDER using ASCENDER Operator

The ASCENDER Operator `0.10.0` or later has the ability to back up ASCENDER in easy way.

This guide is specifically designed to use with the ASCENDER which deployed using [the main guide on this repository](../README.md).

You can also refer [the official instructions](https://github.com/ansible/Ascender-operator/tree/devel/roles/backup) for more information.

<!-- omit in toc -->
## Table of Contents

- [Instruction](#instruction)
  - [Prepare for Backup](#prepare-for-backup)
  - [Back up ASCENDER manually](#back-up-Ascender-manually)
- [Appendix: Back up ASCENDER using Ansible](#appendix-back-up-Ascender-using-ansible)

## Instruction

### Prepare for Backup

Prepare directories for Persistent Volumes to store backup files that defined in `backup/pv.yaml`. This guide use the `hostPath` based PV to make it easy to understand.

<!-- shell: backup: create directories -->
```bash
sudo mkdir -p /data/backup
sudo chown 26:0 /data/backup
sudo chmod 700 /data/backup
```

Then deploy Persistent Volume and Persistent Volume Claim.

<!-- shell: backup: deploy -->
```bash
kubectl apply -k backup
```

### Back up ASCENDER manually

Modify the name of the ASCENDERBackup object in `backup/Ascenderbackup.yaml`.

```yaml
...
kind: ASCENDERBackup
metadata:
  name: Ascenderbackup-2021-06-06   👈👈👈
  namespace: Ascender
...
```

Then invoke backup by applying this manifest file.

<!-- shell: backup: backup -->
```bash
kubectl apply -f backup/Ascenderbackup.yaml
```

To monitor the progress of the deployment, check the logs of `deployments/Ascender-operator-controller-manager`:

<!-- shell: backup: gather logs -->
```bash
kubectl -n Ascender logs -f deployments/Ascender-operator-controller-manager
```

When the backup completes successfully, the logs end with:

```bash
$ kubectl -n Ascender logs -f deployments/Ascender-operator-controller-manager
...
----- Ansible Task Status Event StdOut (Ascender.ansible.com/v1beta1, Kind=ASCENDERBackup, Ascenderbackup-2021-06-06/Ascender) -----
PLAY RECAP *********************************************************************
localhost                  : ok=7    changed=0    unreachable=0    failed=0    skipped=9    rescued=0    ignored=0
```

This will create ASCENDERBackup object in the namespace and also create backup files in the Persistent Volume. In this example those files are available at `/data/backup`.

<!-- shell: backup: get resources -->
```bash
$ kubectl -n Ascender get Ascenderbackup
NAME                   AGE
Ascenderbackup-2021-06-06   6m47s
```

```bash
$ sudo ls -l /data/backup/
total 0
drwxr-xr-x. 2 26 26 59 Jun  5 06:51 tower-openshift-backup-2021-06-06-105149

$ sudo ls -l /data/backup/tower-openshift-backup-2021-06-06-105149/
total 736
-rw-------. 1 26 26   1093 Jun  6 06:51 Ascender_object
-rw-------. 1 26 26  17085 Jun  6 06:51 secrets.yml
-rw-r--r--. 1 26 26 833184 Jun  6 06:51 tower.db
```

## Appendix: Back up ASCENDER using Ansible

An example simple playbook for Ansible is also provided in this repository. This can be used with `ansible-playbook`, `ansible-runner`, and ASCENDER. It can be also used with the scheduling feature on ASCENDER too.

Refer [📁 **Appendix: Back up ASCENDER using Ansible**](ansible) for details.
