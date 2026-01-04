---
ocp_version: 4.14.58
---
# Förberedelser


## Installation av ArgoCD på OpenShift [%ocp_version]

[OpenShift GitOps](https://www.redhat.com/en/technologies/cloud-computing/openshift/gitops) är Red Hats optimerade  företagsdistribution av ArgoCD.

### Metod 1: Via OpenShift GitOps Operator (rekommenderad)

#### Steg 1: Logga in på klustret

Logga in på klustret:

```sh
$ oc login --server=https://api.cluster.example.com:6443
```

Verifiera att du är inloggad:

```sh
$ oc whoami
$ oc cluster-info
```

#### Steg 2: Installera Operator med CLI

Installera Operator med:

```sh
$ cat <<EOF | oc apply -f -
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: openshift-gitops-operator
  namespace: openshift-operators
spec:
  channel: latest
  installPlanApproval: Automatic
  name: openshift-gitops-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
EOF
```

Kontrollera att operatorn installeras, vänta tills status är *Succeeded*:

```sh
$ oc get csv -n openshift-operators | grep ^openshift-gitops
openshift-gitops-operator.v1.19.0 Red Hat OpenShift GitOps 1.19.0 openshift-gitops-operator.v1.18.2 Succeeded
```

Kontrollera att ArgoCD-poddarna körs:

```sh
$ oc get pods -n openshift-gitops
NAME                                                         READY   STATUS    RESTARTS   AGE
cluster-f9c76c5b5-rxqrq                                      1/1     Running   0          8m31s
openshift-gitops-application-controller-0                    1/1     Running   0          8m30s
openshift-gitops-applicationset-controller-b8f9f84f5-vt2ps   1/1     Running   0          8m30s
openshift-gitops-dex-server-6b5c8c5d45-drzl7                 1/1     Running   0          8m30s
openshift-gitops-redis-56487564c7-645lp                      1/1     Running   0          8m30s
openshift-gitops-repo-server-7c8b5bdd44-whhkl                1/1     Running   0          8m30s
openshift-gitops-server-6dbd949c79-vpdp2                     1/1     Running   0          8m30s
```

#### Steg 3: Hämta URL och lösenord

För att få fram URL skriver du:

```sh
$ oc get route openshift-gitops-server -n openshift-gitops -o jsonpath='{.spec.host}'
openshift-gitops-server-openshift-gitops.apps.cluster.example.com
```

Lösenordet hittar du med:

```sh
$ oc get secret openshift-gitops-cluster -n openshift-gitops -o jsonpath='{.data.admin\.password}' | base64 -d
```

Vill du spara undan dem för senare i en fil kan du till exempel köra följande skript:

```sh
#!/usr/bin/env bash

ARGOCD_URL=$(oc get route openshift-gitops-server -n openshift-gitops -o jsonpath='{.spec.host}') 
ARGOCD_PASS=$(oc get secret openshift-gitops-cluster -n openshift-gitops -o jsonpath='{.data.admin\.password}' | base64 -d)

echo "ArgoCD URL: https://$ARGOCD_URL" > argocd.txt
echo "Username  : admin" >> argocd.txt
echo "Password  : ${ARGOCD_PASS}" >> argocd.txt
```

#### Steg 4: Logga in i ArgoCD WebUI

1. Öppna länken du fick fram i steg 3 (ovanför).
2. Logga in med:
	* Username: *admin*
	* Password: *det du fick fram i steg 3*
3. Du skall nu se ArgoCDs Dashboard.

![](argocd-dashboard.png)

### Metod 2: Via OpenShift Console (WebUI)


## Installera ArgoCD CLI (valfritt)

### macOS med Homebrew

Installera:

```sh
$ brew install argocd
```

Verifiera:

```sh
$ argocd version --client
argocd: v3.2.3+2b6251d
  BuildDate: 2025-12-24T13:59:43Z
  GitCommit: 2b6251dfedb54de40596272a73ed1fb19d740219
  GitTreeState: clean
  GoVersion: go1.25.5
  Compiler: gc
  Platform: darwin/arm64
```

### ==TODO== Använda ArgoCD CLI

## Verifiera installationen



## Förbered övningarna



# Resurser

- [OpenShift GitOps Docs](https://docs.openshift.com/gitops/latest/)
- [OpenShift GitOps recommended practices](https://developers.redhat.com/blog/2025/03/05/openshift-gitops-recommended-practices)
- [ArgoCD Getting Started](https://argo-cd.readthedocs.io/en/stable/getting_started/)
- [ArgoCD Best Practices](https://argo-cd.readthedocs.io/en/stable/user-guide/best_practices/)
