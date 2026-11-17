---
title: "Boletín 10: Desplegando una aplicación desde AWS EKS"
---

# Boletín 10: Desplegando una aplicación desde AWS EKS

## Objetivos

En este laboratorio, se plantean una serie de actividades prácticas para aprender y explorar las diversas funcionalidades proporcionadas por EKS y cómo se integra con el resto de los servicios ofrecidos por AWS.

Después de completar este laboratorio, deberías ser capaz de:

- Crear un clúster Kubernetes para EKS mediante la herramienta eksctl.
- Crear un deployment y un service en EKS mediante kubectl.
- Desplegar un servicio NodePort y LoadBalancer en EKS.
- Llevar a cabo toda la instalación y despliegue de Kubernetes en EKS.

## Requerimientos

1. Disponer de acceso a los recursos de AWS a través de un sandbox de AWS Academy.

## Procedimiento

### Actividad 1. Usando eksctl para desplegar un clúster en EKS

En esta tarea, harás uso de CloudShell para instalar eksctl y crear un clúster de Kubernetes en AWS EKS. CloudShell está disponible desde la consola de servicios de AWS y proporciona un shell basado en navegador que ofrece acceso de línea de comandos a los recursos de AWS. AWS CloudShell incluye herramientas conocidas para la administración y creación de recursos instaladas previamente. Una de las herramientas que incluye es _kubectl_.

#### Actividad 1.1. Instalamos eksctl

- Ejecuta el siguiente comando en el terminal de CloudShell para descargar e instalar _eksctl_:

  ```bash
  ARCH=amd64
  PLATFORM=$(uname -s)_$ARCH
  curl -sLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$PLATFORM.tar.gz"
  tar -xzf eksctl_$PLATFORM.tar.gz -C /tmp && rm eksctl_$PLATFORM.tar.gz
  sudo mv /tmp/eksctl /usr/local/bin
  ```

- Ejecuta el siguiente comando para darle acceso desde la línea de comandos.

  ```bash
  . <(eksctl completion bash)
  ```

- Comprueba la versión de la aplicación.

  ```bash
  eksctl version
  ```

#### Actividad 1.2. Creamos un clúster de Kubernetes

- Instalamos algunas herramientas que facilitan la ejecución de los comandos. Entre estas herramientas están envsubst (desde GNU gettext) y bash-completion.

  ```bash
  sudo yum -y install jq gettext bash-completion
  ```

- Crea un fichero llamado `cluster.yaml` con el siguiente contenido. Utiliza un editor como nano o vim desde la línea de comandos.

  ```yaml
  apiVersion: eksctl.io/v1alpha5
  kind: ClusterConfig

  availabilityZones:
    - us-east-1a
    - us-east-1b

  metadata:
    name: ${EKS_CLUSTER_NAME}
    region: us-east-1
    version: "1.37"

  iam:
    serviceRoleARN: ${EKS_LABUSER_ROLE}

  vpc:
    cidr: 10.42.0.0/16
    clusterEndpoints:
      privateAccess: true
      publicAccess: true

  nodeGroups:
    - name: ng-1
      instanceType: m5.large
      desiredCapacity: 3
      volumeSize: 80
      iam:
        instanceRoleARN: ${EKS_LABUSER_ROLE}
  ```

- El fichero yaml requiere dos variables de entorno para su definición. Una es `EKS_CLUSTER_NAME` con el nombre del clúster:

  ```bash
  export EKS_CLUSTER_NAME=eks-workshop
  ```

- Otra variable de entorno es `EKS_LABUSER_ROLE` que debe incluir el ARN del role de tu usuario. Obtén el ARN con el siguiente comando y después asigna su valor de manera similar a cómo lo hiciste con `EKS_CLUSTER_NAME`:

  ```bash
  aws iam get-role --role-name LabRole --query 'Role.Arn' --output text
  export EKS_LABUSER_ROLE=<salida del comando anterior>
  ```

