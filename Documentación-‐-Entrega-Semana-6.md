# Documentación - Entrega Semana 
## Nombres y correos uniandes de los estudiantes que participaron en la entrega.

Integrante 1:
* Mateo Castaño
* m.castano1@uniandes.edu.co

Integrante 2:
* Herald Olivares
* h.olivares@uniandes.edu.co

## Detalle de las funcionalidades de la ABP

Nota: Dado que la autenticación es necesaria en todos los escenarios, y debido a que esos pasos no son esenciales para describir los escenarios; son detalles incidentales no hemos incluido la funcionalidad de login, no obstante dentro del código de nuestras pruebas e2e si tenemos un flujo de autenticación reutilizables con el patron page object.

### 1. Administración de Publicaciones
Descripción: Proporciona a los administradores la capacidad de crear, editar, publicar y despublicar contenidos en forma de publicaciones.

### 2. Administración de Etiquetas
Descripción: Permite a los administradores organizar y clasificar las publicaciones mediante etiquetas.

### 3. Administración de Miembros
Descripción: Facilita a los administradores la gestión de los miembros del sitio, incluyendo la invitación de nuevos miembros y la búsqueda de miembros.

### 4. Configuración del Sitio
Descripción: Permite a los administradores del sitio modificar la configuración general, incluyendo el título del sitio y su apariencia.

### 5. Administración de Comentarios
Descripción: Proporciona a los administradores la capacidad de gestionar los comentarios en las publicaciones, permitiendo aprobar, rechazar o eliminar comentarios.

## Escenarios Seleccionados para Pruebas

Detalle de los escenarios que fueron incluidos en ambas versiones para las pruebas de regresión visual.
### Escenarios de Administración de Publicaciones
* Post-01: Verificar que un administrador puede crear una nueva publicación con título y contenido.
* Post-02: Verificar que un administrador puede publicar y luego despublicar un post borrador (draft).
### Escenarios de Administración de Etiquetas
* Tag-01: Verificar que un administrador puede crear una nueva etiqueta con solo el nombre.
* Tag-02: Verificar que un administrador puede asignar etiquetas a una publicación.
### Escenarios de Administración de Usuarios
* Member-01: Verificar que un administrador puede registrar a un nuevo miembro al sitio.
* Member-02: Verificar que un administrador puede buscar un miembro existente.
### Escenarios de Configuración del Sitio
* Config-01: Verificar que un administrador puede actualizar el título del sitio en las configuraciones generales.
* Config-02: Verificar que un administrador puede cambiar el tema del sitio desde la configuración.
### Escenarios de Administración de Comentarios
* Comment-01: Verificar que un administrador puede ver la lista de comentarios en una publicación.
* Comment-02: Verificar que un administrador puede aprobar un comentario pendiente.
* Comment-03: Verificar que un administrador puede eliminar un comentario.


# Resumen de Pros y Contras de cada Herramienta
## BackstopJS
### Pros:

### Contras:

# Enlace a las estrategias de prueba.

# Enlace al sistema de registro de incidencias.

# Enlace al video.