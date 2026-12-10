---
title: "Boletín 11: IaC con AWS CloudFormation, Terraform y GitHub Actions"
---

# Boletín 11: IaC con AWS CloudFormation, Terraform y GitHub Actions

## Objetivos

En este laboratorio, se plantean una serie de actividades prácticas para aprender y explorar las diversas funcionalidades proporcionadas por CloudFormation y Terraform, y cómo es posible implementar una infraestructura AWS automáticamente.

- Utilizar AWS CloudFormation para implementar una capa de redes de nube virtual privada (VPC) y una capa de aplicación que haga referencia a la capa de redes.
- Explorar plantillas con template studio de AWS CloudFormation.
- Instalar y utilizar Terraform para implementar una instancia EC2.
- Conectar GitHub Actions con AWS.

## Requerimientos

1. Disponer de acceso a los recursos de AWS a través de un sandbox de AWS Academy.

## Procedimiento

### Grupo de actividades 1. Uso de AWS CloudFormation

En este grupo de actividades crearás la infraestructura de la siguiente figura usando AWS CloudFormation.

![Arquitectura: plantillas de AWS CloudFormation, pilas de AWS CloudFormation, Lab VPC 10.0.0.0/16 con gateway de Internet, subred pública 10.0.0.0/24, tabla de enrutamiento, grupo de seguridad con servidor web y volumen de EBS asociado](assets/boletin11/1-arquitectura-cloudformation.png)

#### Actividad 1. Implementación de una capa de redes

Es una buena práctica implementar la infraestructura por capas. De este modo, las plantillas pueden reutilizarse entre sistemas. Por ejemplo, puedes implementar una topología de red común entre los entornos de desarrollo, prueba y producción, o implementar una base de datos estándar para varias aplicaciones.

En esta tarea, implementarás una plantilla de AWS CloudFormation que crea una capa de redes mediante la VPC de Amazon.

- Guarda el siguiente contenido en un fichero llamado `lab-network.yaml`. Revisa la plantilla para ver cómo se definen los recursos de AWS.

```yaml
AWSTemplateFormatVersion: 2010-09-09
Description: >-
  Network Template: Sample template that creates a VPC with DNS and public IPs enabled.

# This template creates:
#   VPC
#   Internet Gateway
#   Public Route Table
#   Public Subnet

######################
# Resources section
######################

Resources:
  ## VPC

  VPC:
    Type: AWS::EC2::VPC
    Properties:
      EnableDnsSupport: true
      EnableDnsHostnames: true
      CidrBlock: 10.0.0.0/16

  ## Internet Gateway

  InternetGateway:
    Type: AWS::EC2::InternetGateway

  VPCGatewayAttachment:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref VPC
      InternetGatewayId: !Ref InternetGateway

  ## Public Route Table

  PublicRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref VPC

  PublicRoute:
    Type: AWS::EC2::Route
    DependsOn: VPCGatewayAttachment
    Properties:
      RouteTableId: !Ref PublicRouteTable
      DestinationCidrBlock: 0.0.0.0/0
      GatewayId: !Ref InternetGateway

  ## Public Subnet

  PublicSubnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: 10.0.0.0/24
      AvailabilityZone: !Select
        - 0
        - !GetAZs
          Ref: AWS::Region

  PublicSubnetRouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PublicSubnet
      RouteTableId: !Ref PublicRouteTable

  PublicSubnetNetworkAclAssociation:
    Type: AWS::EC2::SubnetNetworkAclAssociation
    Properties:
      SubnetId: !Ref PublicSubnet
      NetworkAclId: !GetAtt
        - VPC
        - DefaultNetworkAcl

######################
# Outputs section
######################

Outputs:
  PublicSubnet:
    Description: The subnet ID to use for public web servers
    Value: !Ref PublicSubnet
    Export:
      Name: !Sub "${AWS::StackName}-SubnetID"

  VPC:
    Description: VPC ID
    Value: !Ref VPC
    Export:
      Name: !Sub "${AWS::StackName}-VPCID"
```

