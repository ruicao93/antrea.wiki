## Q: Does K8s support Windows master?

**No**. Windows is only supported as a worker node in the Kubernetes architecture and component matrix. 

This means that a Kubernetes cluster must always include Linux master nodes, zero or more Linux worker nodes, and zero or more Windows worker nodes.

https://kubernetes.io/docs/setup/production-environment/windows/intro-windows-in-kubernetes/#control-plane