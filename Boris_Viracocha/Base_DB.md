# Bases de datos y CMS: respaldo, seguridad y relaciones

Proyecto grupal  
Nombre: Boris Viracocha
Temas: respaldo y restauración de bases de datos, seguridad en CMS y uso de tablas con llaves foráneas.

---

## 1. Respaldo y restauración de bases de datos

Una base de datos guarda información importante, como usuarios, pedidos, productos o registros académicos. Si el servidor falla, alguien elimina datos por accidente o ocurre un ataque, esa información puede perderse. Por eso es necesario hacer respaldos.

Un **respaldo** es una copia de la base de datos que se guarda en otro lugar. La **restauración** consiste en usar esa copia para recuperar los datos cuando ocurre algún problema.

Existen dos tipos principales:

- **Respaldo lógico:** guarda los datos en forma de instrucciones SQL. Es fácil de leer, transportar y restaurar.
- **Respaldo físico:** copia directamente los archivos donde el servidor guarda la información. Suele ser más rápido con bases de datos grandes.

Antes de confiar en un respaldo, debemos comprobar que se puede restaurar correctamente. Una copia dañada o incompleta no sirve cuando realmente se necesita.

Una buena estrategia puede seguir la regla **3-2-1**:

- Tener tres copias de los datos.
- Guardarlas en dos tipos de medios diferentes.
- Mantener una copia fuera del lugar donde está el sistema.

Además, los respaldos deben estar cifrados, hacerse automáticamente y tener permisos limitados.

---

## 2. Seguridad en CMS

Un **CMS** o sistema de gestión de contenidos permite crear y administrar sitios web sin desarrollar todo desde cero. Algunos ejemplos son WordPress, Joomla y Drupal. Estos sistemas suelen incluir un panel de administración, usuarios con distintos permisos, temas y extensiones.

Los CMS son populares, pero también son objetivos frecuentes de ataques. Esto ocurre porque muchas personas usan los mismos programas y porque los plugins o temas pueden tener errores de seguridad.

Los riesgos más comunes son:

- Contraseñas débiles o reutilizadas.
- Plugins y temas desactualizados.
- Intentos repetidos de entrar al panel.
- Permisos demasiado altos para algunos usuarios.
- Uso de HTTP en lugar de HTTPS.
- Falta de respaldos.

Para proteger un CMS se recomienda:

1. Descargar el sistema, los temas y los plugins solo desde fuentes oficiales.
2. Activar HTTPS con un certificado válido.
3. Usar contraseñas largas y diferentes, además de autenticación de dos factores.
4. Crear usuarios con solo los permisos que necesitan.
5. Mantener todo actualizado y eliminar lo que ya no se usa.
6. Limitar los intentos de inicio de sesión.
7. Usar un firewall para aplicaciones web.
8. Programar respaldos y probar que puedan restaurarse.

---

## 3. Tablas y llaves foráneas

Una base de datos relacional organiza la información en tablas. Cada tabla tiene columnas, que representan los datos, y filas, que representan los registros.

Para relacionar tablas se usan claves:

- **Clave primaria:** identifica cada fila de forma única.
- **Clave foránea:** guarda el valor de una clave primaria de otra tabla.
- **Integridad referencial:** asegura que una clave foránea apunte a un registro que realmente exista.

### Tipos de relaciones

- **Uno a uno:** cada registro de una tabla está relacionado con solo uno de otra tabla.
- **Uno a muchos:** un registro puede estar relacionado con varios registros de otra tabla.
- **Muchos a muchos:** varios registros de una tabla pueden relacionarse con varios de otra. Para representar esta relación se usa una tabla intermedia.

## Fuentes consultadas

- Oracle. *MySQL 8.0 Reference Manual: Backup and Recovery*.
- Oracle. *MySQL 8.0 Reference Manual: FOREIGN KEY Constraints*.
- WordPress.org. *Hardening WordPress*.
- OWASP Foundation. *OWASP Top 10*.
- Elmasri, R. y Navathe, S. *Fundamentals of Database Systems*.
- Silberschatz, A., Korth, H. y Sudarshan, S. *Database System Concepts*.
