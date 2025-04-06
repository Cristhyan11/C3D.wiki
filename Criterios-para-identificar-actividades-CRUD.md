Criterios para Identificar e Implementar Actividades CRUD

Durante el desarrollo del sistema, se analizaron las funcionalidades descritas en el enunciado del proyecto para identificar las operaciones esenciales sobre los datos. A partir de este análisis, se definieron las actividades CRUD (Crear, Leer, Actualizar y Eliminar) considerando los siguientes aspectos:

- Persistencia de datos clave: Se determinó que entidades como usuarios, espacios y reservas requieren almacenamiento y gestión en la base de datos para garantizar el correcto funcionamiento del sistema.

- Interacción del usuario con el sistema: Se priorizaron las acciones que los usuarios finales pueden realizar, como registrar reservas, gestionar su información personal o consultar la disponibilidad de espacios.

- Mantenimiento y gestión de la información: Se incluyeron operaciones que permiten actualizar o eliminar datos en caso de errores o cambios necesarios por parte de los administradores o usuarios.

- Consultas esenciales para la operación: Se implementaron operaciones de lectura para obtener información específica o listados generales, como visualizar todas las reservas o los espacios disponibles.

Estos criterios permitieron definir los modelos de datos y construir los endpoints REST correspondientes, asegurando una arquitectura coherente y funcional para la aplicación.