- Abre la consola de servicios de AWS y busca CloudFormation.
- Elige **Crear pila** > **Con recursos nuevos (estándar)** y configura los ajustes según la figura:

![Pantalla Crear pila: "Seleccione una plantilla existente" y "Cargar un archivo de plantilla"](assets/boletin11/2-crear-pila.png)

- Elige el fichero `lab-network.yaml` que creaste y elige **Siguiente**.
- A continuación, indica el nombre de la pila `lab-network` y elige **Siguiente**.
- En la sección **Etiquetas**, inserta estos valores:
  - Clave: `application`
  - Valor: `inventory`
- Elige **Siguiente**, revisa los datos de la pila y finalmente selecciona **Enviar**.

La plantilla será utilizada ahora por AWS CloudFormation para generar una pila de recursos en la cuenta de AWS. Las etiquetas especificadas se propagan automáticamente a los recursos que se crean, lo que facilita la identificación de los recursos que utilizan determinadas aplicaciones.

- Selecciona la pestaña **Información de la pila** y espera a que el estado cambie a `CREATE_COMPLETE`. Selecciona **Actualizar** cada 15 segundos para actualizar la pantalla, si fuese necesario.
- Selecciona la pestaña **Recursos**. Verás una lista de los recursos creados por la plantilla.
- Haz clic en la pestaña **Eventos** y desplázate por el registro de eventos. El registro de eventos muestra (de más reciente a menos reciente) las actividades realizadas por AWS CloudFormation. Algunos ejemplos de eventos son el inicio de la creación de un recurso y la finalización de la creación del recurso. Cualquier error encontrado durante la creación de la pila se consignará en esta pestaña.
- Elige la pestaña **Salidas**. Una pila de CloudFormation puede proporcionar información de resultados, como el ID de recursos específicos y enlaces a recursos.

Los resultados también pueden utilizarse para proporcionar valores a otras pilas. Esto se muestra en la columna **Nombre de exportación**. En este caso, los ID de VPC y subred reciben nombres de exportación para que otras pilas puedan recuperar los valores. A continuación, estas otras pilas pueden crear recursos dentro de la VPC y la subred que se acaban de crear. Utilizarás estos valores en la siguiente actividad.

- Elige la pestaña **Plantilla**. Esta pestaña muestra la plantilla que se utilizó para crear la pila, es decir, la plantilla que se cargó al crear la pila. No dudes en examinar la plantilla y ver los recursos que se crearon. También puedes explorar la sección `Outputs` al final (esta sección define qué valores exportar).

#### Actividad 2. Implementación de una capa de aplicación

Ahora que has desplegado la capa de red, implementarás una capa de aplicación que contiene una instancia de Amazon EC2 y un grupo de seguridad. La plantilla de AWS CloudFormation importará los ID de VPC y subred de las salidas de la pila de CloudFormation existente. A continuación, utilizarás esta información para crear el grupo de seguridad en la VPC y la instancia de EC2 en la subred.

- Guarda el siguiente contenido en un fichero llamado `lab-application.yaml`. Revisa la plantilla para ver cómo se definen los recursos de AWS.

