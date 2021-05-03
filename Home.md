

To allow for more secure GitOps practices, secrets should never be stored in Git. Presently there’s various solutions which include External Secrets, Bitnami and for me, the most requested secrets manager recently has been HashiCorp Vault. The end goal is simple. Secrets stored in Vault which are able to be retrieved by OpenShift and injected in OpenShift. 


There are various moving parts to achieve our end goal:

**A working OpenShift Cluster or equivalent**

If this is not available, you can use Code Ready Containers from Red Hat to hone your skills.
https://developers.redhat.com/products/codeready-containers/overview

**ArgoCD**

For this demonstration, I am utilizing the OpenShift Operator Hub provided GitOps operator, which includes an implementation of ArgoCD. Also for this demonstration, I have built a custom repo-server image, a critical part of the ArgoCD stack, which will include the ArgoCD Vault Plugin. https://github.com/redhat-developer/gitops-operator

**An implementation of Hashicorp Vault**

A full enterprise demo is out of the scope of this demo, I will utilize an dev/ephemeral implementation of Vault and configure this through the pods themselves. This is not intended for production, rather it is a quick and dirty way to have a configured Vault for a proof of concept.  https://learn.hashicorp.com/tutorials/vault/kubernetes-openshift?in=vault/kubernetes

**The IBM ArgoCD-Vault plugin** 

We will use the Kubernetes authentication method for this demo. 
https://github.com/IBM/argocd-vault-plugin

## **Hasicorp Vault**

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

**Enable Kubernetes Auth**
```
[pmo@pmo-rhel ~]$ oc rsh vault-0
# vault auth enable kubernetes
Success! Enabled kubernetes auth method at: kubernetes/
```
```
# vault write auth/kubernetes/config \
    token_reviewer_jwt="$(cat/var/run/secrets/kubernetes.io/serviceaccount/token)" \
    kubernetes_host="https://$KUBERNETES_PORT_443_TCP_ADDR:443" \
    kubernetes_ca_cert=@/var/run/secrets/kubernetes.io/serviceaccount/ca.crt
Success! Data written to: auth/kubernetes/config
```

After exiting the Vault pod, we will create a service account and apply that configuration. 
```
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: vplugin
---
oc apply -f vplugin.yml
```