- Aplica el archivo de configuración con el siguiente comando y crea el clúster Kubernetes (esto puede llevar **entre 15 y 20 minutos**):

  ```bash
  cat cluster.yaml | envsubst | eksctl create cluster -f - --timeout=50m
  ```

- Tras recibir la confirmación de su creación, usa el siguiente comando para configurar el uso de `kubectl` en el terminal:

  ```bash
  aws eks update-kubeconfig --name eks-workshop
  ```

### Actividad 2. Revisando el clúster con kubectl y la consola AWS del servicio EKS

En esta actividad revisarás el clúster Kubernetes que acabas de crear usando tanto kubectl desde CloudShell como desde la consola AWS del servicio EKS.

- Desde la consola CloudShell ejecuta los siguientes comandos para verificar que coinciden con los datos del fichero `cluster.yaml`:

  ```bash
  kubectl get nodes -o wide
  kubectl describe node
  ```

- Desde la consola AWS accede al servicio EKS y selecciona el clúster Kubernetes que acabas de crear. Verifica que la información que se muestra coincide con los datos del fichero `cluster.yaml`.
  - Revisa los datos de Información General.
  - Revisa los datos de Computación.
  - Revisa los datos de Redes.

### Actividad 3. Desplegando una aplicación y accediendo al servicio remotamente

En esta actividad crearás un deployment para dos pods nginx y comprobarás el funcionamiento de un servicio `NodePort` y un servicio `LoadBalancer` para acceder a los pods.

#### Actividad 3.1. Creamos un deployment en el clúster Kubernetes

- Define y aplica un archivo de deployment. Crea un archivo `nginx-deployment.yaml` con el siguiente contenido. Este manifesto define un Deployment, el cual crea un ReplicaSet que activa dos pods nginx.

  ```yaml
  apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: nginx-deployment
    labels:
      app: nginx
  spec:
    replicas: 2
    selector:
      matchLabels:
        app: nginx
    template:
      metadata:
        labels:
          app: nginx
      spec:
        containers:
          - name: nginx
            image: nginx:1.14.2
            ports:
              - containerPort: 80
  ```

- Crea el deployment.

  ```bash
  kubectl apply -f nginx-deployment.yaml
  ```

- Verifica que los pods están en ejecución y tienen su propia IP interna.

  ```bash
  kubectl get pods -l 'app=nginx' -o wide
  ```

#### Actividad 3.2. Creamos un servicio NodePort en el clúster Kubernetes

- Para crear un servicio NodePort, crea un fichero llamado `nodeport.yaml` con el siguiente contenido:

  ```yaml
  apiVersion: v1
  kind: Service
  metadata:
    name: nginx-service-nodeport
  spec:
    type: NodePort
    selector:
      app: nginx
    ports:
      - protocol: TCP
        port: 80
        targetPort: 80
  ```

- Crea el servicio.

  ```bash
  kubectl create -f nodeport.yaml
  ```

- Obtén información sobre el servicio.

  ```bash
  kubectl get service/nginx-service-nodeport
  ```

- Comprueba las direcciones IP accesibles desde Internet para cada nodo.

  ```bash
  kubectl get nodes -o wide
  ```

- El servicio es accesible desde Internet, pero debes configurar el grupo de seguridad de manera adecuada. Hazlo y accede al servicio nginx de cada nodo desde tu navegador.
- Borra el servicio NodePort.

  ```bash
  kubectl delete service nginx-service-nodeport
  ```

#### Actividad 3.3. Creamos un servicio LoadBalancer en el clúster Kubernetes

- Para crear un servicio LoadBalancer, crea un fichero llamado `loadbalancer.yaml` con el siguiente contenido:

  ```yaml
  apiVersion: v1
  kind: Service
  metadata:
    name: nginx-service-loadbalancer
  spec:
    type: LoadBalancer
    selector:
      app: nginx
    ports:
      - protocol: TCP
        port: 80
        targetPort: 80
  ```

- Crea el servicio.

  ```bash
  kubectl create -f loadbalancer.yaml
  ```