```yaml
AWSTemplateFormatVersion: 2010-09-09
Description: >-
  Application Template: Demonstrates how to reference resources from a different stack.
  This template provisions an EC2 instance in a VPC Subnet provisioned in a different stack.

# This template creates:
#   Amazon EC2 instance
#   Security Group

######################
# Parameters section
######################

Parameters:
  NetworkStackName:
    Description: >-
      Name of an active CloudFormation stack that contains the networking
      resources, such as the VPC and subnet that will be used in this stack.
    Type: String
    MinLength: 1
    MaxLength: 255
    AllowedPattern: "^[a-zA-Z][-a-zA-Z0-9]*$"
    Default: lab-network

  AmazonLinuxAMIID:
    Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
    Default: /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64

######################
# Resources section
######################

Resources:
  WebServerInstance:
    Type: AWS::EC2::Instance
    Metadata:
      "AWS::CloudFormation::Init":
        configSets:
          All:
            - ConfigureSampleApp
        ConfigureSampleApp:
          packages:
            yum:
              httpd: []
          files:
            /var/www/html/index.html:
              content: |
                <img src="https://s3.amazonaws.com/cloudformation-examples/cloudformation_graphic.png" alt="AWS CloudFormation Logo"/>
                <h1>Congratulations, you have successfully launched the AWS CloudFormation sample.</h1>
              mode: 000644
              owner: apache
              group: apache
          services:
            systemd:
              httpd:
                enabled: true
                ensureRunning: true
    Properties:
      InstanceType: t3.micro
      ImageId: !Ref AmazonLinuxAMIID
      NetworkInterfaces:
        - GroupSet:
            - !Ref WebServerSecurityGroup
          AssociatePublicIpAddress: true
          DeviceIndex: 0
          DeleteOnTermination: true
          SubnetId:
            Fn::ImportValue: !Sub ${NetworkStackName}-SubnetID
      Tags:
        - Key: Name
          Value: Web Server
      UserData:
        Fn::Base64: !Sub |
          #!/bin/bash -xe
          dnf update -y aws-cfn-bootstrap
          # Install the files and packages from the metadata
          /opt/aws/bin/cfn-init -v --stack ${AWS::StackName} --resource WebServerInstance --configsets All --region ${AWS::Region}
          # Signal the status from cfn-init
          /opt/aws/bin/cfn-signal -e $? --stack ${AWS::StackName} --resource WebServerInstance --region ${AWS::Region}
    CreationPolicy:
      ResourceSignal:
        Timeout: PT5M

  DiskVolume:
    Type: AWS::EC2::Volume
    Properties:
      Size: 100
      AvailabilityZone: !GetAtt WebServerInstance.AvailabilityZone
      Tags:
        - Key: Name
          Value: Web Data
    DeletionPolicy: Snapshot

  DiskMountPoint:
    Type: AWS::EC2::VolumeAttachment
    Properties:
      InstanceId: !Ref WebServerInstance
      VolumeId: !Ref DiskVolume
      Device: /dev/sdh

  WebServerSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Enable HTTP ingress
      VpcId:
        Fn::ImportValue: !Sub ${NetworkStackName}-VPCID
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0
      Tags:
        - Key: Name
          Value: Web Server Security Group

######################
# Outputs section
######################

Outputs:
  URL:
    Description: URL of the sample website
    Value: !Sub "http://${WebServerInstance.PublicDnsName}"
```

- Elige **Crear pila** y utiliza el fichero que acabas de crear.
- A continuación, indica el nombre de la pila `lab-application` y verifica el valor de los parámetros. El parámetro `NetworkStackName` (nombre de la pila de red) indica a la plantilla el nombre de la primera pila que creaste (`lab-network`), para que pueda recuperar valores de sus salidas.
- En la sección **Etiquetas**, inserta estos valores:
  - Clave: `application`
  - Valor: `inventory`
- Elige **Siguiente**, revisa los datos de la pila y finalmente selecciona **Enviar**.

Mientras se crea la pila, examina los detalles en la pestaña **Eventos** y en la pestaña **Recursos**. Puedes supervisar el progreso del proceso de creación de recursos y su estado.

- En la pestaña **Información de la pila**, espera a que el estado cambie a `CREATE_COMPLETE`.
- Elige la pestaña **Salidas** y copia la URL que se muestra, abre una nueva pestaña del navegador web y pega la URL.

La pestaña del navegador abrirá la aplicación, que se ejecuta en el servidor web que creó esta nueva pila de CloudFormation.

Una pila de CloudFormation puede utilizar valores de referencia de otra pila de CloudFormation. Por ejemplo, esta parte de la plantilla `lab-application.yaml` hace referencia a la plantilla `lab-network.yaml`:

```yaml
WebServerSecurityGroup:
  Type: AWS::EC2::SecurityGroup
  Properties:
    GroupDescription: Enable HTTP ingress
    VpcId:
      Fn::ImportValue: !Sub ${NetworkStackName}-VPCID
```

La última línea utiliza el nombre de la pila de red que proporcionaste (`lab-network`) cuando se creó la pila. Importa el valor de `lab-network-VPCID` de las salidas de la primera pila. A continuación, inserta el valor en el campo `VpcId` de la definición del grupo de seguridad. El resultado es que el grupo de seguridad se crea en la VPC creada por la primera pila.

