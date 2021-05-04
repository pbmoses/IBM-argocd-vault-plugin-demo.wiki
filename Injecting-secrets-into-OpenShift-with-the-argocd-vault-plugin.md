To allow for more secure GitOps practices, secrets should never be stored in Git. Presently there’s various solutions to cover secret injection into OpenShift which include External Secrets, Bitnami  and what I've seen request often, HashiCorp Vault. The end goal is simple. Secrets stored in Vault which are able to be retrieved by OpenShift and injected in OpenShift. A how to and the toole reuired are laid out below. 

## Required
**A working OpenShift Cluster or equivalent**

If a cluster is not available, you can use Code Ready Containers from Red Hat to hone your skills.
https://developers.redhat.com/products/codeready-containers/overview

**ArgoCD**

For this demonstration, I am utilizing the OpenShift Operator Hub provided GitOps operator, which includes an implementation of ArgoCD. Also for this demonstration, I have built a custom repo-server image, a critical part of the ArgoCD stack, which will include the ArgoCD Vault Plugin. https://github.com/redhat-developer/gitops-operator

**An implementation of Hashicorp Vault**
A full enterprise demo is out of the scope of this demo, I will utilize an dev/ephemeral implementation of Vault and configure this through the pods themselves. This is not intended for production, rather it is a quick and dirty way to have a configured Vault for a proof of concept.  https://learn.hashicorp.com/tutorials/vault/kubernetes-openshift?in=vault/kubernetes

**The IBM ArgoCD-Vault plugin** 

We will use the Kubernetes authentication method for this demo. 
https://github.com/IBM/argocd-vault-plugin

## Hashicorp Vault Installation and configuration

While logged into our OpenShift Cluster, we will install Vault via a Helm chart. My personal preference is operators via the Operator Hub however, the currently Vault release is a tad new, so I proceeded with the Helm chart. We will be utilizing kubernetes authentication over the other methods offered, Approle, Git and IBM. 

```
[pmo@pmo-rhel ~]$ oc new-project vault
[pmo@pmo-rhel ~]$helm repo add hashicorp https://helm.releases.hashicorp.com
[pmo@pmo-rhel ~]$ helm install vault hashicorp/vault --set \ "global.openshift=true" --set "server.dev.enabled=true"
```
After allowing the install complete we should have a working dev setup of Vault:

```
[pmo@pmo-rhel ~]$ oc get pods
NAME                                        READY   STATUS    RESTARTS   AGE
vault-0                                     1/1     Running   0          22h
vault-agent-injector-56d7d5d4fd-4wp5k       1/1     Running   0          22h
```

We will quickly walk through configuring Vault. This demo is done at the pod level which is not recommended for anything outside of testing, this manner was chosen in order to quickly show a proof of concept. We will need to successfully complete the following 7 steps to have a functioning Vault environment:
* Enable Kubernetes Auth
* Write the kubernetes config to auth/kubernetes/config; your cluster host and port can be retrieved from `oc cluster-info`
* Create a secret named supersecret consisting of a username and password
* Verify the secret exists
* Create a policy for the secret(s)
* Create an authentication role
* In Openshift create a service account 

**Enable Kubernetes Auth**
```
[pmo@pmo-rhel ~]$ oc rsh vault-0
# vault auth enable kubernetes
Success! Enabled kubernetes auth method at: kubernetes/
```
**Write the Kubernetes Config**
```
# vault write auth/kubernetes/config \
    token_reviewer_jwt="$(cat/var/run/secrets/kubernetes.io/serviceaccount/token)" \
    kubernetes_host="https://$KUBERNETES_PORT_443_TCP_ADDR:443" \
    kubernetes_ca_cert=@/var/run/secrets/kubernetes.io/serviceaccount/ca.crt
Success! Data written to: auth/kubernetes/config
```
**Create a secret**
```
oc rsh vault-0
# vault kv put secret/vplugin/supersecret username="pmo" \
    password="gopadres"
```
**Verify the secret exists**
```
# vault kv get secret/vplugin/supersecret
====== Metadata ======
Key              Value
---              -----
created_time     2021-05-02T21:55:39.118828443Z
deletion_time    n/a
destroyed        false
version          2

====== Data ======
Key         Value
---         -----
password    gopadres
username    pmo

```
**Create a policy for the secret**
```
#vault policy write webapp - <<EOF
path "secret/data/vplugin/supersecret" {
  capabilities = ["read"]
}
EOF
```
**Create an authentication role**
```
#vault write auth/kubernetes/role/vplugin \
    bound_service_account_names=vplugin \
    bound_service_account_namespaces=vplugindemo \
    policies=vplugin \
    ttl=24h
```

**Create a service account**
```
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: vplugin
---
oc apply -f vplugin.yml
```
At this point we shoul dhave Vault installed and configure and be ready to move to ArgoCD and the plugin!

## ArgoCD Installation and Configuration
The Red Hat Gitops operator provides ArgoCD, if you do not already have the resource present on your cluster, apply the following manifest:
```
apiVersion: operators.coreos.com/v1alpha1
kind: CatalogSource
metadata:
  name: gitops-service-source
  namespace: openshift-marketplace
spec:
  displayName: 'Gitops Service by Red Hat'
  image: 'quay.io/redhat-developer/gitops-backend-operator-index:v0.0.1'
  publisher: 'Red Hat Developer'
  sourceType: grpc
```
After applying the CatalogSource, we should see the Gitops operator available in the Operator Hub. You can now install this operator which will create the openshift-gitops namespace and install the needed tools. 

![Operatorhub listing](https://github.com/pbmoses/vplugin-demo/blob/main/operatorhub-listing.png)