- Obtén información sobre el servicio.

  ```bash
  kubectl get service/nginx-service-loadbalancer
  ```

- El servicio es accesible desde Internet, pero debes configurar el grupo de seguridad de manera adecuada. Hazlo y accede al servicio nginx a través del Balanceador de Carga.

> **OJO**
>
> El balanceador de carga puede tardar 2-5 minutos en resolver correctamente el enrutamiento. Durante este tiempo, aparecerá como creado, pero no dará respuesta.

### Actividad 4. Revisando el deployment y el servicio LoadBalancer con la consola AWS del servicio EKS

En esta actividad revisarás los pods y el servicio LoadBalancer usando la consola AWS del servicio EKS.

- Desde la consola AWS accede al servicio EKS y selecciona el clúster Kubernetes que acabas de crear. Verifica que la información que se muestra coincide con los datos usados en la actividad anterior.
  - Revisa los datos de Recursos -> Pods, y selecciona cada uno de los pods nginx.
  - Revisa los datos de Recursos -> Implementaciones, y selecciona el correspondiente a nginx.
  - Revisa los datos de Recursos -> Servicios, y selecciona el correspondiente a LoadBalancer.

### Actividad 5. Limpieza de la actividad

Debemos eliminar los clústeres creados en Amazon EKS. Hazlo desde la consola AWS para EKS seleccionando el clúster y pulsando el botón Eliminar.

Recuerda también que, para hacer un uso responsable de los recursos en la nube, el laboratorio de AWS Academy debe cerrarse presionando el botón End Lab desde la plataforma.

## Entregable

El informe escrito de cada equipo debe presentarse en formato PDF e incluir los elementos listados a continuación:

- Título y autores.
- Realización y explicación de las actividades anteriores.
- Capturas de pantalla y salida de los comandos más significativos que muestren la realización de las actividades anteriores. Cuando haya una salida muy extensa, copia sólo aquello que consideres significativo.
- Preguntas cortas:
  - En la Actividad 1, ¿qué significa cada campo del fichero cluster.yaml?
  - En la Actividad 2, ¿qué imagen AMI utiliza por defecto para los nodos?
  - En la Actividad 3, ¿qué significa cada campo del fichero loadbalancer.yaml?
  - En la Actividad 4, ¿dónde puedes consultar la ruta para acceder al servicio nginx desde Internet?
- Actividades adicionales:
  - En la Actividad 3 se crean los servicios NodePort y LoadBalancer a partir de un fichero, pero también es posible crearlos usando el comando kubectl expose. ¿Cuál sería el comando correspondiente para crear cada servicio sin requerir el uso de ficheros?
  - Actualiza la versión del nginx a la 1.23.4. Hazlo usando el comando kubectl y actualizando el fichero YAML. ¿Se podría hacer sólo usando el comando kubectl? Verifica el cambio tanto con kubectl como en la consola AWS del servicio EKS.
  - Vuelve a la versión anterior de nginx 1.14.2 (u otra más reciente). Hazlo usando el comando kubectl y sus opciones de recuperación. Verifica el cambio tanto con kubectl como en la consola AWS del servicio EKS.
- Preguntas que requieren razonamiento:
  - ¿En qué casos crees que puede ser útil el uso de un servicio NodePort? ¿y en qué casos puede ser útil el uso de un servicio LoadBalancer?
  - ¿La consola AWS del servicio EKS te permite realizar la misma gestión y acciones que se pueden hacer con kubectl desde la línea de comandos? ¿Cuál es el uso principal de la consola AWS del servicio EKS?
  - ¿Qué ventajas encuentras al usar Kubernetes de manera integrada en un proveedor de Cloud como AWS?
  - Imagina que dispones de una aplicación basada en microservicios que está desplegada en Kubernetes, ¿cómo crees que un pipeline CI/CD podría comunicarse con Kubernetes ante una actualización de la aplicación?
- Declaración del uso de IA (cuáles y para qué).
- Bibliografía (si se utilizaron recursos externos).
