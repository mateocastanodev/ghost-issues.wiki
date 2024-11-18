# Documentación - Entrega Semana

# Release Entrega Semana 6: https://github.com/mateocdev/ghost-issues/tree/v2.0.1

 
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
* Automatización de comparaciones visuales: Genera informes interactivos de manera simple y rápida cuando se ejecuta standalone y destaca diferencias visuales con precisión.
* Integración con pipelines CI/CD: Fácil de incluir en flujos de integración y despliegue continuo para validar cambios visuales automáticamente si se utiliza de manera standalone.
* Configurabilidad: Permite escenarios dinámicos para pruebas visuales específicas.
* Resiliencia a pequeñas diferencias: Ajustes de tolerancia (misMatchThreshold) para ignorar diferencias menores como el antialiasing. Nos pareció muy util esta característica, nos ayuda a identificar mas rápido que cambios visuales se pueden considerar un issue y cuales no.
* Soporte para diseño responsive: Pruebas visuales en múltiples resoluciones con una sola configuración.

### Contras:
* Complejidad en la integración: Basado en las pruebas que hicimos durante el trabajo de la semana, creemos que esta diseñado para trabajar de manera independiente; aunque es cierto que sus 3 comandos se pueden usar programaticamente desde cualquier aplicación en Node JS, la forma en la que funciona no se puede cambiar ni usar ciertas funcionalidades de manera especifica, requiere adaptaciones adicionales, como la inyección dinámica de configuración para que puede leer nuestros screenshots capturados en las pruebas e2e.
* Falta de soporte para capturas individuales: No tiene una API directa para capturar imágenes paso a paso; se necesitan soluciones alternativas como en el caso de kraken se utiliza el driver de webdriverio que ya viene incluido. Se intento hacer con Backstop pero tomar una captura solo es posible dentro del contexto de una prueba así que no se puede aislar esa funcionalidad y usarla libremente.
* Dependencia de configuraciones estáticas: Los escenarios dinámicos necesitan ser generados antes de ejecutar las comparaciones. Es por eso que se necesita un archivo configuración existente previamente.
* Limitaciones en los escenarios: No funciona con rutas locales sin un servidor HTTP, lo que agrega pasos extra al flujo de configurar los escenarios cuando se tienen resultados (screenshots) que no fueron capturados por BackstopJS sino por otra herramienta (kraken con webdriverio).
* Curva de aprendizaje: Configurar BackstopJS para usos personalizados requiere tiempo y conocimientos específicos.

## PixelMatch

### Pros
* Detección Precisa de Diferencias:

Pixelmatch es una biblioteca que ofrece una detección precisa de diferencias píxel a píxel entre imágenes. Permite establecer un umbral de sensibilidad, lo que ayuda a reducir falsos positivos causados por diferencias menores, como el antialiasing.
Automatización con Cypress:

Cypress es una herramienta poderosa para pruebas end-to-end que ofrece una API fácil de usar, lo que permite integrar pruebas visuales de manera fluida en el flujo de trabajo de pruebas automatizadas.
* Feedback Rápido:

Las pruebas visuales con Cypress y Pixelmatch pueden proporcionar un feedback rápido sobre cambios en la interfaz de usuario, permitiendo a los desarrolladores detectar y corregir errores visuales antes de que lleguen a producción.
Configuración Flexible:

Puedes personalizar la comparación de imágenes con Pixelmatch ajustando parámetros como el umbral de sensibilidad y el canal de color.
Integración en CI/CD:

Es fácil integrar las pruebas de regresión visual en un proceso de integración continua/despliegue continuo (CI/CD), asegurando que las regresiones visuales se detecten automáticamente en cada ciclo de desarrollo.
### Contras
* Configuración Inicial:

La integración de Pixelmatch con Cypress requiere una configuración inicial adicional, incluida la captura y almacenamiento de capturas de pantalla de referencia y la configuración de scripts para comparar imágenes.
* Mantenimiento de Capturas de Pantalla:

Las capturas de pantalla de referencia deben mantenerse y actualizarse cada vez que haya cambios intencionados en la interfaz de usuario, lo que puede ser tedioso en proyectos con cambios frecuentes.
* Sensibilidad a Cambios Menores:

Aunque el umbral de sensibilidad ayuda a reducir falsos positivos, aún pueden surgir problemas con cambios menores en las fuentes, tamaños de pantalla, o renderizado del navegador que podrían no ser relevantes pero desencadenan fallos en las pruebas.
* Limitaciones de Comparación Visual:

Las pruebas de regresión visual no pueden identificar problemas funcionales o de lógica en la aplicación. Necesitan ser complementadas con pruebas funcionales para una cobertura completa.
* Dependencia de la Plataforma:

Las diferencias en el renderizado entre distintos navegadores o sistemas operativos pueden afectar los resultados de las pruebas visuales, lo que requiere una estrategia de pruebas cuidadosa para manejar tales variaciones.
### Conclusión
Usar Pixelmatch con Cypress para pruebas de regresión visual ofrece una manera efectiva de detectar cambios no deseados en la interfaz de usuario, pero requiere una gestión cuidadosa de las capturas de pantalla de referencia y una consideración de las diferencias menores en el renderizado. Es ideal en un entorno de desarrollo ágil donde el feedback rápido es crucial, pero debe ser parte de una estrategia de pruebas más amplia que incluya pruebas funcionales.
# Enlace a las estrategias de prueba.

Estrategia de pruebas actualizada para VRT: https://docs.google.com/document/d/1k-YUKTBYdys0aanXa7crDCJbANg5UEFD/edit?usp=sharing&ouid=113627360958299965139&rtpof=true&sd=true

# Enlace al sistema de registro de incidencias.

Pagina de registro de incidencias del proyecto: https://github.com/mateocdev/ghost-issues/issues

Incidencias encontradas al aplicar VRT
1. https://github.com/mateocdev/ghost-issues/issues/19
2. https://github.com/mateocdev/ghost-issues/issues/20
3. https://github.com/mateocdev/ghost-issues/issues/21
4. https://github.com/mateocdev/ghost-issues/issues/22
5. https://github.com/mateocdev/ghost-issues/issues/23
6. https://github.com/mateocdev/ghost-issues/issues/24
7. https://github.com/mateocdev/ghost-issues/issues/25


# Enlace al video.

Video explicativo: https://www.loom.com/share/51c076b4adc74ef285b63f85cad1a453