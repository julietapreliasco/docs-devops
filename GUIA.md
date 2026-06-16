# Guía del Repositorio de Infraestructura

## Visión general

Este repositorio define **toda la infraestructura en AWS** necesaria para ejecutar una aplicación de retail compuesta por microservicios, usando **Terraform** como herramienta de Infrastructure as Code (IaC).

La infraestructura se despliega en **tres ambientes independientes** (dev, test, prod), cada uno con su propia red y sus propios recursos, de modo que lo que ocurre en un ambiente no afecta a los demás.

### Los microservicios del proyecto

El sistema está pensado para alojar 6 microservicios, definidos en `environments/dev/variables.tf`:

```hcl
variable "service_names" {
  type    = list(string)
  default = [
    "retail-ui",        # Frontend de la tienda para clientes
    "retail-admin",     # Panel de administración
    "retail-catalog",   # Gestión del catálogo de productos
    "retail-cart",      # Carrito de compras
    "retail-checkout",  # Proceso de pago
    "retail-orders"     # Gestión de pedidos
  ]
}
```

---

## Estructura del repositorio

```
devops-infrastructure/
├── modules/                  # Piezas reutilizables de infraestructura
│   ├── networking/           # Red: VPC, subnets, gateways, rutas
│   ├── ecr/                  # Registro de imágenes Docker
│   ├── ecs/                  # Cluster donde corren los contenedores
│   └── ecs_service/          # Un servicio desplegado (ALB + tareas + logs)
├── environments/             # Configuración concreta por ambiente
│   ├── dev/                  # Ambiente de desarrollo
│   ├── test/                 # Ambiente de pruebas
│   └── prod/                 # Ambiente de producción
└── .github/workflows/        # CI/CD con GitHub Actions
```

### ¿Qué son los "módulos"?

Un módulo de Terraform es como una **función reutilizable**: definís los recursos una vez y después los llamás varias veces con distintos parámetros. Cada módulo tiene 3 archivos:

