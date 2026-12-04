<!-- omit in toc -->
# Restore Ascender using Ascender Operator

This guide uses CIQ Ascender Operator 25.6.3, which still uses the `awx.ansible.com/v1beta1` API.

This guide is specifically designed to use with the Ascender which deployed using [the main guide on this repository](../README.md).

You can also refer [the official instructions](https://github.com/ctrliq/ascender-operator/tree/25.6.3/roles/restore) for more information.

<!-- omit in toc -->
## Table of Contents

- [Instruction](#instruction)
  - [Prepare for Restore](#prepare-for-restore)
  - [Restore Manually](#restore-manually)

## Instruction

To perform restoration, you need to have Ascender Operator running on Kubernetes. If you are planning to restore to a new environment, first prepare Kubernetes and Ascender Operator by referring to [the instructions on the main guide](../README.md).

It is strongly recommended that the version of Ascender Operator is the same as the version when the backup was taken. This is because the structure of the backup files differs between versions and may not be compatible. If you have upgraded Ascender Operator after taking the backup, it is recommended to downgrade Ascender Operator first before performing the restore.

Some manual additions, such as [the HSTS configuration](../tips/enable-hsts.md) or [similar tips](../tips/README.md) will not be restored automatically, and will have to be reapplied after restoring. Ascender may not be fully functional depending on the missing manual additions after restoring.

### Prepare for Restore

**Warning: these steps replace the live database and cause downtime.** Verify the backup has succeeded and keep a separate copy before proceeding. On a fresh restore target, skip the deletion steps. On an existing target, remove the Ascender resource and its PostgreSQL PVC and PV first; leave the backup PVC and files intact.

<!-- shell: restore: uninstall -->
```bash
# Delete Ascender resource, PVC, and PV
kubectl -n ascender delete pvc postgres-15-ascender-app-postgres-15-0 --wait=false
kubectl -n ascender delete awx ascender-app
kubectl delete pv ascender-postgres-15-volume
```

<!-- shell: restore: delete directories -->
```bash
# Delete any data in the PV
sudo rm -rf /data/ascender/postgres-15
```

Then prepare directories for your PVs. `/data/ascender/projects` is required if you are restoring the entire Ascender to a new environment.

<!-- shell: restore: create directories -->
```bash
sudo mkdir -p /data/ascender/postgres-15/data
sudo chown 26:0 /data/ascender/postgres-15/data
sudo chmod 700 /data/ascender/postgres-15/data
sudo mkdir -p /data/ascender/projects
sudo chown 1000:0 /data/ascender/projects
```

Then deploy PV and PVC. It is recommended that making the size of PVs and PVCs same as the PVs which your Ascender used when the backup was taken.

<!-- shell: restore: deploy -->
```bash
kubectl apply -k restore
```

### Restore Manually

Modify the name of the AWXRestore object in `restore/ascenderrestore.yaml`.

```yaml
...
kind: AWXRestore
metadata:
  name: ascenderrestore-2021-06-06   👈👈👈
  namespace: ascender
...
```

To restore from a successful `AWXBackup` in the same namespace, specify its name in `restore/ascenderrestore.yaml`. Choose only one of the two methods below.

```yaml
...
  # Parameters to restore from AWXBackup object
  backup_name: ascenderbackup-2021-06-06   👈👈👈
...
```

If the AWXBackup object no longer exists, place the backup files under `/data/ascender/backup/<backup directory>` (e.g. `/data/ascender/backup/tower-openshift-backup-2021-06-06-105149`) and specify the name of the PVC and directory in `restore/ascenderrestore.yaml`.

```yaml
...
  # Parameters to restore from existing files on PVC (without AWXBackup object)
  backup_pvc: ascender-backup-claim                                    👈👈👈
  backup_dir: /backups/tower-openshift-backup-2021-06-06-105149   👈👈👈
...
```

Then invoke restore by applying this manifest file.

<!-- shell: restore: restore -->
```bash
kubectl apply -f restore/ascenderrestore.yaml
```

To monitor the progress of the deployment, check the logs of `deployment/ascender-operator-controller-manager -c awx-manager`:

<!-- shell: restore: gather logs -->
```bash
kubectl -n ascender logs -f deployment/ascender-operator-controller-manager -c awx-manager
```

When the restore complete successfully, the logs end with:

```bash
$ kubectl -n ascender logs -f deployment/ascender-operator-controller-manager -c awx-manager
...
----- Ansible Task Status Event StdOut (awx.ansible.com/v1beta1, Kind=AWXRestore, ascender/ascenderrestore-2021-06-06) -----
PLAY RECAP *********************************************************************
localhost                  : ok=92   changed=0    unreachable=0    failed=0    skipped=81   rescued=0    ignored=1
```

This will create AWXRestore object in the namespace, and now your Ascender is restored.

<!-- shell: restore: get resources -->
```bash
$ kubectl -n ascender get awxrestore
NAME                    AGE
ascenderrestore-2021-06-06   137m
```

Confirm the restore and application rollouts before routing traffic to the instance:

```bash
kubectl -n ascender wait --for=condition=Successful awxrestore/ascenderrestore-2021-06-06 --timeout=600s
kubectl -n ascender rollout status deployment/ascender-app-web
kubectl -n ascender rollout status deployment/ascender-app-task
```

On a fresh host, also recreate the TLS Secret used by the Ingress and restore any project files separately.
