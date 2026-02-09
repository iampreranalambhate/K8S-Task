# Kubernetes Test – Answers

## K8S Task 1 (MCQ)

**Q1. What is the smallest unit that Kubernetes deploys?**  
A. Node  
B. Pod  
C. Service  
D. Container  

ANSWER: **B. Pod**

---
**Q2. Which Kubernetes object is used to expose pods to network traffic?**  
A. Pod  
B. Deployment  
C. Service  
D. Namespace  

ANSWER: **C. Service**

---
**Q3. Which Service type is used only for internal communication inside the cluster?**  
A. NodePort  
B. LoadBalancer  
C. ClusterIP  
D. ExternalName  

ANSWER: **C. ClusterIP**

---
**Q4. You want to access an application using `<NodeIP>:<Port>`. Which Service type should you use?**  
A. ClusterIP  
B. NodePort  
C. LoadBalancer  
D. Headless  

ANSWER: **B. NodePort**

---
**Q5. Which Service type is mainly used in cloud environments to expose applications externally?**  
A. ClusterIP  
B. NodePort  
C. LoadBalancer  
D. ExternalName  

ANSWER: **C. LoadBalancer**

---
**Q6. A pod is deleted accidentally. Which pod type can automatically recreate it?**  
A. Standalone Pod  
B. Static Pod  
C. Pod managed by Deployment  
D. Init Pod  

ANSWER: **C. Pod managed by Deployment**

---
**Q7. Which pod type is used to run initialization tasks before the main container starts?**  
A. Sidecar Pod  
B. Init Pod  
C. Static Pod  
D. Multi-container Pod  

ANSWER: **B. Init Pod**

---
**Q8. Containers inside the same pod communicate using:**  
A. Different IP addresses  
B. Service only  
C. Same IP address  
D. External LoadBalancer  

ANSWER: **C. Same IP address**

---
**Q9. Which Service assigns a stable internal IP address automatically?**  
A. NodePort  
B. LoadBalancer  
C. ClusterIP  
D. ExternalName  

ANSWER: **C. ClusterIP**

---
**Q10. You created a Service, but traffic is not reaching the pod. What is the most common reason?**  
A. Wrong image  
B. Label mismatch  
C. Pod crash  
D. Node failure  

ANSWER: **B. Label mismatch**

---
**Q11. Which Kubernetes component provides DNS-based service discovery?**  
A. kubelet  
B. kube-proxy  
C. CoreDNS  
D. Scheduler  

ANSWER: **C. CoreDNS**

---
**Q12. You want a pod to always run on a specific node. Which pod type is used?**  
A. Init Pod  
B. Sidecar Pod  
C. Static Pod  
D. Ephemeral Pod  

ANSWER: **C. Static Pod**

---
**Q13. Which Service type exposes a fixed port on every node?**  
A. ClusterIP  
B. NodePort  
C. LoadBalancer  
D. ExternalName  

ANSWER: **B. NodePort**

---
**Q14. You want pods inside the cluster to access an application using a DNS name. Which Service type should you use?**  
A. NodePort  
B. LoadBalancer  
C. ClusterIP  
D. ExternalName  

ANSWER: **C. ClusterIP**

---
**Q15. Which command shows the IP address of a pod?**  
A. kubectl get nodes  
B. kubectl logs pod  
C. kubectl get pods -o wide  
D. kubectl describe service  

ANSWER: **C. kubectl get pods -o wide**

---
**Q16. You created a LoadBalancer Service in a local cluster. What usually happens?**  
A. External IP is assigned immediately  
B. External IP stays pending  
C. Pod is deleted  
D. Service creation fails  

ANSWER: **B. External IP stays pending**

---
**Q17. Which pod type is commonly used to support a main application with logging or monitoring?**  
A. Init Pod  
B. Standalone Pod  
C. Sidecar Pod  
D. Static Pod  

ANSWER: **C. Sidecar Pod**

---
**Q18. Which Service field decides which pods receive traffic?**  
A. ports  
B. type  
C. selector  
D. metadata  

ANSWER: **C. selector**

---
**Q19. Which command is used to list all Services in a namespace?**  
A. kubectl get pods  
B. kubectl get svc  
C. kubectl describe pod  
D. kubectl logs svc  

ANSWER: **B. kubectl get svc**

---
**Q20. Two pods in the same namespace want to communicate. What is the recommended Kubernetes way?**  
A. Use pod IP directly  
B. Use Service name  
C. Use node IP  
D. Use external IP  

ANSWER: **B. Use Service name**

---

## K8S Task 2 (Practical Assignment)

You are given an application image that runs a web server.
Perform the following steps:
1. Create a Deployment that runs the application with at least 2 pods.
2. Ensure all pods are created successfully and are in Running state.
3. Create a NodePort Service to expose the application.
4. Access the application from a browser using:
http://NodeIP:NodePort
5. Verify that the application output is visible in the browser.
6. Take a screenshot of the browser output.
7. Create a README.md file and add:
Deployment name
Service type used
URL used to access the application
Screenshot of the browser output
8. Push the README.md file to a Git repository and submit the repository link.

### Deployment YAML (`deployment.yml`)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: task2-webapp-deploy
spec:
  replicas: 2
  selector:
    matchLabels:
      app: task2-webapp
  template:
    metadata:
      labels:
        app: task2-webapp
    spec:
      containers:
        - name: nginx-container
          image: nginx:latest
          ports:
            - containerPort: 80
```

### Deployment YAML (`service-nodeport.yaml`)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: task2-webapp-nodeport-svc
spec:
  type: NodePort
  selector:
    app: task2-webapp
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

### Final Output
![Browser Output](Final_SS.png)


