To allow for more secure GitOps practices, secrets should never be stored in Git. Presently there’s various solutions which include External Secrets, Bitnami and for me, the most requested secrets manager recently has been HashiCorp Vault. The end goal is simple. Secrets stored in Vault which are able to be retrieved by OpenShift and injected in OpenShift. 


There are various moving parts to achieve our end goal:

**A working OpenShift Cluster or equivalent**
If this is not available, you can use Code Ready Containers from Red Hat to hone your skills.
https://developers.redhat.com/products/codeready-containers/overview

**ArgoCD**
For this demonstration, I am utilizing the OpenShift Operator Hub provided GitOps operator, which includes an implementation of ArgoCD. Also for this demonstration, I have built a custom repo-server image, a critical part of the ArgoCD stack, which will include the ArgoCD Vault Plugin. https://github.com/redhat-developer/gitops-operator

**An implementation of Hashicorp Vault**
A full enterprise demo is out of the scope of this demo, I will utilize an dev/ephemeral implementation of Vault and configure this through the pods themselves. This is not intended for production, rather it is a quick and dirty way to have a configured Vault for a proof of concept.  https://learn.hashicorp.com/tutorials/vault/kubernetes-openshift?in=vault/kubernetes

The IBM ArgoCD-Vault plugin. We will use the Kubernetes authentication method for this demo. 
https://github.com/IBM/argocd-vault-plugin
