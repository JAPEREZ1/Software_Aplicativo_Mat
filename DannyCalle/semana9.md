# Investigación: Bases de Datos y Seguridad

## 1. Resguardo y Restauración de Bases de Datos

El resguardo en una base de datos sirve para guardar una copia de seguridad para proteger la información y evitar perderla ante fallos del sistema los errores humanos o ataques ciberneticos.

La restauración es el proceso de recuperar la informacion utilizando esas copias de seguridad cuando ocurre algun problema.

Ejemplo: Una empresa realiza copias de seguridad de su base de datos diariamente. Si ocurre un daño en el servidor, puede recuperar su información mediante el último respaldo disponible.

## 2. Seguridad CMS

Un Sistema de Gestion de Contenidos es una herramienta que permite crear, administrar y actualizar páginas web sin necesidad de programar todo desde cero.

Ejemplos que hemos visto son WordPress, Joomla y Drupal.

La seguridad en un CMS consiste en proteger el sitio web y su información frente a accesos no autorizados, ataques y vulnerabilidades del sistema.

Medidas de seguridad:
- Utilizar contraseñas seguras.
- Mantener actualizado el CMS y sus complementos.
- Instalar únicamente extensiones confiables.
- Realizar copias de seguridad periódicas.

Ejemplo:Un sitio web creado con WordPress debe actualizar sus complementos y utilizar contraseñas seguras para evitar que personas desconocidas puedan acceder al panel administrativo.

## 3. Tablas y Llaves Foraneas

Las tablas son estructuras que permiten organizar y almacenar información dentro de una base de datos. Están formadas por filas donde estan los registros y columnas donde estan los datos.

Las llaves foráneas son campos que permiten relacionar una tabla con otra utilizando como referencia una llave primaria.

Conceptos importantes:
- Tabla: organiza la información en registros y campos.
- Llave primaria: identifica de manera única cada registro de una tabla.
- Llave foranea: permite establecer relaciones entre dos tablas.

Ejemplo: Una base de datos de una tienda puede tener una tabla llamada Clientes y otra llamada Pedidos. La tabla Clientes tiene un identificador unico q es el id del cliente, mientras que Pedidos utiliza ese mismo identificador como llave foranea para saber a que cliente pertenece cada pedido.