Este es otro ejemplo, que está en la plantilla de CloudFormation que acabas de utilizar para crear la pila de aplicaciones. Este código de plantilla coloca la instancia de EC2 en la subred creada por la pila de red:

```yaml
SubnetId:
  Fn::ImportValue: !Sub ${NetworkStackName}-SubnetID
```

Toma el ID de subred de la pila `lab-network` y lo utiliza en la pila `lab-application` para iniciar la instancia en la subred pública, que fue creada por la primera pila.

#### Actividad 3. Actualización de una pila

AWS CloudFormation también puede actualizar una pila que ya se ha implementado. Cuando actualizas una pila, AWS CloudFormation solo modifica o reemplaza los recursos que cambian. Los recursos que no se modifican se dejan como están.

En esta tarea, actualizarás la pila `lab-application` para modificar una configuración del grupo de seguridad.

En primer lugar, examinarás la configuración actual del grupo de seguridad.

- Desde la consola de EC2, selecciona **Grupos de seguridad**.
- Selecciona la casilla de verificación de `lab-application-WebServerSecurityGroup-…` y elige la pestaña **Reglas de entrada**.

Actualmente, solo hay una regla en el grupo de seguridad. La regla permite el tráfico HTTP.

Ahora volverás a AWS CloudFormation para actualizar la pila.

- Guarda el siguiente contenido en un fichero llamado `lab-application2.yaml`. Es igual que `lab-application.yaml`, pero incluye una regla adicional en el grupo de seguridad para permitir el tráfico entrante SSH (puerto 22):

  ```yaml
  - IpProtocol: tcp
    FromPort: 22
    ToPort: 22
    CidrIp: 0.0.0.0/0
  ```

  Contenido completo de `lab-application2.yaml`:

```yaml
AWSTemplateFormatVersion: 2010-09-09
Description: >-
  Application Template: Demonstrates how to reference resources from a different stack.
  This template provisions an EC2 instance in a VPC Subnet provisioned in a different stack.

# This template creates:
#   Amazon EC2 instance
#   Security Group

######################
# Parameters section
######################

Parameters:
  NetworkStackName:
    Description: >-
      Name of an active CloudFormation stack that contains the networking
      resources, such as the VPC and subnet that will be used in this stack.
    Type: String
    MinLength: 1
    MaxLength: 255
    AllowedPattern: "^[a-zA-Z][-a-zA-Z0-9]*$"
    Default: lab-network

  AmazonLinuxAMIID:
    Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
    Default: /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64

######################
# Resources section
######################

Resources:
  WebServerInstance:
    Type: AWS::EC2::Instance
    Metadata:
      "AWS::CloudFormation::Init":
        configSets:
          All:
            - ConfigureSampleApp
        ConfigureSampleApp:
          packages:
            yum:
              httpd: []
          files:
            /var/www/html/index.html:
              content: |
                <img src="https://s3.amazonaws.com/cloudformation-examples/cloudformation_graphic.png" alt="AWS CloudFormation Logo"/>
                <h1>Congratulations, you have successfully launched the AWS CloudFormation sample.</h1>
              mode: 000644
              owner: apache
              group: apache
          services:
            systemd:
              httpd:
                enabled: true
                ensureRunning: true
    Properties:
      InstanceType: t3.micro
      ImageId: !Ref AmazonLinuxAMIID
      NetworkInterfaces:
        - GroupSet:
            - !Ref WebServerSecurityGroup
          AssociatePublicIpAddress: true
          DeviceIndex: 0
          DeleteOnTermination: true
          SubnetId:
            Fn::ImportValue: !Sub ${NetworkStackName}-SubnetID
      Tags:
        - Key: Name
          Value: Web Server
      UserData:
        Fn::Base64: !Sub |
          #!/bin/bash -xe
          dnf update -y aws-cfn-bootstrap
          # Install the files and packages from the metadata
          /opt/aws/bin/cfn-init -v --stack ${AWS::StackName} --resource WebServerInstance --configsets All --region ${AWS::Region}
          # Signal the status from cfn-init
          /opt/aws/bin/cfn-signal -e $? --stack ${AWS::StackName} --resource WebServerInstance --region ${AWS::Region}
    CreationPolicy:
      ResourceSignal:
        Timeout: PT5M

  DiskVolume:
    Type: AWS::EC2::Volume
    Properties:
      Size: 100
      AvailabilityZone: !GetAtt WebServerInstance.AvailabilityZone
      Tags:
        - Key: Name
          Value: Web Data
    DeletionPolicy: Snapshot

  DiskMountPoint:
    Type: AWS::EC2::VolumeAttachment
    Properties:
      InstanceId: !Ref WebServerInstance
      VolumeId: !Ref DiskVolume
      Device: /dev/sdh

  WebServerSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Enable HTTP ingress
      VpcId:
        Fn::ImportValue: !Sub ${NetworkStackName}-VPCID
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: 0.0.0.0/0
      Tags:
        - Key: Name
          Value: Web Server Security Group

######################
# Outputs section
######################

Outputs:
  URL:
    Description: URL of the sample website
    Value: !Sub "http://${WebServerInstance.PublicDnsName}"
```

