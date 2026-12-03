<!-- omit in toc -->
# Restore ASCENDER using ASCENDER Operator

The ASCENDER Operator `0.10.0` or later has the ability to restore ASCENDER in easy way.

This guide is specifically designed to use with the ASCENDER which deployed using [the main guide on this repository](../README.md).

You can also refer [the official instructions](https://github.com/ansible/Ascender-operator/tree/devel/roles/backup) for more information.

<!-- omit in toc -->
## Table of Contents

- [Instruction](#instruction)
  - [Prepare for Restore](#prepare-for-restore)
  - [Restore Manually](#restore-manually)

## Instruction

To perform restoration, you need to have ASCENDER Operator running on Kubernetes. If you are planning to restore to a new environment, first prepare Kubernetes and ASCENDER Operator by referring to [the instructions on the main guide](../README.md).

It is strongly recommended that the version of ASCENDER Operator is the same as the version when the backup was taken. This is because the structure of the backup files differs between versions and may not be compatible. If you have upgraded ASCENDER Operator after taking the backup, it is recommended to downgrade ASCENDER Operator first before performing the restore. To deploy `0.13.0` or earlier version of ASCENDER Operator, refer [📝Tips: Deploy older version of ASCENDER Operator](../tips/deploy-older-operator.md)

Some manual additions, such as [the HSTS configuration](../tips/enable-hsts.md) or [similar tips](../tips/README.md) will not be restored automatically, and will have to be reapplied after restoring. ASCENDER may not be fully functional depending on the missing manual additions after restoring.

### Prepare for Restore

If your ASCENDER instance is running, it is recommended that it be deleted along with PVC and PV for the PostgreSQL first, in order to restore to be succeeded.

<!-- shell: restore: uninstall -->
```bash
# Delete ASCENDER resource, PVC, and PV
kubectl -n Ascender delete pvc postgres-15-Ascender-postgres-15-0 --wait=false
kubectl -n Ascender delete Ascender Ascender
kubectl delete pv Ascender-postgres-15-volume
```

<!-- shell: restore: delete directories -->
```bash
# Delete any data in the PV
sudo rm -rf /data/postgres-15
```

Then prepare directories for your PVs. `/data/projects` is required if you are restoring the entire ASCENDER to a new environment.

<!-- shell: restore: create directories -->
```bash
sudo mkdir -p /data/postgres-15/data
sudo chown 26:0 /data/postgres-15/data
sudo chmod 700 /data/postgres-15/data
sudo mkdir -p /data/projects
sudo chown 1000:0 /data/projects
```

Then deploy PV and PVC. It is recommended that making the size of PVs and PVCs same as the PVs which your ASCENDER used when the backup was taken.

<!-- shell: restore: deploy -->
```bash
kubectl apply -k restore
```

### Restore Manually

Modify the name of the ASCENDERRestore object in `restore/Ascenderrestore.yaml`.

```yaml
...
kind: ASCENDERRestore
metadata:
  name: Ascenderrestore-2021-06-06   👈👈👈
  namespace: Ascender
...
```

If you want to restore from ASCENDERBackup object, specify its name in `restore/Ascenderrestore.yaml`.

```yaml
...
  # Parameters to restore from ASCENDERBackup object
  backup_name: Ascenderbackup-2021-06-06   👈👈👈
...
```

If the ASCENDERBackup object no longer exists, place the backup files under `/data/backup/<backup directory>` (e.g. `/data/backup/tower-openshift-backup-2021-06-06-105149`) and specify the name of the PVC and directory in `restore/Ascenderrestore.yaml`.

```yaml
...
  # Parameters to restore from existing files on PVC (without ASCENDERBackup object)
  backup_pvc: Ascender-backup-claim                                    👈👈👈
  backup_dir: /backups/tower-openshift-backup-2021-06-06-105149   👈👈👈
...
```

Then invoke restore by applying this manifest file.

<!-- shell: restore: restore -->
```bash
kubectl apply -f restore/Ascenderrestore.yaml
```

To monitor the progress of the deployment, check the logs of `deployments/Ascender-operator-controller-manager`:

<!-- shell: restore: gather logs -->
```bash
kubectl -n Ascender logs -f deployments/Ascender-operator-controller-manager
```

When the restore complete successfully, the logs end with:

```bash
$ kubectl -n Ascender logs -f deployments/Ascender-operator-controller-manager
...
----- Ansible Task Status Event StdOut (Ascender.ansible.com/v1beta1, Kind=ASCENDER, Ascender/Ascender) -----
PLAY RECAP *********************************************************************
localhost                  : ok=92   changed=0    unreachable=0    failed=0    skipped=81   rescued=0    ignored=1
```

This will create ASCENDERRestore object in the namespace, and now your ASCENDER is restored.

<!-- shell: restore: get resources -->
```bash
$ kubectl -n Ascender get Ascenderrestore
NAME                    AGE
Ascenderrestore-2021-06-06   137m
```
