
# Bases de Datos y Seguridad en CMS

## 1. Respaldo y Restauración de Bases de Datos

El respaldo de una base de datos consiste en guardar una copia de su información para recuperarla en caso de pérdida, daño o eliminación accidental. La restauración permite recuperar los datos mediante una copia previamente almacenada.

### Tipos de respaldo

| Tipo | Descripción |
|---|---|
| Completo | Copia toda la información seleccionada de la base de datos. |
| Incremental | Guarda los cambios realizados desde el último respaldo. |
| Diferencial | Guarda los cambios realizados desde el último respaldo completo. |

### Regla 3-2-1

Esta regla establece tres recomendaciones para almacenar respaldos:

- Mantener tres copias de la información.
- Utilizar dos medios de almacenamiento diferentes.
- Guardar una copia en una ubicación externa.

También es necesario realizar pruebas de restauración para comprobar que los archivos se encuentren en buen estado.

### Recomendaciones

- Programar copias de seguridad periódicas.
- Guardar los respaldos en ubicaciones diferentes.
- Limitar el acceso a los archivos.
- Verificar que la información pueda recuperarse.

---

## 2. Seguridad en Sistemas de Gestión de Contenidos (CMS)

Un CMS es un sistema que permite crear y administrar el contenido de un sitio web. Entre los más utilizados se encuentran WordPress, Joomla y Drupal.

### Amenazas comunes

| Amenaza | Descripción |
|---|---|
| Inyección SQL | Introducción de instrucciones maliciosas para manipular una base de datos. |
| XSS | Inserción de scripts que pueden ejecutarse en el navegador de otros usuarios. |
| Fuerza bruta | Intentos repetidos de descubrir contraseñas mediante programas automatizados. |
| Componentes desactualizados | Uso de versiones antiguas que pueden contener vulnerabilidades. |

### Medidas de seguridad

- **Actualizaciones:** mantener actualizado el CMS, sus temas y plugins.
- **Control de permisos:** asignar a cada usuario los permisos correspondientes a su función.
- **Contraseñas seguras:** utilizar contraseñas difíciles de adivinar.
- **Autenticación de dos factores:** solicitar una segunda verificación al iniciar sesión.
- **HTTPS:** proteger la información transmitida entre el navegador y el servidor mediante cifrado TLS.
- **Firewall de aplicaciones web (WAF):** filtrar solicitudes que puedan representar una amenaza para el sitio.

---

## 3. Tablas y Llaves Foráneas

Las bases de datos relacionales organizan la información mediante tablas que pueden relacionarse entre sí.

### 3.1. Estructura de una tabla

Una tabla está formada por:

- **Columnas:** representan los campos o atributos de la información.
- **Filas:** contienen los registros almacenados.

Ejemplo de una tabla de clientes:

| id_cliente | nombre | ciudad |
|---|---|---|
| 1 | Ana | Cuenca |
| 2 | Luis | Quito |
| 3 | María | Loja |

### 3.2. Llave primaria (PK)

Es el campo que identifica de manera única cada registro de una tabla.

Sus características son:
- No admite valores nulos.
- No permite valores duplicados.
- Puede estar formada por una o varias columnas.

### 3.3. Llave foránea (FK)

Es un campo que referencia la llave primaria de otra tabla. Se utiliza para establecer relaciones entre los registros y mantener la integridad de la información.

### 3.4. Ejemplo SQL

```sql
CREATE TABLE Clientes (
    id_cliente INT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL
);

CREATE TABLE Pedidos (
    id_pedido INT PRIMARY KEY,
    fecha DATE NOT NULL,
    id_cliente INT,
    FOREIGN KEY (id_cliente)
    REFERENCES Clientes(id_cliente)
);
```

En este ejemplo, la tabla `Clientes` almacena los datos de los clientes y la tabla `Pedidos` registra sus pedidos. El campo `id_cliente` de Pedidos funciona como llave foránea y referencia al cliente correspondiente.

### 3.5. Integridad referencial

Es una propiedad que mantiene la coherencia entre las tablas relacionadas. Evita que una llave foránea haga referencia a un registro que no existe en la tabla principal.

### 3.6. Tipos de relaciones

| Relación | Descripción | Ejemplo |
|---|---|---|
| Uno a uno (1:1) | Un registro se relaciona con un único registro de otra tabla. | Persona y pasaporte. |
| Uno a muchos (1:N) | Un registro puede relacionarse con varios registros de otra tabla. | Cliente y pedidos. |
| Muchos a muchos (N:M) | Varios registros pueden relacionarse con varios registros de otra tabla. | Estudiantes y cursos. |

Para representar una relación muchos a muchos se utiliza una tabla intermedia que contiene las llaves foráneas de las dos tablas relacionadas.

### 3.7. Acciones referenciales

| Acción | Función |
|---|---|
| ON DELETE CASCADE | Elimina los registros relacionados cuando se elimina el registro principal. |
| ON DELETE SET NULL | Establece en NULL la llave foránea de los registros relacionados. |
| ON DELETE RESTRICT | Impide eliminar el registro principal si existen registros relacionados. |
| ON UPDATE CASCADE | Actualiza las referencias cuando cambia el valor de la clave relacionada. |

---

## 4. Relación entre los temas

Los tres temas forman parte de la administración de bases de datos y sistemas web. Los respaldos permiten recuperar información, las medidas de seguridad protegen los sitios web y las llaves foráneas permiten mantener relaciones consistentes entre los datos.

---

## 5. Bibliografía

1. CISA. *Data Backup Options*.  
   https://www.cisa.gov/sites/default/files/publications/data_backup_options.pdf

2. PostgreSQL. *Backup and Restore*.  
   https://www.postgresql.org/docs/current/backup.html

3. PostgreSQL. *Constraints*.  
   https://www.postgresql.org/docs/current/ddl-constraints.html

4. WordPress Developer Resources. *Hardening WordPress*.  
   https://developer.wordpress.org/advanced-administration/security/hardening/

5. OWASP. *SQL Injection Prevention Cheat Sheet*.  
   https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html

6. OWASP. *Cross Site Scripting Prevention Cheat Sheet*.  
   https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