- En la consola de CloudFormation, selecciona la pila `lab-application`, después selecciona **Actualizar** > **Realizar una actualización directa** y establece los ajustes de configuración que se muestran en la figura.

![Pantalla Actualizar pila: "Sustituir plantilla existente", "Cargar un archivo de plantilla" con lab-application2.yaml](assets/boletin11/3-actualizar-pila.png)

- Selecciona **Siguiente** en cada una de las pantallas siguientes para avanzar a la página **Revisar lab-application** (_Review lab-application_). En la sección **Vista previa del conjunto de cambios**, en la parte inferior de la página, AWS CloudFormation muestra los recursos que se actualizarán.

Esta vista previa del conjunto de cambios indica que AWS CloudFormation modificará `WebServerSecurityGroup` sin necesidad de reemplazarlo (_Sustitución = False_). Esto significa que al grupo de seguridad se le aplicará un cambio menor, y no será necesario cambiar ninguna referencia al grupo de seguridad.

- Elige **Enviar** y, en la pestaña **Información de la pila**, espera a que el estado cambie a `UPDATE_COMPLETE`.
- Ahora puedes verificar el cambio en la consola de EC2.

Esta actividad demuestra cómo pueden implementarse los cambios en un proceso repetible y documentado. Las plantillas de AWS CloudFormation se pueden almacenar en un repositorio, donde mantener versiones y un historial de las plantillas y la infraestructura implementada.

#### Actividad 4. Exploración de plantillas con template studio

Template studio es el editor de plantillas de la consola de AWS CloudFormation. Muestra la plantilla como texto junto a un diagrama de los recursos que declara, y el diagrama se redibuja a medida que editas la plantilla. Desde template studio también puedes validar la plantilla, convertirla entre YAML y JSON, y guardarla en Amazon S3 sin salir de la consola.

En template studio, el texto de la plantilla es la fuente de verdad. El diagrama es una representación visual de ese texto, no una superficie editable: no puedes añadir ni configurar recursos desde el diagrama, sino que todos los cambios se hacen en la plantilla.

En esta tarea, adquirirás experiencia práctica con template studio.

- En la consola de CloudFormation, selecciona la pila `lab-application`, elige la pestaña **Plantilla** y selecciona **Open in template studio**. Como actualizaste la pila en la actividad anterior, se abrirá la plantilla de `lab-application2.yaml`.

  También puedes seleccionar **Template studio** en el panel de navegación izquierdo y pegar en el editor el contenido de `lab-application2.yaml`.

- Usa el control de vista para elegir qué se muestra en pantalla: solo la **Plantilla**, solo el diagrama (**Canvas**) o **Ambos**.

El diagrama agrupa los recursos relacionados y dibuja una conexión cada vez que un recurso hace referencia a otro mediante `Ref`, `Fn::GetAtt`, `Fn::Sub` o `DependsOn`. Los recursos a los que nada hace referencia aparecen aislados.

