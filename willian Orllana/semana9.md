
## 1. Resguardo y Restauración de Bases de Datos

El **resguardo (Backup)** y la **restauración (Restore)** son procesos críticos diseñados para proteger la integridad de la información y garantizar la continuidad del negocio ante fallos de hardware, errores humanos o ciberataques. Para gestionar correctamente las copias de seguridad se emplean tres estrategias principales: el respaldo **completo (Full)**, que duplica toda la base de datos asegurando una recuperación rápida pero con alto consumo de almacenamiento; el **incremental**, que guarda únicamente los cambios realizados desde el último respaldo de cualquier tipo (muy rápido de crear, pero más lento de restaurar); y el **diferencial**, que almacena las modificaciones efectuadas desde el último respaldo completo, logrando un equilibrio entre tiempo y espacio.

Para evitar pérdidas catastróficas se aplica la **Regla 3-2-1**, la cual establece mantener **3** copias de los datos, almacenadas en **2** medios físicos distintos, conservando al menos **1** copia fuera de sitio o en la nube. Además, toda estrategia de recuperación se mide bajo dos métricas esenciales: el **RPO (*Recovery Point Objective*)**, que define la cantidad máxima de datos que una organización puede permitirse perder medida en tiempo, y el **RTO (*Recovery Time Objective*)**, que determina el tiempo máximo tolerado para restablecer el sistema y volver a operar con normalidad.



## 2. Seguridad en CMS

La seguridad en los **Sistemas de Gestión de Contenidos (*WordPress, Joomla, Drupal*)** engloba las configuraciones y buenas prácticas necesarias para impedir el robo de datos, la inyección de código malicioso o el secuestro del sitio web. La principal vía de intrusión suele ser el uso de *plugins* y temas desactualizados o abandonados, seguido por contraseñas débiles y vulnerabilidades como la **inyección SQL (SQLi)** o el ***Cross-Site Scripting* (XSS)**.

Para mitigar estos riesgos, es indispensable mantener actualizado tanto el núcleo (*core*) del CMS como todos sus complementos, eliminando aquellos que no se utilicen. A nivel de control de acceso, se debe exigir la **autenticación en dos pasos (2FA)**, modificar la ruta de inicio de sesión por defecto y aplicar el ***principio de mínimo privilegio*** para que cada usuario tenga únicamente los permisos estrictamente necesarios. Complementariamente, el fortalecimiento técnico (*hardening*) requiere habilitar certificados **SSL (HTTPS)** para cifrar el tráfico, implementar un **WAF (*Web Application Firewall*)** que filtre peticiones maliciosas y restringir los permisos de lectura y escritura en archivos críticos de configuración como `wp-config.php`.



## 3. Tablas y Llaves Foráneas

En las bases de datos relacionales, la información se estructura en **tablas** compuestas por filas (registros) y columnas (atributos), donde cada registro se identifica de manera única mediante una **Llave Primaria (`PK`)**. Para conectar entidades y evitar la duplicidad de datos se utiliza la **Llave Foránea (`FK`)**, que es un campo en una tabla hija que apunta directamente a la llave primaria de una tabla padre. Este vínculo garantiza la **integridad referencial**, una regla del motor de base de datos que impide crear registros "huérfanos" (por ejemplo, registrar un pedido asociado a un cliente inexistente).

El comportamiento de estas relaciones al modificar o eliminar datos se controla mediante reglas referenciales definidas en SQL. La cláusula `ON DELETE CASCADE` elimina automáticamente todos los registros hijos si se borra el registro padre; `ON DELETE RESTRICT` (o `NO ACTION`) bloquea la eliminación del padre mientras existan registros hijos vinculados; y `ON DELETE SET NULL` permite borrar el registro padre dejando en blanco (`NULL`) el campo de la llave foránea en los registros dependientes.

```sql
CREATE TABLE Pedidos (
    id_pedido INT PRIMARY KEY,
    fecha DATE NOT NULL,
    id_cliente INT,
    FOREIGN KEY (id_cliente) REFERENCES Clientes(id_cliente)
        ON DELETE RESTRICT
        ON UPDATE CASCADE
);