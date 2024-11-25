# Cypress

## Escenarios de Validación
### Pool de Datos A-priori
* Crear un usuario y validar su creación.
* Crear un tag y validar su creacion
* Desactivar una suscripción para un miembro existente y validar.
* Crear un newsletter y verificar su existencia.
* Modificar el titulo y la descripcion del sitio
* Modificar a un usuario y agregarle 500 caracteres en nota el maximo permitido.
* Modificar a un usuario y agregarle mas de 500 caracteres que no son los permitidos.
* Actualizar información de un tag y verificar la actualización.
* Agregar staff como contribuidor a la plataforma
* Modificar la información de un miembro y verificar el cambio.

<img width="454" alt="Screenshot 2024-11-24 at 6 42 57 PM" src="https://github.com/user-attachments/assets/c6841d38-9c52-4aa1-9b77-a4f8957a3553">


### Escenario Aleatorio
* Generar un usuario aleatorio y verificar su creación.
* Asignar un tag aleatorio a un post y validar la asociación.
* Modificar un miembro con un email invalido.
* Crear un newsletter con contenido aleatorio y verificar.
* Modificar el titulo y la descripcion del sition con nombres aleatorios.
* Cambiar aleatoriamente con texto aleatorio de 500 caractares.
* Cambiar aleateoriamente con texto aleatorio de mas de 500 caracteres no permitidos.
* Actualizar un tag con un nombre aleatorio
* Agregar a staff como contribuidor con datos aleatorios a la plataforma
* Cambiar aleatoriamente la informacion de un miembro y verificar el cambio

<img width="1512" alt="Screenshot 2024-11-24 at 9 06 55 PM" src="https://github.com/user-attachments/assets/6d624d69-fdd9-48e8-aaa7-94ce366a6606">

### Pool de Datos (Pseudo) Aleatorio Dinámico

* Actualiza el color de un tag con un dato pseudo aleatorio
* Generar un tag aleatorio y asignarlo a un post.
* Crear una suscripción aleatoria para un post aleatorio.
* Enviar un newsletter aleatorio a un miembro aleatorio.
* Asociar un label aleatorio a un miembro aleatorio.
* Cambiar el estado de un usuario al azar.
* Modificar un tag aleatorio y verificar.
* Crear un newsletter aleatorio y verificar el contenido.
* Eliminar una suscripción aleatoria y validar.
* Modificar un miembro aleatorio y verificar los cambios.
<img width="1512" alt="Screenshot 2024-11-24 at 10 53 03 PM" src="https://github.com/user-attachments/assets/858008c1-f57f-45f0-a2b2-dc997343c3ad">


# Kraken

* Uso Pool de Datos A-Priori: Principalmente para pruebas donde los datos deben ser consistentes y para repetir el flujo satisfactoriamente.
Lo hemos usado para validaciones de límites y pruebas negativas planificadas. Ejemplo: Verificar que un título de 256 caracteres no sea válido.
* Uso de Pool de Datos Pseudo-Aleatorio Dinámico: Para explorar combinaciones no anticipadas de datos. Lo hemos usado para pruebas donde los datos deben adaptarse a cambios dinámicos del sistema y donde pueden haber muchas combinaciones que se deben generar al momento de la prueba utilizando un schema. Ejemplo: Probar con combinaciones aleatorias de títulos con caracteres especiales y contenido generado dinámicamente.
* Uso Generación Aleatoria: Se generar valores requeridos para el escenario especifico sin necesidad de un esquema, por ejemplo establecer una valor vacio y otro aleatorio entre titulo y contenido.



## Escenarios de Validación
### Pool de Datos A-priori
* Post-01: Crear una nueva publicación con título y contenido valido
* Post-02: Crear nuevo Post con titulo que excede largo permitido
* Post-08: Publicar post nuevo con título y contenido.
* Page-01: Crear una nueva pagina con título y contenido valido
* Page-02: Crear nueva Pagina con titulo que excede largo permitido
* Page-08: Publicar pagina nueva con título y contenido.
* Member-01: Crear un nuevo miembro con datos validos
* Member-03: Crear un nuevo miembro con correo duplicado
* Config-02: Actualizar el título del sitio con un titulo fuera del limite
* Config-05: Actualizar el color del sitio con un color fuera del limite
* Tag-02: Crear una nueva etiqueta con nombre y descripcion fuera del limite

### Pool de Datos (Pseudo) Aleatorio Dinámico
* Post-03: Crear nuevo Post con titulo que contiene caracteres especiales
* Post-04: Buscar post con titulo que contiene caracteres especiales
* Page-03: Crear nueva Pagina con titulo que contiene caracteres especiales
* Page-04: Buscar pagina con titulo que contiene caracteres especiales
* Member-02: Crear un nuevo miembro con datos con correo invalido
* Config-03: Actualizar el título del sitio con caracteres especiales
* Tag-03: Crear una nueva etiqueta con nombre y descripcion caracteres especiales

### Escenario Aleatorio
* Post-05: Crear nuevo Post con título o contenido en blanco
* Post-06: Publicar Post con título o contenido en blanco
* Post-07: Editar Post a título y contenido en blanco y publicar
* Page-05: Crear nueva Pagina con título o contenido en blanco
* Page-06: Publicar Pagina con título o contenido en blanco
* Page-07: Editar Pagina a título y contenido en blanco y publicar
* Config-01: Actualizar el título del sitio con un titulo valido
* Config-04: Actualizar el color del sitio con un color valido
* Tag-01: Crear una nueva etiqueta con nombre y descripcion valida
* Tag-04: Asignar un tag aleatorio a un post y validar la asociación.