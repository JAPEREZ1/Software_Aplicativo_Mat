# Guía de Exposición — Semana 9

> **Equipo:** Jairo Arévalo, William Orellana, Cristian Berrezueta y Anthony Rodríguez

---

# Tema 1: Resguardo y Restauración BD

## 1. ¿Qué son el Resguardo y la Restauración?
* **Resguardo (*Backup*):** Es el proceso de crear una copia de seguridad de los datos, la estructura (tablas, vistas, procedimientos) y la configuración de una base de datos en un momento determinado.
* **Restauración (*Restore*):** Es el proceso inverso: recuperar la base de datos a partir de una copia de seguridad para volver a dejarla operativa después de una falla.

> **Analogía para explicar en clase:** Es como tener un duplicado de las llaves de tu casa y guardar copias de tus fotos importantes en la nube. Si pierdes el original, puedes recuperar todo sin empezar desde cero.

## 2. ¿Por qué son indispensables?
Una base de datos puede perder información por múltiples causas:
* **Errores humanos:** Ejecutar un `DELETE` o `UPDATE` sin cláusula `WHERE`, o borrar una tabla por accidente.
* **Fallos de hardware o software:** Daño en discos duros, cortes eléctricos o errores durante una actualización.
* **Ciberataques:** *Ransomware* (secuestro de datos), accesos no autorizados o inyección SQL.
* **Desastres físicos:** Incendios, inundaciones o robos en el centro de datos.


## 3. Tipos según el método: Lógico vs. Físico
* **Respaldo Lógico:** Exporta la base de datos como un archivo de texto con sentencias SQL (`CREATE TABLE`, `INSERT INTO`, etc.). Es fácil de leer y portable entre diferentes servidores o versiones (ej. `mysqldump`, `pg_dump`).
* **Respaldo Físico:** Copia directamente los archivos binarios del disco donde el motor almacena los datos. Es mucho más rápido para bases de datos muy grandes, pero depende del mismo motor y versión.

## 4. Buenas prácticas: La Regla 3-2-1 y métricas clave
Para una estrategia profesional se aplica la **Regla 3-2-1**:
1. **3 copias** de los datos (el original + 2 respaldos).
2. En **2 medios distintos** (por ejemplo, disco local + servidor externo).
3. Al menos **1 copia fuera del sitio** (en la nube u otra ubicación física, cifrada).

Dos conceptos útiles para mencionar en la exposición:
* **RPO (*Recovery Point Objective*):** ¿Cuántos datos podemos permitirnos perder? (Ej. si hacemos backups cada hora, nuestro RPO es de 1 hora).
* **RTO (*Recovery Time Objective*):** ¿Cuánto tiempo máximo puede estar caído el sistema mientras restauramos?
* **Regla de oro:** *Un respaldo que nunca se ha probado restaurar no garantiza nada.* Siempre hay que hacer pruebas periódicas de restauración.

## 5. Ejemplos prácticos de comandos


### En PostgreSQL (`pg_dump` / `pg_restore`)
```bash
# Respaldo completo en formato comprimido
pg_dump -U usuario -d nombre_bd -F c -f respaldo.backup

# Restauración
pg_restore -U usuario -d nombre_bd respaldo.backup
```
*(También se pueden realizar de forma visual mediante herramientas como **phpMyAdmin**, **MySQL Workbench**, **pgAdmin** o **DBeaver**).*

> **Idea clave para cerrar el tema:** El resguardo no evita que ocurran fallos, pero garantiza que el negocio pueda sobrevivir y recuperarse rápidamente cuando sucedan.

---

# Tema 2: Seguridad CMS

## 1. ¿Qué es un CMS y por qué es un blanco frecuente?
Un **CMS (*Content Management System* o Sistema de Gestión de Contenidos)** es una plataforma que permite crear, administrar y publicar sitios web sin programar todo desde cero. Ejemplos populares: **WordPress, Drupal, Joomla y Moodle**.

**¿Por qué sufren tantos ataques?**
* Al ser plataformas muy populares (WordPress impulsa más del 40% de la web), los atacantes crean *bots* automatizados que buscan fallos conocidos en miles de sitios a la vez.
* Su código es abierto y muchas veces la debilidad no está en el sistema base (*core*), sino en **plugins, temas y malas configuraciones** instaladas por los usuarios.

## 2. Principales vulnerabilidades y amenazas

| Amenaza | ¿Cómo ocurre en un CMS? | Consecuencia |
| :--- | :--- | :--- |
| **Componentes desactualizados** | Plugins, módulos o temas sin actualizar con fallos públicos conocidos. | Es la **causa #1** de sitios hackeados. |
| **Fuerza bruta y credenciales débiles** | Bots probando miles de contraseñas en `/wp-login.php` o `/administrator`. | Acceso no autorizado al panel de control. |
| **Plugins o temas "nulled" (pirateados)** | Instalar versiones de pago descargadas ilegalmente de sitios dudosos. | Casi siempre incluyen *malware* o puertas traseras (*backdoors*). |
| **Mala configuración y permisos** | Dar rol de Administrador a cualquiera, dejar archivos con permiso `777` o mostrar errores técnicos en pantalla. | Filtración de rutas internas o modificación maliciosa de archivos. |

## 3. Buenas prácticas para proteger un CMS
Para proteger un sitio se aplica el principio de **defensa en profundidad** (varias capas de protección):

