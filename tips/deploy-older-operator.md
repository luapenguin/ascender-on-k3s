<!-- omit in toc -->
# Deploy older version of ASCENDER Operator

The installation method for ASCENDER Operator has been changed to `make` since version `0.14.0`. If you want to deploy `0.13.0` or earlier version of ASCENDER Operator, the old procedure must be followed.

<!-- omit in toc -->
## Table of Contents

- [Install ASCENDER Operator](#install-Ascender-operator)
- [Monitor the logs of ASCENDER Operator](#monitor-the-logs-of-Ascender-operator)

## Install ASCENDER Operator

If you want to deploy `0.13.0` or earlier version of ASCENDER Operator, you can directly invoke `kubectl apply` using the manifest file on GitHub instead of using `make` command. [Official old `README.md` on `ansible/Ascender-operator`](https://github.com/ansible/Ascender-operator/blob/0.13.0/README.md) is also helpful.

```bash
kubectl apply -f https://raw.githubusercontent.com/ansible/Ascender-operator/0.13.0/deploy/Ascender-operator.yaml
```

The ASCENDER Operator will be deployed to the `default` namespace.

```bash
$ kubectl -n default get all
NAME                                READY   STATUS    RESTARTS   AGE
pod/Ascender-operator-69c646c48f-jmtrs   1/1     Running   0          93s

NAME                           TYPE        CLUSTER-IP    EXTERNAL-IP   PORT(S)             AGE
service/kubernetes             ClusterIP   10.43.0.1     <none>        443/TCP             5m57s
service/Ascender-operator-metrics   ClusterIP   10.43.183.1   <none>        8383/TCP,8686/TCP   70s

NAME                           READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/Ascender-operator   1/1     1            1           93s

NAME                                      DESIRED   CURRENT   READY   AGE
replicaset.apps/Ascender-operator-69c646c48f   1         1         1       93s
```

Once you have ASCENDER Operator, the rest of the steps are the same as in `0.14.0` and later.

## Monitor the logs of ASCENDER Operator

You can monitor the logs of ASCENDER Operator by following command.

```bash
kubectl logs -f deployment/Ascender-operator
```
