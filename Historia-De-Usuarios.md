## HU-000. Registro de Libros
**Como** administrador, **quiero** registrar nuevos libros en el sistema con información detallada, **para** asegurar que el catálogo de la biblioteca esté actualizado.
Criterios de Aceptación:
* 	El sistema debe permitir ingresar título, autor, año de publicación, editorial, tipo de literatura y foto (opcional).
* 	Se debe poder registrar múltiples ejemplares de un mismo título.
* 	La información debe almacenarse de manera estructurada y ser accesible para búsquedas.
## HU-001. Modificación y Eliminación de Libros
**Como** administrador, **quiero** modificar o eliminar la información de los libros registrados, **para** mantener el catálogo actualizado y corregir errores.
Criterios de Aceptación:
* 	El sistema debe permitir la edición de cualquier campo de información de un libro.
* 	Se debe poder eliminar libros solo si no están en préstamo.
* 	Los cambios deben reflejarse en tiempo real en el catálogo.
## HU-002. Búsqueda de Libros
**Como** usuario, **quiero** buscar libros dentro del catálogo utilizando diferentes criterios, **para** encontrar fácilmente los títulos de mi interés.
Criterios de Aceptación:
* 	Se debe poder buscar por título, autor, categoría o disponibilidad.
* 	Los resultados deben mostrarse en una lista organizada con información clave del libro.
* 	La búsqueda debe ser rápida y eficiente.
## HU-003. Consulta de Disponibilidad
**Como** usuario, **quiero** visualizar si un libro está disponible o en préstamo, **para** saber si puedo solicitarlo.
Criterios de Aceptación:
* 	El estado del libro debe mostrarse claramente en la búsqueda.
* 	Si un libro está en préstamo, se debe indicar la fecha estimada de devolución.
## HU-004. Registro de Usuarios
**Como** usuario, **quiero** registrarme en el sistema con mi información personal validada, **para** poder solicitar préstamos de libros.
Criterios de Aceptación:
* 	Se debe ingresar nombre, código, programa académico, correo y celular.
* 	La información ingresada debe ser validada antes de su almacenamiento.
* 	Una vez registrado, el usuario no podrá modificar su información personal.
## HU-005. Gestión de Préstamos
**Como** administrador, **quiero** registrar el préstamo de un libro a un usuario, **para** llevar control sobre el estado de los ejemplares.
Criterios de Aceptación:
* 	Se debe seleccionar el libro y el usuario.
* 	Se establecerá automáticamente una fecha de vencimiento para la devolución.
* 	El sistema actualizará el estado del libro a "En préstamo".
## HU-006. Gestión de Devoluciones
**Como** administrador, **quiero** registrar la devolución de un libro, **para** actualizar su estado en el sistema y permitir nuevos préstamos.
Criterios de Aceptación:
* 	Se debe poder registrar la devolución de un libro específico.
* 	El sistema debe actualizar su estado a "Disponible".
* 	Si el usuario devuelve el libro con retraso, se debe registrar una multa.
## HU-007. Consulta de Préstamos Activos
**Como** usuario, **quiero** ver qué libros tengo en préstamo y su fecha de vencimiento, **para** gestionar mis devoluciones a tiempo.
Criterios de Aceptación:
* 	El usuario podrá ver un listado de sus libros en préstamo con fechas de devolución.
* 	Se debe mostrar cuántos días restan antes de la fecha límite.
* 	Si hay retrasos, se debe indicar la multa generada.
## HU-008. Bloqueo de Usuarios
**Como** administrador, **quiero** bloquear usuarios con multas o retrasos en la devolución de libros, **para** garantizar el cumplimiento de las normas de la biblioteca.
Criterios de Aceptación:
* 	Si un usuario tiene retrasos o multas, no podrá solicitar nuevos préstamos.
* 	El administrador podrá desbloquear al usuario una vez regularice su situación.
## HU-009. Seguimiento del Historial de Préstamos
**Como** administrador, **quiero** revisar el historial de préstamos y devoluciones de un usuario, **para** detectar patrones de incumplimiento.
Criterios de Aceptación:
* 	Se debe mostrar un historial completo con fechas y estados de cada préstamo.
* 	Se debe permitir filtrar por usuario o por fecha.

