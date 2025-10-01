
# Práctica de Kubernetes con Minikube

Describo el paso a paso de cómo 4 servicios y 4 deployments y configurar un Ingress en Minikube, usando varios tipos de servicios (LoadBalancer, NodePort, ClusterIP, ingress).

---

## 1. Verificar el estado de Minikube

Antes de empezar, nos aseguramos de que Minikube y sus componentes estén funcionando correctamente:

```bash
minikube status
```

```
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

Obtenemos la IP de Minikube:

```bash
minikube ip
```

```
192.168.49.2
```

---

## 2. Crear un Deployment de Nginx

Creamos un deployment llamado `appnginx` con 2 réplicas:

```bash
kubectl create deployment appnginx --image=nginx --replicas=2
```

---

## 3. Exponer el Deployment con LoadBalancer

Exponemos `appnginx` mediante un servicio tipo **LoadBalancer**:

```bash
kubectl expose deployment appnginx --port=80 --target-port=8080 --type=LoadBalancer --name=svc-loadbalancer-nginx
```

Verificamos los servicios:

```bash
kubectl get svc
```

Al inicio, el `EXTERNAL-IP` aparecerá como `<pending>` hasta que iniciemos un túnel.

---


## 4. Iniciar el túnel de Minikube

Para que el LoadBalancer sea accesible desde nuestra máquina local, usamos:

```bash
minikube tunnel
```

Esto abrirá el puerto privilegiado (80) y nos dará un `EXTERNAL-IP` accesible localmente (`127.0.0.1`).

---
<img width="921" height="271" alt="image" src="https://github.com/user-attachments/assets/801446a7-365c-4d57-a672-ebb13bcbdfc5" />

## 5. Crear un Deployment de HTTPD y exponerlo como ClusterIP

```bash
kubectl create deployment apphttpd --image=httpd --replicas=1
kubectl expose deployment apphttpd --port=80 --target-port=80 --type=ClusterIP --name=svc-clusterip-httpd
```

Verificamos la conexión interna usando un pod temporal con `curl`:

```bash
kubectl run curl --image=curlimages/curl -it --rm --restart=Never -- curl http://svc-clusterip-httpd:80
```

Salida esperada:

```
<html><body><h1>It works!</h1></body></html>
```

---
<img width="921" height="93" alt="image" src="https://github.com/user-attachments/assets/0d9a2523-abad-4113-9080-29a5dbdc39cd" />


## 6. Crear un Deployment de Tomcat y exponerlo como NodePort

```bash
kubectl create deployment apptomcat --image=tomcat --replicas=2
kubectl expose deployment apptomcat --port=8080 --target-port=8080 --type=NodePort --name=svc-nodeport-tomcat
```

Obtenemos la URL para acceder al servicio:

```bash
minikube service svc-nodeport-tomcat
```

Esto abrirá automáticamente el navegador con la URL del NodePort.

<img width="921" height="393" alt="image" src="https://github.com/user-attachments/assets/4aa80e30-a20b-42f4-9494-02dfc0f9e4e2" />


---

## 7. Crear un Deployment de Python con un servidor HTTP

```bash
kubectl create deployment apppython --image=python --replicas=1 -- /bin/sh -c "python -m http.server 80"
kubectl expose deployment apppython --port=80 --target-port=80 --type=ClusterIP --name=svc-ingress
```

---

## 8. Configurar Ingress

Aplicamos la configuración de Ingress desde un archivo YAML:

```bash
kubectl apply -f ingress.yaml
```

Esto permitirá enrutar el tráfico HTTP hacia el servicio `apppython` usando reglas definidas en el archivo `ingress.yaml`.

---

<img width="921" height="724" alt="image" src="https://github.com/user-attachments/assets/4a025bfd-fe05-4324-ba4c-67791877f64c" />


### Resultado final

Al finalizar estos pasos, tenemos:

* Un deployment de **Nginx** con servicio LoadBalancer.
* Un deployment de **HTTPD** con servicio ClusterIP, accesible internamente.
* Un deployment de **Tomcat** con servicio NodePort, accesible desde el host.
* Un deployment de **Python HTTP** con servicio ClusterIP y enrutado por Ingress.
