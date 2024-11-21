# Funcionalidades Cypress

## Gestión de Usuarios:

* Creación, modificación y cambio de estado de usuarios.
* Asignación de roles a usuarios.

## Gestión de Tags:

* Creación, modificación y asociación de tags a posts.

## Gestión de Suscripciones:

* Creación, eliminación y validación de suscripciones para miembros y posts.

## Gestión de Newsletters:

* Creación, envío y verificación de newsletters hacia los miembros.
## Gestión de Labels:

* Creación y asociación de labels a miembros.
## Gestión de Miembros:

* Creación, modificación y etiquetado de miembros.

# Escenarios identificados cypress

## Escenarios de Validación
### Pool de Datos A-priori
* Crear un usuario con rol específico y validar su creación.
* Asignar un tag a un post existente y verificar la asociación.
* Crear una suscripción para un miembro existente y validar.
* Enviar un newsletter a un miembro y verificar el envío.
* Asociar un label a un miembro y comprobar la asociación.
* Cambiar el estado de un usuario y validar el cambio.
* Actualizar información de un tag y verificar la actualización.
* Validar la creación de un newsletter con contenido fijo.
* Eliminar una suscripción y confirmar la eliminación.
* Modificar la información de un miembro y verificar el cambio.
### Pool de Datos (Pseudo) Aleatorio Dinámico
* Generar un usuario aleatorio y verificar su creación.
* Asignar un tag aleatorio a un post y validar la asociación.
* Crear una suscripción aleatoria y comprobar su creación.
* Enviar un newsletter con contenido aleatorio y verificar.
* Asociar un label aleatorio a un miembro y validar.
* Cambiar aleatoriamente el estado de un usuario y verificar.
* Actualizar aleatoriamente un tag y comprobar el cambio.
* Crear un newsletter aleatorio y validar su creación.
* Eliminar una suscripción aleatoria y verificar.
* Modificar aleatoriamente un miembro y comprobar el cambio.
### Escenario Aleatorio
* Crear un usuario aleatorio y asignarle un rol al azar.
* Generar un tag aleatorio y asignarlo a un post.
* Crear una suscripción aleatoria para un post aleatorio.
* Enviar un newsletter aleatorio a un miembro aleatorio.
* Asociar un label aleatorio a un miembro aleatorio.
* Cambiar el estado de un usuario al azar.
* Modificar un tag aleatorio y verificar.
* Crear un newsletter aleatorio y verificar el contenido.
* Eliminar una suscripción aleatoria y validar.
* Modificar un miembro aleatorio y verificar los cambios.
