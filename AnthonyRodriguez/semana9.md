# Investigación: respaldo de bases de datos, seguridad en CMS y llaves foráneas

**Integrantes:** · Jairo Arévalo, Christian Berrezueta, Willian Orellana, Anthony Rodríguez

---

## 1. Respaldo y restauración de bases de datos

Un respaldo (backup) es una copia de la base de datos guardada en otro lugar, para poder recuperarla si algo sale mal: un disco que se daña, un `DELETE` ejecutado sin `WHERE`, un ataque de ransomware o una actualización del CMS que rompe el sitio. Restaurar es el proceso inverso: tomar esa copia y devolver la base al estado en que estaba cuando se hizo el respaldo. Hay tres tipos principales. El **completo** copia todo; es el más pesado, pero el más simple de restaurar. El **incremental** guarda solo lo que cambió desde el último respaldo de cualquier tipo; ocupa poco, pero para restaurar se necesita toda la cadena de respaldos. El **diferencial** guarda lo que cambió desde el último respaldo completo y es un punto medio entre los dos. Una regla muy usada es la **3-2-1**: tres copias, en dos medios distintos, y una de ellas fuera del lugar físico.

En MySQL/MariaDB, que es lo que usamos con XAMPP, se puede respaldar desde phpMyAdmin (Exportar e Importar) o por consola con `mysqldump`:

```bash
# Respaldar
mysqldump -u root -p mi_base > respaldo.sql

# Restaurar (en una base ya creada)
mysql -u root -p mi_base < respaldo.sql
```

Lo que más me quedó es que un respaldo que nunca se ha probado no garantiza nada: hay que restaurarlo de vez en cuando en otro lugar para comprobar que sirve, y automatizarlo para no depender de acordarse.

## 2. Seguridad en CMS

Los CMS como WordPress, Joomla o Drupal son blanco frecuente de ataques precisamente porque son muy usados: si un atacante encuentra una falla en un plugin popular, puede probarla de forma automática en miles de sitios. La mayoría de los problemas no vienen del núcleo del CMS, sino de plugins y temas desactualizados o descargados de sitios no oficiales (versiones "nulled"), de contraseñas débiles en el panel de administración y de configuraciones que se dejan por defecto, como el usuario `admin` o la ruta `/wp-admin` o `/administrator` sin ninguna protección. Los ataques más comunes son la fuerza bruta contra el login, la inyección SQL, el XSS (meter scripts que se ejecutan en el navegador de otros usuarios) y la subida de archivos maliciosos.

Las buenas prácticas que encontré son: mantener actualizados el núcleo, los plugins y los temas; eliminar lo que no se usa; usar contraseñas fuertes y verificación en dos pasos; limitar los intentos de inicio de sesión; usar HTTPS; aplicar el principio de mínimo privilegio (no todos los usuarios necesitan ser administradores, y el usuario de base de datos del CMS solo debe tener permisos sobre su propia base); proteger archivos de configuración como `wp-config.php` o `configuration.php`; y tener respaldos, que conecta directamente con el tema 1: si el sitio es atacado, el respaldo es la forma de volver atrás.

## 3. Tablas y llaves foráneas

En una base de datos relacional, la información se organiza en **tablas**: cada fila es un registro y cada columna es un atributo. Cada tabla tiene una **llave primaria** (PK), un campo que identifica cada fila de forma única, como un `id`. Una **llave foránea** (FK) es una columna de una tabla que apunta a la llave primaria de otra tabla, y así se crea la relación entre ambas. Por ejemplo, en una tabla `matriculas`, la columna `estudiante_id` apunta al `id` de la tabla `estudiantes`. Esto sirve para dos cosas: evita repetir datos (no hay que escribir el nombre del estudiante en cada matrícula) y garantiza la **integridad referencial**, porque la base de datos no deja registrar una matrícula de un estudiante que no existe.

```sql
CREATE TABLE estudiantes (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(100) NOT NULL
);

CREATE TABLE matriculas (
  id INT AUTO_INCREMENT PRIMARY KEY,
  estudiante_id INT NOT NULL,
  materia VARCHAR(100) NOT NULL,
  FOREIGN KEY (estudiante_id) REFERENCES estudiantes(id)
    ON DELETE CASCADE
);
```

Con `ON DELETE` se decide qué pasa si se borra el registro "padre": `RESTRICT` no deja borrarlo mientras tenga registros relacionados, `CASCADE` borra también sus registros relacionados, y `SET NULL` deja la columna vacía. En MySQL, las llaves foráneas solo funcionan con el motor InnoDB. Algo que me llamó la atención es que WordPress relaciona tablas como `wp_posts` y `wp_users`, pero no declara llaves foráneas en la base de datos: esas relaciones las controla su código PHP.