1. **Actualizaciones constantes:** Mantener al día el núcleo (*core*), los plugins y las plantillas. Eliminar cualquier extensión que no se use o que haya sido abandonada por su creador.
2. **Accesos fuertes y control de roles:**
   * Usar contraseñas largas y únicas (nunca usar `admin` como nombre de usuario).
   * Aplicar el **principio de mínimo privilegio**: cada usuario solo debe tener el rol que necesita (Autor, Editor, Suscriptor, etc.).

## 4. Comparativa rápida de seguridad entre CMS populares
* **Drupal:** Reconocido por su alto nivel de seguridad nativa y auditorías estrictas; muy usado en gobiernos y bancos.
* **Joomla:** Buen control nativo de permisos (ACL), aunque depende mucho de mantener seguras sus extensiones de terceros.
* **WordPress:** Su núcleo es seguro y se actualiza rápido, pero al tener el ecosistema de plugins más grande del mundo requiere mayor disciplina en actualizaciones y *hardening*.

> **Idea clave para cerrar el tema:** La seguridad en un CMS no es un botón que se activa una sola vez; es un mantenimiento continuo basado en actualizar, limitar accesos, usar buenas prácticas y tener respaldos listos.

---

# Tema 3: Tablas y llaves foráneas

## 1. ¿Qué son las Tablas en una Base de Datos Relacional?
Una **tabla** es la estructura principal donde se almacena la información de forma ordenada, parecida a una hoja de cálculo:
* **Tabla (Entidad):** Representa un tipo de objeto o concepto (ej. `usuarios`, `articulos`, `comentarios`).
* **Filas (Registros o Tuplas):** Cada elemento individual guardado (ej. el artículo #1, el usuario "Ana").
* **Columnas (Campos o Atributos):** Las propiedades de cada elemento (ej. `id`, `titulo`, `fecha`, `correo`).

## 2. Llave Primaria vs. Llave Foránea
Para que las tablas puedan conectarse entre sí sin repetir información innecesariamente, se usan dos tipos de llaves:

* **Llave Primaria (`PRIMARY KEY` o PK):**
  * Es el identificador **único e irrepetible** de cada fila dentro de una tabla (como el número de cédula de una persona).
  * **Reglas:** No puede repetirse y no puede quedar vacía (`NOT NULL`).
* **Llave Foránea (`FOREIGN KEY` o FK):**
  * Es una columna en una **tabla hija** que hace referencia a la llave primaria de una **tabla padre**.
  * Sirve como el **"puente"** que vincula los registros de dos tablas.



## 3. Tipos de relaciones entre tablas
* **Uno a Uno (1:1):** Un registro de A se relaciona con un solo registro de B (ej. `Usuario` ↔ `Perfil`).
* **Uno a Muchos (1:N):** Un registro de A puede tener varios en B, pero cada registro de B pertenece a uno de A (ej. `Artículo` ↔ `Comentarios`, o `Cliente` ↔ `Pedidos`). *Es la más común.*
* **Muchos a Muchos (N:M):** Varios registros de A se relacionan con varios de B (ej. `Estudiantes` ↔ `Materias`). Se resuelve creando una **tabla intermedia** que guarda las llaves foráneas de ambas tablas.

## 4. Acciones al eliminar o actualizar (`ON DELETE` / `ON UPDATE`)
Cuando se intenta borrar un registro de la **tabla padre**, podemos definir cómo reaccionará la base de datos:

| Acción | Comportamiento | ¿Cuándo conviene usarla? |
| :--- | :--- | :--- |
| **`RESTRICT` / `NO ACTION`** | **Bloquea el borrado** del padre si todavía tiene registros hijos. | Datos críticos o financieros (ej. no borrar un cliente si tiene facturas). |
| **`CASCADE`** | Si se borra el padre, **borra automáticamente todos sus hijos**. | Datos dependientes que no tienen sentido solos (ej. borrar un artículo y sus comentarios). |
| **`SET NULL`** | Borra el padre y cambia la llave foránea del hijo a `NULL`. | Cuando quieres conservar el historial del hijo aunque el padre ya no exista. |

## 5. Ejemplo práctico en SQL (Contexto de un CMS / Blog)
```sql
-- 1. Tabla Padre: artículos publicados en el CMS
CREATE TABLE articulos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    titulo VARCHAR(200) NOT NULL,
    contenido TEXT NOT NULL
);

-- 2. Tabla Hija: comentarios enlazados mediante llave foránea
CREATE TABLE comentarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    articulo_id INT NOT NULL,
    autor VARCHAR(100) NOT NULL,
    texto TEXT NOT NULL,
    CONSTRAINT fk_comentario_articulo
        FOREIGN KEY (articulo_id)
        REFERENCES articulos(id)
        ON DELETE CASCADE
);
```

**¿Qué ocurre en la práctica?**
* Si intentas insertar un comentario con `articulo_id = 999` (inexistente) → **Error**: la llave foránea bloquea la inserción para proteger la integridad.
* Si ejecutas `DELETE FROM articulos WHERE id = 1;` → Gracias a `ON DELETE CASCADE`, se elimina el artículo `1` y automáticamente todos los comentarios asociados a él, sin dejar datos basura.

> **Idea clave para cerrar el tema:** Las tablas organizan los datos, pero son las llaves foráneas las que convierten tablas sueltas en una verdadera base de datos relacional confiable, coherente y libre de errores.

---

## Equipo de Jairo Arévalo, William Orellana, Cristian Berrezueta y Anthony Rodríguez