- **`main.tf`** — Los recursos que se crean (el "cuerpo de la función").
- **`variables.tf`** — Los parámetros de entrada (los "argumentos de la función").
- **`outputs.tf`** — Los valores que devuelve (el "return" de la función").

Por ejemplo, así se "llama" al módulo de networking desde `environments/dev/main.tf`:

```hcl
module "networking" {
  source             = "../../modules/networking"   # dónde está el módulo
  vpc_name           = var.vpc_name                 # parámetros que le paso
  vpc_cidr_block     = var.vpc_cidr_block
  public_subnets     = var.public_subnets
  private_subnets    = var.private_subnets
  availability_zones = var.availability_zones
  environment        = var.environment
}
```

Y después se pueden usar sus valores de retorno en otro módulo, por ejemplo: `module.networking.vpc_id`.

---

## Módulo `networking` — La red

> Archivo: `modules/networking/main.tf`

> **Analogía**: Pensá en la VPC como un **edificio de oficinas privado**. Dentro tiene pisos públicos (donde pueden entrar visitantes) y pisos privados (solo empleados). El Internet Gateway es la puerta principal del edificio, y el NAT Gateway es un servicio de mensajería que permite a los pisos privados enviar paquetes al exterior sin que nadie pueda entrar directamente.

### Recursos creados

#### 1. VPC (Virtual Private Cloud)
- **Qué es**: Una red virtual privada dentro de AWS. Es el contenedor principal donde viven todos los demás recursos de red.
- **Para qué sirve**: Aisla tus recursos del resto de internet y de otras cuentas de AWS. Todo lo que se crea (servidores, bases de datos, load balancers) vive dentro de esta VPC.
- **Dato clave**: Se le asigna un bloque CIDR (ej: `10.0.0.0/16`) que define el rango de direcciones IP disponibles. El `/16` significa que tenés ~65.000 direcciones IP para usar.

**En el código** (`modules/networking/main.tf`):

```hcl
resource "aws_vpc" "this" {
  cidr_block           = var.vpc_cidr_block    # ej: "10.0.0.0/16"
  enable_dns_support   = true                  # permite resolver nombres DNS dentro de la VPC
  enable_dns_hostnames = true                  # asigna nombres DNS a las instancias
}
```

El valor concreto de `vpc_cidr_block` viene del archivo de cada ambiente. En dev (`environments/dev/terraform.tfvars`):

```hcl
vpc_cidr_block = "10.0.0.0/16"
```

---

#### 2. Subnets (sub-redes)
La VPC se divide en **subnets**, que son particiones más pequeñas de la red:

- **Subnets públicas** (2): Tienen acceso directo a internet. Acá vive el Load Balancer que recibe el tráfico de los usuarios.
- **Subnets privadas** (2): NO tienen acceso directo desde internet. Acá corren los contenedores con tu aplicación, protegidos del mundo exterior.

**¿Por qué hay 2 de cada una?** Cada subnet vive en una **Availability Zone** distinta (ej: `us-east-1a` y `us-east-1b`). Estas son datacenters físicamente separados de AWS. Si uno falla, el otro sigue funcionando. Esto da **alta disponibilidad**.

**En el código** (`modules/networking/main.tf`):

```hcl
# Se crean tantas subnets públicas como CIDRs haya en la lista var.public_subnets
resource "aws_subnet" "public_subnet" {
  count = length(var.public_subnets)           # count=2 → crea 2 subnets

  vpc_id            = aws_vpc.this.id          # "pertenecen a esta VPC"
  cidr_block        = var.public_subnets[count.index]       # ej: "10.0.1.0/24"
  availability_zone = var.availability_zones[count.index]   # ej: "us-east-1a"
}

# Lo mismo para las privadas, pero con map_public_ip_on_launch = false
resource "aws_subnet" "private_subnet" {
  count = length(var.private_subnets)

  vpc_id                  = aws_vpc.this.id
  cidr_block              = var.private_subnets[count.index]  # ej: "10.0.3.0/24"
  availability_zone       = var.availability_zones[count.index]
  map_public_ip_on_launch = false    # NO asignar IP pública a lo que se cree acá
}
```

Los valores concretos en dev (`environments/dev/terraform.tfvars`):

```hcl
public_subnets     = ["10.0.1.0/24", "10.0.2.0/24"]    # 256 IPs cada una
private_subnets    = ["10.0.3.0/24", "10.0.4.0/24"]    # 256 IPs cada una
availability_zones = ["us-east-1a", "us-east-1b"]       # 2 datacenters distintos
```

---

#### 3. Internet Gateway (IGW)
- **Qué es**: La puerta de entrada y salida a internet para la VPC.
- **Para qué sirve**: Permite que los recursos en subnets **públicas** se comuniquen con internet (tanto enviar como recibir tráfico).

**En el código** (`modules/networking/main.tf`):

```hcl
resource "aws_internet_gateway" "this" {
  vpc_id = aws_vpc.this.id    # "se adjunta a esta VPC"
}
```

Es un recurso muy simple: solo necesita saber a qué VPC pertenece. Sin él, nada dentro de la VPC tendría acceso a internet.

---

#### 4. NAT Gateway + Elastic IP
- **Qué es**: Un servicio que permite a los recursos en subnets **privadas** hacer peticiones hacia internet (ej: descargar actualizaciones, llamar APIs externas), **pero sin que nadie desde internet pueda iniciar una conexión hacia ellos**.
- **Elastic IP**: Es una dirección IP fija que se le asigna al NAT Gateway. Es necesaria porque el NAT Gateway necesita una IP pública conocida para funcionar.
- **Analogía**: Es como un buzón de correo: vos podés enviar cartas, pero nadie puede entrar a tu casa a través del buzón.

**En el código** (`modules/networking/main.tf`):

```hcl
# Primero se crea la IP fija
resource "aws_eip" "nat" {
  domain = "vpc"    # "es una IP para usar dentro de una VPC"
}

# Después se crea el NAT Gateway usando esa IP
resource "aws_nat_gateway" "this" {
  allocation_id = aws_eip.nat.id           # "usá esta IP fija"
  subnet_id     = aws_subnet.public[0].id  # "viví en la primer subnet pública"
}
```

> El NAT Gateway vive en una subnet **pública** (porque necesita acceso a internet), pero son las subnets **privadas** las que lo usan como salida. Eso se configura en las Route Tables (siguiente sección).

---

#### 5. Route Tables (tablas de rutas) y Route Table Associations
- **Qué son**: Reglas que le dicen a la red "cuando alguien quiere ir a tal destino, envialo por tal camino".
- Se crean **dos tablas de rutas**, una para las subnets públicas y otra para las privadas.

**En el código** (`modules/networking/main.tf`):

```hcl
# --- RUTA PÚBLICA ---
# Tabla de rutas para las subnets públicas
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.this.id
}

# La regla: "para ir a cualquier lugar de internet, usá el Internet Gateway"
resource "aws_route" "public_internet" {
  route_table_id         = aws_route_table.public.id
  destination_cidr_block = "0.0.0.0/0"                  # "cualquier destino"
  gateway_id             = aws_internet_gateway.this.id  # "salí por el Internet Gateway"
}

# Se asocia esta tabla a cada subnet pública
resource "aws_route_table_association" "public" {
  count          = length(aws_subnet.public)
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

# --- RUTA PRIVADA ---
# Tabla de rutas para las subnets privadas
resource "aws_route_table" "private" {
  vpc_id = aws_vpc.this.id
}

# La regla: "para ir a cualquier lugar de internet, usá el NAT Gateway"
resource "aws_route" "private_nat" {
  route_table_id         = aws_route_table.private.id
  destination_cidr_block = "0.0.0.0/0"               # "cualquier destino"
  nat_gateway_id         = aws_nat_gateway.this.id    # "salí por el NAT Gateway"
}

# Se asocia esta tabla a cada subnet privada
resource "aws_route_table_association" "private" {
  count          = length(aws_subnet.private)
  subnet_id      = aws_subnet.private[count.index].id
  route_table_id = aws_route_table.private.id
}
```

> **La diferencia clave**: la ruta pública usa `gateway_id` (Internet Gateway, bidireccional) mientras que la ruta privada usa `nat_gateway_id` (NAT Gateway, solo salida).

---

#### Outputs del módulo networking

Estos son los valores que el módulo "devuelve" para que otros módulos los usen (`modules/networking/outputs.tf`):

```hcl
output "vpc_id" {
  value = aws_vpc.this.id               # Lo usa ecs_service para crear Security Groups
}

output "public_subnet_ids" {
  value = aws_subnet.public[*].id       # Lo usa ecs_service para el ALB
}

output "private_subnet_ids" {
  value = aws_subnet.private[*].id      # Lo usa ecs_service para las tareas ECS
}
```

### Diagrama de la red

```
                         INTERNET
                            │
                ┌───────────┴───────────┐
                ▼                       ▼
     ┌─────────────────┐    ┌─────────────────┐
     │ Internet Gateway │    │   Elastic IP     │
     │ (entrada/salida) │    │  (IP pública)    │
     └────────┬─────────┘    └────────┬─────────┘
              │                       │
              │              ┌────────┴─────────┐
              │              │   NAT Gateway     │
              │              │ (vive en subnet   │
              │              │  pública 1a)      │
              │              └────────▲─────────┘
              │                       │
   ┌──────────┴──────────┐            │
   ▼                     ▼            │ tráfico saliente
┌──────────┐      ┌──────────┐        │ de los containers
│ Subnet   │      │ Subnet   │        │
│ Pública  │      │ Pública  │        │
│ 1a       │      │ 1b       │        │
│          │      │          │        │
│ ┌──────┐ │      │ ┌──────┐ │        │
│ │ ALB  │ │      │ │ ALB  │ │        │
│ └──┬───┘ │      │ └──┬───┘ │        │
└────┼─────┘      └────┼─────┘        │
     │                 │              │
     ▼                 ▼              │
┌──────────┐      ┌──────────┐        │
│ Subnet   │      │ Subnet   │        │
│ Privada  │      │ Privada  │        │
│ 1a       │      │ 1b       │        │
│          │      │          │        │
│ ┌──────┐ │      │ ┌──────┐ │        │
│ │ Task │─┼──────┼─┼──────┼─────────┘
│ └──────┘ │      │ │ Task │ │
└──────────┘      │ └──────┘ │
                  └──────────┘

─────────────────────────────────────────
FLUJO DE ENTRADA (petición de un usuario):
  Internet → Internet GW → ALB (subnet pública) → Task (subnet privada)

FLUJO DE SALIDA (container llama a una API externa):
  Task (subnet privada) → NAT Gateway (subnet pública) → Elastic IP → Internet
```

---

## Módulo `ecr` — Registro de imágenes Docker

> Archivo: `modules/ecr/main.tf`

- **Qué es**: **ECR (Elastic Container Registry)** es el servicio de AWS para guardar imágenes Docker. Es el equivalente de Docker Hub pero privado y dentro de tu cuenta de AWS.
- **Para qué sirve**: Cada microservicio necesita una imagen Docker para ejecutarse. El pipeline de CI/CD compila la imagen y la sube a ECR. Luego, ECS descarga esa imagen desde ECR para levantar los contenedores.

**El módulo completo** (`modules/ecr/main.tf`):

```hcl
resource "aws_ecr_repository" "this" {
  name                 = var.name          # ej: "retail-ui-dev"
  image_tag_mutability = "MUTABLE"         # permite sobreescribir tags como "latest"
  force_delete         = true              # permite borrar el repo aunque tenga imágenes

  image_scanning_configuration {
    scan_on_push = true    # escanea vulnerabilidades cada vez que se sube una imagen
  }
}
```

**Cómo se invoca** — se crea uno por microservicio usando `for_each` en `environments/dev/main.tf`:

```hcl
module "ecr" {
  for_each = toset(var.service_names)   # itera sobre los 6 microservicios

  source      = "../../modules/ecr"
  name        = "${each.key}-${var.environment}"   # ej: "retail-ui" + "-dev" = "retail-ui-dev"
  environment = var.environment
}
```

Esto crea 6 repositorios: `retail-ui-dev`, `retail-admin-dev`, `retail-catalog-dev`, `retail-cart-dev`, `retail-checkout-dev` y `retail-orders-dev`.

**Lo que devuelve** (`modules/ecr/outputs.tf`):

```hcl
output "repository_url" {
  value = aws_ecr_repository.this.repository_url   # ej: "123456789.dkr.ecr.us-east-1.amazonaws.com/retail-ui-dev"
}
```

Esta URL es lo que luego se usa como `image_url` en el módulo `ecs_service` para decirle a ECS de dónde descargar la imagen Docker.

---

## Módulo `ecs` — Cluster de contenedores

> Archivo: `modules/ecs/main.tf`

- **Qué es**: **ECS (Elastic Container Service)** es el servicio de AWS para ejecutar contenedores Docker. Un **cluster** es el grupo lógico que agrupa varios servicios.
- **Para qué sirve**: Es "el lugar" donde viven y corren tus microservicios. Pensalo como un servidor (virtual) donde tus aplicaciones se ejecutan.

**El módulo completo** (`modules/ecs/main.tf`):

```hcl
# El cluster en sí — solo necesita un nombre
resource "aws_ecs_cluster" "ecs-cluster" {
  name = var.cluster_name    # ej: "retail-cluster-dev"
}

# Configuración de cómo se ejecutan las tareas
resource "aws_ecs_cluster_capacity_providers" "this" {
  cluster_name       = aws_ecs_cluster.ecs-cluster.name
  capacity_providers = ["FARGATE", "FARGATE_SPOT"]   # dos opciones de ejecución

  default_capacity_provider_strategy {
    base              = 1          # siempre al menos 1 tarea en FARGATE estándar
    weight            = 100        # todo el peso en FARGATE (prioridad total)
    capacity_provider = "FARGATE"
  }
}
```

- **FARGATE**: AWS se encarga de todo el servidor subyacente. Vos solo definís cuánta CPU y memoria necesitás. No tenés que administrar ningún servidor.
- **FARGATE_SPOT**: Lo mismo pero usa capacidad "sobrante" de AWS a menor costo (con el riesgo de que AWS pueda interrumpir la tarea si necesita esa capacidad).

**Cómo se invoca** desde `environments/dev/main.tf`:

```hcl
module "cluster" {
  source       = "../../modules/ecs"
  cluster_name = var.cluster_name    # valor: "retail-cluster-dev" (viene de terraform.tfvars)
  environment  = var.environment     # valor: "dev"
}
```

**Lo que devuelve** (`modules/ecs/outputs.tf`):

```hcl
output "cluster_id" {
  value = aws_ecs_cluster.ecs-cluster.id    # Lo usa ecs_service para saber en qué cluster correr
}
```

---

## Módulo `ecs_service` — Despliegue de un microservicio

> Archivo: `modules/ecs_service/main.tf`

Este es el módulo más complejo. Define todo lo necesario para que un microservicio esté corriendo y sea accesible. Aunque actualmente los ambientes no lo invocan directamente en sus `main.tf`, está preparado para ser usado.

### Recursos creados

#### 1. Security Groups (grupos de seguridad)

Son como **firewalls** que controlan qué tráfico puede entrar y salir. Se crean dos:

**SG del ALB** — permite que cualquiera en internet le hable por HTTP (`modules/ecs_service/main.tf`):

```hcl
resource "aws_security_group" "alb" {
  name   = "${var.app_name}-alb-sg"
  vpc_id = var.vpc_id                  # pertenece a la VPC del módulo networking

  ingress {                            # REGLA DE ENTRADA
    from_port   = 80                   # permite puerto 80 (HTTP)
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]        # desde cualquier IP del mundo
  }

  egress {                             # REGLA DE SALIDA
    from_port   = 0
    to_port     = 0
    protocol    = "-1"                 # cualquier protocolo
    cidr_blocks = ["0.0.0.0/0"]        # hacia cualquier destino
  }
}
```

**SG de las tareas ECS** — solo permite tráfico **que venga del ALB** (`modules/ecs_service/main.tf`):

```hcl
resource "aws_security_group" "ecs_tasks" {
  name   = "${var.app_name}-tasks-sg"
  vpc_id = var.vpc_id

  ingress {
    from_port       = var.container_port          # ej: 8080
    to_port         = var.container_port
    protocol        = "tcp"
    security_groups = [aws_security_group.alb.id] # SOLO desde el ALB, no de internet
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]    # la tarea puede conectarse a donde necesite
  }
}
```

> **Punto clave de seguridad**: Los contenedores nunca son accesibles directamente desde internet. El único camino es: Internet -> ALB -> Contenedor. Esto se logra porque el SG de las tareas dice `security_groups = [aws_security_group.alb.id]` en vez de `cidr_blocks = ["0.0.0.0/0"]`.

---

#### 2. Application Load Balancer (ALB)
- **Qué es**: Un balanceador de carga que recibe el tráfico HTTP de internet y lo distribuye entre las tareas (contenedores) disponibles.
- **Para qué sirve**: Si tenés 3 copias de tu microservicio corriendo, el ALB reparte las peticiones de forma equitativa entre las 3. Si una falla, deja de enviarle tráfico.

**En el código** (`modules/ecs_service/main.tf`):

```hcl
resource "aws_lb" "alb" {
  name               = "${var.app_name}-alb"
  internal           = false                         # false = accesible desde internet
  load_balancer_type = "application"                 # tipo "application" (capa 7, HTTP)
  security_groups    = [aws_security_group.alb.id]   # usa el SG que definimos arriba
  subnets            = var.public_subnet_ids          # vive en las subnets PÚBLICAS
}
```

> Fijate que `subnets = var.public_subnet_ids`: el ALB vive en las subnets públicas que creó el módulo networking.

---

#### 3. Target Group + Listener
- **Target Group**: El grupo de "destinos" a los que el ALB envía el tráfico (las tareas ECS).
- **Listener**: La regla que conecta al ALB con el Target Group.

**En el código** (`modules/ecs_service/main.tf`):

```hcl
resource "aws_lb_target_group" "target_group" {
  name        = "${var.app_name}-tg"
  port        = var.container_port    # ej: 8080
  protocol    = "HTTP"
  vpc_id      = var.vpc_id
  target_type = "ip"                  # las tareas Fargate se registran por IP

  health_check {
    path                = "/health"   # el ALB llama a esta URL para verificar salud
    healthy_threshold   = 2           # 2 respuestas OK → lo marca como saludable
    unhealthy_threshold = 3           # 3 fallos seguidos → lo marca como no saludable
    interval            = 30          # chequea cada 30 segundos
  }
}

resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.alb.arn
  port              = 80              # el ALB escucha en puerto 80
  protocol          = "HTTP"

  default_action {
    type             = "forward"                              # reenviá el tráfico...
    target_group_arn = aws_lb_target_group.target_group.arn   # ...a este target group
  }
}
```

---

#### 4. Task Definition
- **Qué es**: La "receta" que le dice a ECS cómo ejecutar el contenedor.

**En el código** (`modules/ecs_service/main.tf`):

```hcl
resource "aws_ecs_task_definition" "task" {
  family                   = var.app_name
  network_mode             = "awsvpc"          # cada tarea tiene su propia IP dentro de la VPC
  requires_compatibilities = ["FARGATE"]       # se ejecuta en Fargate (serverless)
  cpu                      = var.cpu           # default: 256 (0.25 vCPU)
  memory                   = var.memory        # default: 512 MB
  execution_role_arn       = var.execution_role_arn   # permisos para que ECS descargue la imagen

  container_definitions = jsonencode([
    {
      name        = var.app_name
      image       = var.image_url          # ej: la URL del ECR "123456.dkr.ecr...amazonaws.com/retail-ui-dev"
      essential   = true                   # si este container muere, la tarea entera muere
      environment = var.environment_variables   # variables de entorno no sensibles
      secrets     = var.secrets                 # secretos de AWS Secrets Manager / SSM

      portMappings = [{
        containerPort = var.container_port   # ej: 8080
        protocol      = "tcp"
      }]

      logConfiguration = {
        logDriver = "awslogs"              # envía los logs a CloudWatch
        options = {
          "awslogs-group"         = aws_cloudwatch_log_group.app.name
          "awslogs-region"        = var.aws_region
          "awslogs-stream-prefix" = "ecs"
        }
      }
    }
  ])
}
```

> Acá se ve la conexión con ECR: el campo `image` recibe la URL del repositorio ECR (el output `repository_url` del módulo `ecr`).

---

#### 5. ECS Service
- **Qué es**: El recurso que mantiene corriendo la cantidad deseada de tareas. Si una tarea muere, ECS automáticamente levanta otra para reemplazarla.

**En el código** (`modules/ecs_service/main.tf`):

```hcl
resource "aws_ecs_service" "service" {
  name            = var.app_name
  cluster         = var.cluster_id              # el cluster del módulo ecs
  task_definition = aws_ecs_task_definition.task.arn   # la receta de arriba
  desired_count   = var.desired_count           # default: 1 (cuántas copias del contenedor)
  launch_type     = "FARGATE"

  network_configuration {
    subnets          = var.private_subnet_ids    # corre en subnets PRIVADAS
    security_groups  = [aws_security_group.ecs_tasks.id]  # usa el SG restrictivo
    assign_public_ip = false                     # SIN IP pública (usa NAT para salir)
  }

  load_balancer {
    target_group_arn = aws_lb_target_group.target_group.arn  # se registra en el Target Group
    container_name   = var.app_name
    container_port   = var.container_port                     # ej: 8080
  }
}
```

> **Punto clave**: Mirá cómo `subnets = var.private_subnet_ids` (las tareas corren en las subnets privadas), pero el `load_balancer` las conecta con el ALB que está en las subnets públicas. Esa es la cadena: internet -> ALB (público) -> tarea ECS (privada).

---

#### 6. CloudWatch Log Group

**En el código** (`modules/ecs_service/main.tf`):

```hcl
resource "aws_cloudwatch_log_group" "app" {
  name              = "/ecs/${var.app_name}"   # ej: "/ecs/retail-ui"
  retention_in_days = 7                        # los logs se borran después de 7 días
}
```

Los logs del contenedor (todo lo que imprime a stdout/stderr) se almacenan acá. Se puede ver desde la consola de AWS CloudWatch.

---

### Flujo completo de una petición

```
Usuario en internet
       │
       ▼
┌──────────────┐     ┌──────────────┐     ┌──────────────────┐
│   Internet   │────▶│     ALB      │────▶│  ECS Task        │
│   Gateway    │     │ (subnet púb) │     │  (subnet privada)│
└──────────────┘     └──────────────┘     └──────────────────┘
                      Puerto 80            Puerto 8080
                      SG: permite          SG: solo permite
                      todo HTTP            tráfico del ALB
```

---

## Ambientes (environments)

Cada ambiente (`dev`, `test`, `prod`) es una **copia completamente independiente** de la infraestructura. Tienen su propia VPC, su propio cluster ECS y sus propios repositorios ECR.

### Qué hace cada ambiente

Los tres ambientes tienen exactamente el mismo `main.tf`. Ejemplo de `environments/dev/main.tf`:

```hcl
# 1. Crea toda la red (VPC, subnets, gateways, rutas)
module "networking" {
  source             = "../../modules/networking"
  vpc_name           = var.vpc_name
  vpc_cidr_block     = var.vpc_cidr_block
  public_subnets     = var.public_subnets
  private_subnets    = var.private_subnets
  availability_zones = var.availability_zones
  environment        = var.environment
}

# 2. Crea el cluster ECS
module "cluster" {
  source       = "../../modules/ecs"
  cluster_name = var.cluster_name
  environment  = var.environment
}

# 3. Crea un repositorio ECR por cada microservicio
module "ecr" {
  for_each = toset(var.service_names)    # itera: retail-ui, retail-admin, etc.

  source      = "../../modules/ecr"
  name        = "${each.key}-${var.environment}"
  environment = var.environment
}
```

### Diferencias entre ambientes

Lo único que cambia es el archivo `terraform.tfvars` de cada ambiente. Comparación:

**`environments/dev/terraform.tfvars`**:
```hcl
environment    = "dev"
cluster_name   = "retail-cluster-dev"
vpc_name       = "retail-vpc-dev"
vpc_cidr_block = "10.0.0.0/16"
public_subnets  = ["10.0.1.0/24", "10.0.2.0/24"]
private_subnets = ["10.0.3.0/24", "10.0.4.0/24"]
```

**`environments/test/terraform.tfvars`**:
```hcl
environment    = "test"
cluster_name   = "retail-cluster-test"
vpc_name       = "retail-vpc-test"
vpc_cidr_block = "10.1.0.0/16"
public_subnets  = ["10.1.1.0/24", "10.1.2.0/24"]
private_subnets = ["10.1.3.0/24", "10.1.4.0/24"]
```

**`environments/prod/terraform.tfvars`**:
```hcl
environment    = "prod"
cluster_name   = "retail-cluster-prod"
vpc_name       = "retail-vpc-prod"
vpc_cidr_block = "10.2.0.0/16"
public_subnets  = ["10.2.1.0/24", "10.2.2.0/24"]
private_subnets = ["10.2.3.0/24", "10.2.4.0/24"]
```

> **¿Por qué rangos de IP distintos?** Cada ambiente usa un rango diferente (`10.0.x.x`, `10.1.x.x`, `10.2.x.x`) para que no haya conflictos. Si en el futuro se quisieran conectar las redes entre sí (VPC peering), no habría solapamiento de direcciones.

### Backend remoto (state)

Cada ambiente guarda su estado de Terraform en un bucket S3. Esto está en `environments/dev/terraform.tf`:

```hcl
terraform {
  backend "s3" {
    bucket  = ""                       # <-- completar con el nombre del bucket S3
    key     = "dev/terraform.tfstate"  # cada ambiente tiene su propia key
    region  = "us-east-1"
    encrypt = true                     # el estado se guarda encriptado
  }
}

provider "aws" {
  region = var.aws_region    # default: "us-east-1"
}
```

> **Nota**: El campo `bucket` está vacío. Hay que completarlo con el nombre del bucket S3 antes de ejecutar `terraform init`.

### Sobre las direcciones CIDR (mini-explicación)

- Una dirección CIDR como `10.0.0.0/16` define un rango de IPs.
- El número después de la `/` indica cuántos bits están fijos:
  - `/16` = los primeros 16 bits fijos → ~65.536 IPs disponibles (todo `10.0.x.x`).
  - `/24` = los primeros 24 bits fijos → 256 IPs disponibles (ej: `10.0.1.0` a `10.0.1.255`).
- Cuanto más grande el número después de `/`, más chico es el rango.

---

## Cómo se relaciona todo — Flujo de dependencias

```
┌─────────────────────────────────────────────────────────────────┐
│                     AMBIENTE (dev/test/prod)                     │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    MÓDULO NETWORKING                      │   │
│  │                                                          │   │
│  │   VPC ──┬── Subnets Públicas ── Internet Gateway         │   │
│  │         │        │                                       │   │
│  │         │        └── Route Table Pública                 │   │
│  │         │                                                │   │
│  │         └── Subnets Privadas ── NAT Gateway ── EIP       │   │
│  │                  │                                       │   │
│  │                  └── Route Table Privada                  │   │
│  └──────────────────────────────────────────────────────────┘   │
│                          │ vpc_id, subnet_ids                    │
│                          ▼                                       │
│  ┌────────────────┐  ┌────────────────────────────────────┐     │
│  │  MÓDULO ECS    │  │       MÓDULO ECS_SERVICE           │     │
│  │                │  │                                    │     │
│  │  Cluster ──────┼──┼──▶ ECS Service                    │     │
│  │  (Fargate)     │  │       ▲                            │     │
│  └────────────────┘  │       │ imagen Docker              │     │
│                      │   Task Definition                  │     │
│  ┌────────────────┐  │       │                            │     │
│  │  MÓDULO ECR    │  │       ▼                            │     │
│  │                │  │   ALB ── Target Group ── Listener  │     │
│  │  retail-ui     │──┼──▶ (recibe tráfico HTTP)          │     │
│  │  retail-admin  │  │                                    │     │
│  │  retail-catalog│  │   Security Groups                  │     │
│  │  retail-cart   │  │   CloudWatch Logs                  │     │
│  │  retail-checkout│ │                                    │     │
│  │  retail-orders │  └────────────────────────────────────┘     │
│  └────────────────┘                                              │
└─────────────────────────────────────────────────────────────────┘
```

En el código, el módulo `ecs_service` recibe todo lo que necesita de los otros módulos vía variables. Así se vería la invocación (no está en el repo aún, pero así se usaría):

```hcl
module "retail_ui_service" {
  source = "../../modules/ecs_service"

  app_name           = "retail-ui"
  environment        = var.environment
  cluster_id         = module.cluster.cluster_id           # ← viene del módulo ecs
  vpc_id             = module.networking.vpc_id             # ← viene del módulo networking
  public_subnet_ids  = module.networking.public_subnet_ids  # ← viene del módulo networking
  private_subnet_ids = module.networking.private_subnet_ids # ← viene del módulo networking
  image_url          = module.ecr["retail-ui"].repository_url  # ← viene del módulo ecr
  execution_role_arn = "arn:aws:iam::..."
}
```

### Orden de creación

1. **Networking** se crea primero: genera la VPC, subnets, gateways y rutas.
2. **ECS Cluster** se crea en paralelo: no depende de la red.
3. **ECR** se crea en paralelo: tampoco depende de la red.
4. **ECS Service** (cuando se use) necesita los outputs de los tres anteriores:
   - `vpc_id` y `subnet_ids` del módulo networking.
   - `cluster_id` del módulo ECS.
   - `repository_url` del módulo ECR (como `image_url`).

---

## Glosario rápido

| Término | Significado |
|---|---|
| **VPC** | Red privada virtual dentro de AWS |
| **Subnet** | Subdivisión de la VPC, con su propio rango de IPs |
| **CIDR** | Notación para definir rangos de IPs (ej: `10.0.0.0/16`) |
| **Internet Gateway** | Puerta de entrada/salida a internet para la VPC |
| **NAT Gateway** | Permite a recursos privados acceder a internet sin ser accesibles desde afuera |
| **Elastic IP** | Dirección IP pública fija |
| **Route Table** | Reglas que definen cómo se enruta el tráfico de red |
| **Security Group** | Firewall virtual que controla tráfico entrante y saliente |
| **ALB** | Balanceador de carga que distribuye peticiones HTTP entre contenedores |
| **Target Group** | Grupo de destinos que reciben tráfico del ALB |
| **ECR** | Registro privado de imágenes Docker en AWS |
| **ECS** | Servicio de AWS para ejecutar contenedores |
| **Fargate** | Modalidad serverless de ECS (no administrás servidores) |
| **Task Definition** | Receta que define cómo ejecutar un contenedor |
| **ECS Service** | Mantiene la cantidad deseada de tareas corriendo |
| **Terraform** | Herramienta para definir infraestructura como código |
| **Module** | Bloque reutilizable de Terraform |
| **Backend S3** | Almacenamiento remoto del estado de Terraform |
| **Availability Zone** | Datacenter físicamente separado dentro de una región de AWS |
