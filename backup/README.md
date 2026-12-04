<!-- omit in toc -->
# Back up Ascender using Ascender Operator

This guide uses CIQ Ascender Operator 25.6.3, which still uses the `awx.ansible.com/v1beta1` API.

This guide is specifically designed to use with the Ascender which deployed using [the main guide on this repository](../README.md).

You can also refer [the official instructions](https://github.com/ctrliq/ascender-operator/tree/25.6.3/roles/backup) for more information.

<!-- omit in toc -->
## Table of Contents

- [Instruction](#instruction)
  - [Prepare for Backup](#prepare-for-backup)
  - [Back up Ascender manually](#back-up-ascender-manually)
- [Appendix: Back up Ascender using Ansible](#appendix-back-up-ascender-using-ansible)

## Instruction

### Prepare for Backup

Prepare directories for Persistent Volumes to store backup files that defined in `backup/pv.yaml`. This guide use the `hostPath` based PV to make it easy to understand.

<!-- shell: backup: create directories -->
```bash
sudo mkdir -p /data/ascender/backup
sudo chown 26:0 /data/ascender/backup
sudo chmod 700 /data/ascender/backup
```

Then deploy the PersistentVolume and PersistentVolumeClaim. Keep `create_backup_pvc: false` in the backup manifest so the operator reuses this static claim instead of trying to resize it.

<!-- shell: backup: deploy -->
```bash
kubectl apply -k backup
```

### Back up Ascender manually

Modify the name of the AWXBackup object in `backup/ascenderbackup.yaml`.

```yaml
...
kind: AWXBackup
metadata:
  name: ascenderbackup-2021-06-06   👈👈👈
  namespace: ascender
...
```

Then invoke backup by applying this manifest file.

<!-- shell: backup: backup -->
```bash
kubectl apply -f backup/ascenderbackup.yaml
```

To monitor the progress of the deployment, check the logs of `deployment/ascender-operator-controller-manager -c awx-manager`:

<!-- shell: backup: gather logs -->
```bash
kubectl -n ascender logs -f deployment/ascender-operator-controller-manager -c awx-manager
```

When the backup completes successfully, the logs end with:

```bash
$ kubectl -n ascender logs -f deployment/ascender-operator-controller-manager -c awx-manager
...
----- Ansible Task Status Event StdOut (awx.ansible.com/v1beta1, Kind=AWXBackup, ascender/ascenderbackup-2021-06-06) -----
PLAY RECAP *********************************************************************
localhost                  : ok=7    changed=0    unreachable=0    failed=0    skipped=9    rescued=0    ignored=0
```

Confirm the `Successful` condition before using the backup. Replace the example name if you changed it.

```bash
kubectl -n ascender wait --for=condition=Successful awxbackup/ascenderbackup-2021-06-06 --timeout=300s
kubectl -n ascender get awxbackup ascenderbackup-2021-06-06 -o jsonpath='{.status.backupDirectory}'
```

This will create an AWXBackup object in the namespace and also create backup files in the Persistent Volume. In this example those files are available at `/data/ascender/backup`. Treat the backup as sensitive: `secrets.yml` contains credentials. The dump does not include the contents of `/data/ascender/projects`; back up any required project files separately.

<!-- shell: backup: get resources -->
```bash
$ kubectl -n ascender get awxbackup
NAME                   AGE
ascenderbackup-2021-06-06   6m47s
```

```bash
$ sudo ls -l /data/ascender/backup/
total 0
drwxr-xr-x. 2 26 26 59 Jun  5 06:51 tower-openshift-backup-2021-06-06-105149

$ sudo ls -l /data/ascender/backup/tower-openshift-backup-2021-06-06-105149/
total 736
-rw-------. 1 26 26   1093 Jun  6 06:51 awx_object
-rw-------. 1 26 26  17085 Jun  6 06:51 secrets.yml
-rw-r--r--. 1 26 26 833184 Jun  6 06:51 tower.db
```

## Appendix: Back up Ascender using Ansible

An example simple playbook for Ansible is also provided in this repository. This can be used with `ansible-playbook`, `ansible-runner`, and Ascender. It can be also used with the scheduling feature on Ascender too.

The [Ansible appendix](ansible) is a legacy example and was not validated with this release. It is not needed for the manual procedure above.
