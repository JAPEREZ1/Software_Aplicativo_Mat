# Investigación: Bases de Datos y Seguridad en CMS

## 1. Resguardo y Restauración de Bases de Datos

Lo que entendí sobre el **resguardo** (`backup`) es que básicamente se trata de sacar *copias de seguridad* de la base de datos para no perder toda la información si falla el servidor o si alguien borra algo por error. Para hacerlo bien y no llenar el disco, existen tres formas principales: el **respaldo completo** (que copia toda la base desde cero), el **diferencial** (que solo guarda los cambios desde el último completo) y el **incremental** (que guarda únicamente lo nuevo desde el último respaldo que se haya hecho).

Por otro lado, la **restauración** es el proceso de volver a cargar esas copias para que el sistema vuelva a funcionar después de un fallo. Algo muy importante que vi es que, si se combinan respaldos, hay que respetar un orden al restaurar: primero va el *completo*, luego el *último diferencial* y al final los *incrementales* en orden de fecha. También entendí que hay que probar estas copias de vez en cuando para estar seguros de que el archivo no esté dañado antes de que pase una emergencia real.

---

## 2. Seguridad en CMS

En cuanto a la seguridad en los **CMS** como *WordPress*, entendí que el primer paso es controlar bien quién entra al sistema y qué puede hacer. No hay que darle permisos de administrador a cualquiera (***principio de mínimo privilegio***), sino usar contraseñas fuertes con verificación en dos pasos (`2FA`). Además, es muy importante mantener siempre actualizados el CMS, los *plugins* y los temas, ya que la mayoría de los ataques ocurren por aprovechar fallos en componentes viejos.

A nivel más técnico, también se debe proteger el sitio activando el protocolo `HTTPS` con un certificado `SSL` para que los datos viajen cifrados. Otras buenas prácticas que encontré son cambiar la ruta normal del panel de administrador para que no sea tan fácil de adivinar, configurar bien los permisos de las carpetas en el servidor y usar un firewall (`WAF`) que ayude a frenar ataques comunes como la **inyección SQL**.

---

## 3. Tablas y Llaves Foráneas

Sobre las **tablas**, entendí que son la base para organizar la información en *filas* (cada registro) y *columnas* (los atributos o campos). Para que los datos no se repitan ni se desordenen, se aplica la **normalización** y se le asigna una **llave primaria** (`Primary Key`) a cada tabla, que viene a ser un identificador único y obligatorio (como un `ID`) para diferenciar un registro de otro.

Las **llaves foráneas** (`Foreign Keys`) son las que nos permiten conectar una tabla con otra, enlazando un campo de una *tabla hija* con la llave primaria de una *tabla padre*. Su función principal es cuidar la ***integridad referencial***, o sea, evitar que se guarden datos "huérfanos" que apunten a un registro que no existe. Además, nos dejan decidir qué pasa si se borra un dato padre, usando reglas como `ON DELETE CASCADE` (que borra también los datos relacionados) o `RESTRICT` (que impide borrarlo si todavía tiene registros asociados).