Experimenta con las funciones de template studio. Algunas cosas que se pueden probar son:

- Localiza en el diagrama la instancia EC2, el grupo de seguridad, el volumen EBS y su punto de montaje, y relaciona cada conexión con la referencia correspondiente en la plantilla. Observa que la VPC y la subred no aparecen: no están declaradas en esta plantilla, sino importadas de la pila `lab-network`.
- Añade un recurso nuevo al final de la sección `Resources`, por ejemplo un bucket de S3, y observa cómo aparece en el diagrama sin conexiones, porque ningún otro recurso lo referencia:

  ```yaml
  LogsBucket:
    Type: AWS::S3::Bucket
  ```

- Introduce un error de sintaxis (por ejemplo, una sangría incorrecta) y observa cómo el editor lo subraya. Pasa el ratón por encima del subrayado para ver el problema. Corrígelo y selecciona **Validate** para que CloudFormation compruebe la plantilla.
- Con el diagrama visible (vista **Canvas** o **Ambos**), selecciona **Acciones** > **Descargar diagrama de recursos** para descargar el diagrama como imagen PNG.

Los cambios que hagas en template studio no se guardan automáticamente. Para esta actividad no es necesario guardarlos: sal de template studio sin guardar para no modificar la plantilla de la pila.

#### Actividad 5. Eliminación de la pila

Cuando los recursos ya no sean necesarios, AWS CloudFormation puede eliminar los recursos creados para la pila.

También se puede especificar una política de eliminación de recursos. Puedes preservar o (en algunos casos) hacer una copia de seguridad de un recurso cuando se elimina su pila. Esta función es útil para retener bases de datos, volúmenes de disco o cualquier recurso que pueda ser necesario después de eliminar la pila.

La pila `lab-application` se configuró para tomar una instantánea de un volumen de disco de Amazon Elastic Block Store (Amazon EBS) antes de eliminarlo. El código en la plantilla que logra esa configuración es:

```yaml
DiskVolume:
  Type: AWS::EC2::Volume
  Properties:
    Size: 100
    AvailabilityZone: !GetAtt WebServerInstance.AvailabilityZone
    Tags:
      - Key: Name
        Value: Web Data
  DeletionPolicy: Snapshot
```

La propiedad `DeletionPolicy` de la última línea indica a AWS CloudFormation que cree una instantánea del volumen de disco antes de eliminarlo.

Ahora eliminarás la pila `lab-application` y verás los resultados de esta política de eliminación.

- Vuelve a la consola de CloudFormation, elige la pila `lab-application` y selecciona **Eliminar**.
- Puedes supervisar el proceso de eliminación en la pestaña **Eventos**. Verás una entrada en el registro de eventos que indica que se está creando la instantánea de EBS.
- Espera a que se elimine la pila. Desaparecerá de la lista de pilas.

La pila de aplicaciones se eliminó, pero la pila de red permaneció intacta. Este escenario refuerza la idea de que distintos equipos (por ejemplo, el de redes o el de aplicaciones) podrían gestionar sus propias pilas.

Puedes comprobar en la consola de EC2, seleccionando **Instantáneas**, que se creó una instantánea del volumen EBS antes de eliminarlo.

### Grupo de actividades 2. Uso de Terraform

En este grupo de actividades desplegarás una instancia EC2 usando Terraform.

#### Actividad 1. Instalación de Terraform y AWS CLI

En esta primera actividad, instalarás Terraform y AWS CLI en tu máquina y verificarás que se han instalado correctamente.

Terraform puede instalarse en diversos sistemas operativos (Mac, Windows y Linux). Para instalar Terraform en tu equipo, sigue los pasos indicados en la siguiente web:

<https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli>

Verifica la instalación con el siguiente comando:

```bash
terraform -help
```

AWS CLI también puede instalarse en diversos sistemas operativos (Mac, Windows y Linux). Sigue los pasos indicados en la siguiente web:

<https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html>

Verifica la instalación con el siguiente comando:

```bash
aws --version
```

#### Actividad 2. Uso de las credenciales de AWS Academy

