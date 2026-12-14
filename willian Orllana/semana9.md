<<<<<<< Updated upstream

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
=======
# Bases de Datos y Seguridad CMS

## Resguardo y Restauración de Bases de Datos (BD)

El resguardo de bases de datos (backups) constituye la base de la continuidad operativa y la recuperación ante desastres frente a fallos técnicos, errores humanos o ciberataques. Una estrategia sólida combina tres modalidades principales: los **respaldos completos (Full)**, que duplican la totalidad de la información brindando máxima seguridad pero exigiendo mayor tiempo y espacio; los **respaldos incrementales**, que guardan únicamente los cambios realizados desde la última copia de cualquier tipo, acelerando el guardado pero requiriendo toda la cadena para restaurar; y los **respaldos diferenciales**, que capturan las modificaciones acumuladas desde el último respaldo completo, logrando un equilibrio eficiente entre velocidad de creación y rapidez de recuperación.

Para blindar la infraestructura contra pérdidas catastróficas, el estándar de la industria exige implementar la **regla 3-2-1**, la cual dicta conservar tres copias íntegras de los datos en dos medios o soportes diferentes (como discos locales y almacenamiento en la nube), asegurando que al menos una resida fuera de las instalaciones físicas (*off-site*) y preferiblemente sea inmutable. Esta planificación se gobierna mediante dos métricas esenciales: el **RPO** (*Recovery Point Objective*), que determina el volumen máximo de datos que la organización tolera perder medido en tiempo, y el **RTO** (*Recovery Time Objective*), que fija el plazo límite para restablecer el sistema tras una interrupción crítica.

La restauración es el procedimiento técnico de reconstruir la operatividad de la base de datos empleando tanto las copias de seguridad como los registros de transacciones (*binlogs* o *transaction logs*), lo que permite ejecutar recuperaciones exactas en el tiempo (*Point-in-Time Recovery*). Dado que un respaldo corrupto equivale a no tener ninguno, resulta indispensable automatizar las tareas con herramientas nativas como `mysqldump`, `pg_dump` o *cron jobs*, aplicar cifrado en tránsito y en reposo, y realizar simulacros periódicos de restauración en entornos de prueba para certificar la integridad real de los datos antes de una emergencia.

---

## Seguridad en Sistemas de Gestión de Contenidos (CMS)

La seguridad en plataformas CMS (como WordPress, Joomla o Drupal) se centra en reducir la superficie de ataque mediante una estrategia de defensa en profundidad, ya que su uso masivo las convierte en blancos permanentes de bots y ataques automatizados. El primer pilar de protección es el **mantenimiento preventivo**: es vital actualizar sin demora el núcleo (*core*) del sistema, las plantillas y, sobre todo, los plugins o extensiones de terceros, pues estos concentran la mayoría de vulnerabilidades críticas como inyecciones SQL y *Cross-Site Scripting* (XSS). Asimismo, cualquier tema o complemento que no se utilice debe eliminarse por completo del servidor en lugar de dejarse simplemente desactivado.

Respecto al **control de acceso y gestión de identidades**, se debe aplicar con rigor el principio de menor privilegio, asignando a cada usuario exclusivamente los permisos necesarios para su función y eliminando o renombrando la cuenta `admin` predeterminada. El ingreso al panel de administración debe blindarse con contraseñas robustas y únicas, autenticación multifactor (**2FA**), bloqueo automático tras múltiples intentos fallidos para mitigar ataques de fuerza bruta, y el ocultamiento o restricción por dirección IP de las rutas estándar de inicio de sesión como `/wp-admin` o `/administrator`.

En el plano de **servidor, red y endurecimiento (Hardening)**, es obligatorio cifrar todas las comunicaciones mediante certificados **SSL/TLS (HTTPS)** e implementar un **WAF** (*Web Application Firewall*) que filtre peticiones maliciosas antes de que lleguen a la aplicación. A nivel de sistema de archivos, se deben asignar permisos estrictos (`755` para carpetas y `644` para archivos), bloquear la ejecución de scripts PHP dentro de los directorios de subida multimedia (`/uploads`), desactivar el editor de código interno del panel y proteger los archivos de configuración críticos como `wp-config.php` donde se alojan las credenciales de la base de datos.

---

## Tablas y Llaves Foráneas en Bases de Datos Relacionales

En el modelo relacional, las **tablas** representan la unidad fundamental de almacenamiento, estructurando la información de cada entidad en filas (registros o tuplas) y columnas (atributos con tipos de datos definidos). Para asegurar que cada fila pueda identificarse de manera inequívoca y evitar duplicidades en el sistema, toda tabla debe contar con una **Llave Primaria (Primary Key - PK)** sometida a dos reglas inviolables: sus valores deben ser estrictamente únicos en toda la tabla y jamás pueden contener valores nulos (`NOT NULL`). Esta llave funciona como el identificador exclusivo de cada registro y sirve como punto de anclaje para vincular información entre distintas entidades.

La **Llave Foránea (Foreign Key - FK)** es un atributo (o grupo de atributos) ubicado en una tabla secundaria o "hija" que apunta directamente a la **Llave Primaria** o llave única de una tabla principal o "padre". Su propósito central es materializar las relaciones lógicas del negocio —ya sean de uno a uno (`1:1`), de uno a muchos (`1:N`) o de muchos a muchos (`N:M` mediante tablas puente)— permitiendo normalizar la base de datos para eliminar la redundancia y optimizar el espacio. Además, indexar correctamente las llaves foráneas acelera drásticamente el rendimiento del motor al cruzar grandes volúmenes de datos mediante consultas `JOIN`.

El verdadero poder de las llaves foráneas radica en garantizar la **integridad referencial**, un control automático del gestor que impide la creación de datos inconsistentes o registros "huérfanos" (por ejemplo, prohíbe registrar un pedido asociado a un cliente inexistente). Este mecanismo permite además automatizar las reacciones del sistema ante cambios o borrados en la tabla padre mediante reglas referenciales (`ON DELETE` y `ON UPDATE`): **`RESTRICT`** o `NO ACTION` bloquea la operación si existen registros hijos vinculados; **`CASCADE`** replica automáticamente la eliminación o actualización en todos los registros dependientes; y **`SET NULL`** mantiene los registros hijos intactos pero vacía el campo de referencia asignándole un valor nulo.
>>>>>>> Stashed changes
