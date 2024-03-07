# Entrega #4 Semana 6

### Division de Actividades:

|   Integrante                     | Entrega 4  |
|----------------------------------|------------|
| Jhon Fredy Guzmán Caicedo        | Microservicio Cotratos (CQRS - Eventos) |
| Haiber Humberto Galindo Sanchez  | Microservicio Propiedades (CQRS - Eventos) |
| Jorge M. Carrillo                | Microservicio Propiedades (CQRS - Eventos) |
| Shiomar Alberto Salazar Castillo | Microservicio Cotratos (CQRS - Eventos) | 

### Decisiones de arquitectura
Acorde al problema planteado por propiedades de los Alpes se ha diseñado una arquitectura que cumpla con las características necesarias para su operación, a continuación, se detallan las decisiones de arquitectura más relevantes. 

* **Arquitectura Hexagonal:**  también conocida como arquitectura de puertos y adaptadores permite aislar la lógica de negocio de las conexiones externas con otros componentes mediante la separación en componentes con bajo acoplamiento. 

* **CQRS:** Es un patrón de diseño que nos permite separar las lecturas y los comandos, tanto a nivel de código e incluso llegar hasta el escalamiento independiente, para propiedades de los Alpes cada componente tiene independiente la lógica de consulta de la lógica de los comandos de creación. 

* **Estilo de Arquitectura Microservicios:** El estilo de arquitectura basada en microservicios nos permite generar servicios independientes con responsabilidades claramente definidas acorde a su contexto acotado, cada microservicio tiene la posibilidad de escalar horizontalmente independientemente acorde a la carga que su funcionalidad requiera, así como su despliegue. El estilo de arquitectura de microservicios aumenta la dificultad de implementación y monitoreo. 

* **Comunicación basada en Eventos:** para favorecer la flexibilidad y bajo acoplamiento del sistema, se busca una comunicación basada en eventos, lo que permite realizar llamadas asíncronas, mejoras tiempos de respuesta añadiendo respuestas simuladas y permitiendo que otros componentes puedan escalar acorde a la carga que sea inyectada.  

### AVRO
Decidicmos usar Avro porque es un proyecto de código abierto que proporciona servicios de serialización e intercambio de datos. Estos servicios se pueden utilizar juntos o separados. Avro facilita el intercambio de big data entre programas escritos en cualquier lenguaje. Con el servicio de serialización, los programas pueden serializar datos de manera eficiente en archivos o mensajes. El almacenamiento de datos es compacto y eficiente. Avro almacena tanto la definición de datos como los datos juntos en un mensaje o archivo.\
Avro almacena la definición de datos en formato JSON, lo que facilita su lectura e interpretación. Los datos en sí se almacenan en formato binario, lo que los hace compactos y eficientes.\
Una de las características principales de Avro es su sólida compatibilidad con esquemas de datos que cambian con el tiempo, lo que a menudo se denomina evolución de esquema. Avro gestiona cambios de esquema como campos faltantes, campos agregados y campos modificados; como resultado, los programas antiguos pueden leer datos nuevos y los programas nuevos pueden leer datos antiguos.
### CRUD
En la arquitectura propuesta, se implementó CRUD como patrón del almacenamiento. Crear, leer, actualizar y eliminar (CRUD) son las cuatro operaciones básicas del almacenamiento persistente. \
Cuando creamos APIs, queremos que nuestros modelos proporcionen estos cuatro tipos básicos de funcionalidad. El modelo debe poder crear, leer, actualizar y eliminar recursos. 


### Video de la Entrega 4

[Video entrega 4](https://uniandes-my.sharepoint.com/:v:/r/personal/s_salazarc_uniandes_edu_co/Documents/Apps-No-Monoliticas/Entrega4/video1518578765.mp4?csf=1&web=1&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=UIKfWM )