En esta actividad configurarás AWS CLI con las credenciales que tienes asignadas en AWS Academy. Así, podrás acceder desde Terraform a los recursos de AWS.

- Inicia el laboratorio (**Start Lab**) y selecciona **AWS Details** para ver las credenciales de la sesión.
- Selecciona el botón **Show** junto al texto **AWS CLI**. Ahora podrás ver las credenciales de la sesión (`aws_access_key_id`, `aws_secret_access_key` y `aws_session_token`).
- Copia y pega las credenciales en tu fichero `~/.aws/credentials` (en la máquina donde instalaste AWS CLI).
- Verifica que las credenciales son correctas con el siguiente comando:

```bash
aws sts get-caller-identity
```

#### Actividad 3. Configuración de Terraform para desplegar una instancia EC2

En esta actividad aplicarás una configuración de Terraform para desplegar una instancia EC2.

Antes de escribir la configuración, obtén el ID de la AMI más reciente de Amazon Linux 2023 en la región `us-east-1`. AWS publica ese ID en un parámetro público de AWS Systems Manager Parameter Store, que puedes consultar con AWS CLI (p.ej. en CloudShell):

```bash
aws ssm get-parameter \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query Parameter.Value \
  --output text \
  --region us-east-1
```

El comando devuelve un ID con el formato `ami-00be561c77abfcb70`. Lo usarás en la configuración de Terraform, que será la siguiente:

```hcl
terraform {
  required_version = ">= 1.0.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "example" {
  ami           = "ami-0123456789abcdef0" # Sustituye por el ID que has obtenido
  instance_type = "t3.micro"
}
```

Crea un fichero llamado `main.tf`, copia esta configuración y sustituye el valor de `ami` por el ID que has obtenido.

Cuando creas una nueva configuración o revisas una configuración existente, debes inicializar el directorio con `terraform init`. Al inicializar un directorio de configuración se descargan e instalan los proveedores definidos en la configuración, que en este caso es AWS.

```bash
terraform init
```

Terraform descarga el proveedor de AWS y lo instala en un subdirectorio oculto del directorio de trabajo actual, llamado `.terraform`. El comando `terraform init` imprime qué versión del proveedor se instaló. Terraform también crea un archivo de bloqueo llamado `.terraform.lock.hcl` que especifica las versiones utilizadas del proveedor.

También puedes asegurarte de que tu configuración sea sintácticamente válida e internamente consistente usando el comando `terraform validate`.

```bash
terraform validate
```

Aplica la configuración con el comando `terraform apply`.

```bash
terraform apply
```

Antes de aplicar cualquier cambio, Terraform imprime el plan de ejecución, que describe las acciones que Terraform tomará para cambiar tu infraestructura de modo que coincida con la configuración. El formato de salida es similar al formato diff generado por herramientas como Git. Terraform hará una pausa y esperará tu aprobación antes de continuar. Si algo en el plan parece incorrecto o peligroso, es aconsejable abortar.

Inspecciona el estado actual usando `terraform show`.

```bash
terraform show
```

Cuando Terraform creó esta instancia EC2, también recopiló los metadatos del recurso a través del proveedor de AWS.

Puedes usar tu consola de EC2 para verificar que la instancia se ha creado correctamente.

### Grupo de actividades 3. GitHub Actions actuando sobre AWS

En este grupo de actividades aprenderás a configurar correctamente las credenciales de AWS en GitHub Actions y así permitir la interacción con los recursos de AWS.

#### Actividad 1. Credenciales de AWS en GitHub Actions

En esta actividad configurarás en un workflow de GitHub Actions las credenciales que tienes asignadas en AWS Academy. Así, podrás acceder desde GitHub Actions a CloudFormation.

