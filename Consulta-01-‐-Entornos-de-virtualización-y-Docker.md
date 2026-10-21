# Consulta 01 - Entornos de virtualización y Docker.
## Estudiante: Cristian Rodrigo Abad Navas




### 1. ¿Qué es la virtualización en informática?
La virtualización es una tecnología que permite crear representaciones virtuales de servidores, memoria y otras maquinas físicas. Se utilizan para poder manejar el hardware de manera mas eficiente, creando entornos aislados dentro del mismo equipo de hardware, y es esencial para entender los servicios de computación en la nube.
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/e4aa147a-6bad-40b7-8304-52938f2a1c1f" />



### 2. ¿Qué es Docker y para qué sirve?
Docker es una plataforma de código abierto basada en Linux que se utiliza para empaquetar el software en paquetes estandarizados llamados contenedores, los cuales tienen el código de una aplicación, así como su entorno incluyendo bibliotecas, herramientas del sistema y la versión ejecutable. A diferencia de una maquina virtual que separa un sistema físico en varias maquinas independientes, el Docker utiliza contenedores para ejecutar aplicaciones portables y ligeras en cualquier entorno sin tener que emular un sistema operativo completo

<img width="524" height="426" alt="image" src="https://github.com/user-attachments/assets/2a186a9a-514b-4daf-b4d5-759dd9908971" />

### 3. ¿Qué es un contenedor en Docker?
Un contenedor Docker es un paquete de software ligero, independiente y ejecutable que incluye lo necesario para ejecutar un programa, lo que implica cargar su entorno, bibliotecas y código. Una aplicación en Docker se divide en diferentes contenedores aislados, lo que garantiza que funcionen en diferentes entornos. De forma mas simple, si una aplicación es un barco, su código, base de datos, interfaz, etc. son diferentes contenedores, y puedes mover ese barco por distintos entornos sin alterar el contenido del barco.

<img width="723" height="285" alt="image" src="https://github.com/user-attachments/assets/2f35ea4e-8967-4148-a651-b53d1ec2b9c5" />

### 4. ¿En qué situaciones se utiliza Docker?

Debido a su portabilidad, construcción por capas y capacidad de restauración, Docker tiene cuatro aplicaciones principales: Microservicios, integracion y entrega continuos, procesamiento de datos y contenedores como servicio

* Microservicios: Permite dividir aplicaciones grandes en módulos independientes y livianos, que se pueden escalar independientemente.
* Integración y entrega continuos: Automatiza y estandariza las fases de prueba y despliegue, garantizando que el software funcione igual que en su entorno de desarrollo.
* Procesamiento de datos: Empaqueta algoritmos, scripts y pipelines con sus dependencias complejas, haciendolos portables.
* Contenedores como servicio: Proporciona una infraestructura estandarizada para que los equipos desarrollen y administren aplicaciones de forma automatizada


<img width="450" height="400" alt="image" src="https://github.com/user-attachments/assets/96079429-4589-4e5a-bb83-c1aa18cdf686" />



## Bibliografía
- https://aws.amazon.com/es/what-is/virtualization/
- https://aws.amazon.com/es/compare/the-difference-between-docker-vm/
- https://www.redhat.com/es/topics/containers/what-is-docker
- https://aws.amazon.com/es/docker/
- https://www-freecodecamp-org.translate.goog/news/how-docker-containers-work/?_x_tr_sl=en&_x_tr_tl=es&_x_tr_hl=es&_x_tr_pto=tc