- Inicia el laboratorio (**Start Lab**) y selecciona **AWS Details** para ver las credenciales de la sesión.
- Selecciona el botón **Show** junto al texto **AWS CLI**. Ahora podrás ver las credenciales de la sesión (`aws_access_key_id`, `aws_secret_access_key` y `aws_session_token`).
- En tu repositorio de GitHub, ve a **Settings** > **Environments** y crea un entorno llamado `aws-academy`.
- En ese entorno, añade tres secretos de entorno con los valores de la sesión: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` y `AWS_SESSION_TOKEN`.

Nunca escribas las credenciales directamente en el workflow: quedarían a la vista de cualquiera con acceso al repositorio. Ten en cuenta además que las credenciales de AWS Academy son temporales: cada vez que inicies una nueva sesión del laboratorio tendrás que actualizar los tres secretos.

> **OJO**
>
> En un entorno real, lo recomendable es usar OpenID Connect (OIDC) para que GitHub Actions obtenga credenciales temporales de AWS sin almacenar claves. AWS Academy restringe la creación de recursos de IAM, por lo que en este laboratorio usarás las credenciales de la sesión.

- Crea el fichero `.github/workflows/deploy.yml` en el repositorio con el siguiente contenido:

```yaml
name: Deploy CloudFormation

on:
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: aws-academy
    steps:
      - name: Checkout
        uses: actions/checkout@v6

      - name: Configure AWS credentials
        id: creds
        uses: aws-actions/configure-aws-credentials@v6
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-session-token: ${{ secrets.AWS_SESSION_TOKEN }}
          aws-region: us-east-1

      - name: Check AWS identity
        run: aws sts get-caller-identity
```

El workflow descarga el contenido del repositorio (`actions/checkout`), configura las credenciales de AWS a partir de los secretos del entorno `aws-academy` y comprueba la identidad con `aws sts get-caller-identity`.

- Sube el fichero al repositorio y, en la pestaña **Actions**, selecciona el workflow y ejecútalo con **Run workflow**. Verifica en el log del último step que se muestra la identidad de tu cuenta de AWS Academy.

#### Actividad 2. Añadir un step para CloudFormation

En esta actividad verás un ejemplo de llamada a una pila de CloudFormation desde GitHub Actions.

- Añade el siguiente step al final del workflow:

```yaml
- name: Deploy to AWS CloudFormation
  uses: aws-actions/aws-cloudformation-github-deploy@v2
  with:
    name: MyStack
    template: lab-network.yaml
```

- Copia el fichero `lab-network.yaml` en la raíz del repositorio para que sea accesible para el workflow.
- Sube los cambios y vuelve a ejecutar el workflow.
- Verifica en la consola de CloudFormation que la pila `MyStack` se ha creado correctamente.

#### Actividad 3. Limpieza

Elimina todos los recursos de AWS creados y recuerda que, para hacer un uso responsable de los recursos en la nube, el laboratorio de AWS Academy debe cerrarse pulsando el botón **End Lab** desde la plataforma.

## Entregable

El informe escrito de cada equipo debe presentarse en formato PDF e incluir los elementos listados a continuación:

- Título y autores.
- Realización y explicación de las actividades anteriores.
- Capturas de pantalla y salida de los comandos más significativos que muestren la realización de las actividades anteriores. Cuando haya una salida muy extensa, copia sólo aquello que consideres significativo.
- En relación con CloudFormation:
  - Preguntas cortas:
    - En la Actividad 1, abre la plantilla de la pila `lab-network` en template studio y descarga su diagrama de recursos. ¿Qué recursos incluye la plantilla y para qué sirven?
    - En la Actividad 2, en el fichero `lab-application.yaml` se indica una entrada para `AWS::CloudFormation::Init`. ¿Para qué se utiliza?
  - Preguntas que requieren razonamiento:
    - En el fichero `lab-application.yaml`, ¿es posible prescindir de `AWS::CloudFormation::Init` y usar sólo `UserData`?
- En relación con Terraform:
  - Actividades adicionales:
    - Cambia la AMI de la configuración por otra válida y aplica la nueva configuración. ¿Qué ocurre?
    - Utiliza el comando `terraform destroy` para eliminar la infraestructura y verifica en la consola de EC2 que así ocurre.
- En relación con GitHub Actions:
  - Actividades adicionales:
    - Incluye un step para la plantilla `lab-application.yaml`.
- Declaración del uso de IA (cuáles y para qué).
- Bibliografía (si se utilizaron recursos externos).
