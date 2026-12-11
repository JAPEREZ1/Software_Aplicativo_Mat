Guía Técnica: Bases de Datos y Seguridad en CMS
Este documento resume los conceptos fundamentales sobre la gestión, integridad y seguridad de datos, así como la protección de sistemas de gestión de contenidos (CMS).
---
1. Resguardo y Restauración de Bases de Datos (Backup & Restore)
El resguardo (backup) y la restauración (restore) son procesos críticos para garantizar la continuidad del negocio y prevenir la pérdida de información ante fallos de hardware, errores humanos o ciberataques.
Tipos de Resguardo
Resguardo Completo (Full Backup): Copia la totalidad de la base de datos. Es el más seguro y rápido de restaurar, pero consume más espacio y tiempo de ejecución.
Resguardo Incremental: Guarda únicamente los datos que han cambiado desde el último respaldo (ya sea completo o incremental). Ahorra espacio, pero la restauración es más lenta porque requiere aplicar toda la cadena de copias.
Resguardo Diferencial: Copia todos los cambios realizados desde el último resguardo completo. Ofrece un equilibrio entre velocidad de copia y tiempo de restauración.
Buenas Prácticas (Regla 3-2-1)
Mantener 3 copias de los datos.
Almacenarlas en 2 tipos de medios diferentes.
Guardar 1 copia fuera de las instalaciones (en la nube o ubicación remota).
Pruebas periódicas: Un respaldo no sirve si no se verifica periódicamente que puede restaurarse con éxito.
---
2. Seguridad en CMS (Content Management Systems)
Los CMS (como WordPress, Joomla o Drupal) son objetivos frecuentes de ataques debido a su popularidad y al uso de componentes de terceros.
Vectores de Ataque Comunes
Inyección SQL (SQLi): Inserción de código malicioso en formularios para manipular la base de datos.
Cross-Site Scripting (XSS): Inyección de scripts maliciosos en páginas vistas por otros usuarios.
Fuerza Bruta: Intentos automatizados para adivinar contraseñas de administradores.
Medidas de Protección Esenciales
Actualizaciones constantes: Mantener el núcleo del CMS, los temas y los plugins siempre actualizados para cerrar brechas de seguridad conocidas.
Principio de menor privilegio: Asignar a cada usuario únicamente los permisos estrictamente necesarios para su rol.
Autenticación robusta: Implementar contraseñas complejas y activar la autenticación de dos factores (2FA).
Uso de HTTPS (Certificados SSL/TLS): Cifrar la comunicación entre el navegador del usuario y el servidor.
Firewall de Aplicaciones Web (WAF): Filtrar y bloquear tráfico malicioso antes de que llegue al CMS.
---
3. Tablas y Llaves Foráneas (Bases de Datos Relacionales)
En el modelo relacional, la información se organiza de manera estructurada para evitar la duplicidad y mantener la coherencia.
Tablas
Una tabla es la estructura básica de almacenamiento compuesta por:
Columnas (Campos/Atributos): Definen el tipo de dato que se almacenará (ej. `nombre`, `fecha_nacimiento`, `precio`).
Filas (Registros/Tuplas): Representan cada instancia individual de datos dentro de la tabla.
Llave Primaria (Primary Key - PK): Es una columna (o conjunto de columnas) que identifica de forma única a cada fila de la tabla. No puede contener valores nulos (`NULL`) ni duplicados.
Llaves Foráneas (Foreign Keys - FK)
Una llave foránea es un campo en una tabla que apunta a la llave primaria de otra tabla. Su función principal es establecer y reforzar un vínculo entre los datos de ambas tablas.
Integridad Referencial: Garantiza que las relaciones entre tablas se mantengan consistentes. Por ejemplo, impide que se cree un pedido asociado a un cliente que no existe en la tabla de clientes.
Acciones en cascada: Permiten definir qué ocurre cuando se modifica o elimina un registro padre (ej. `ON DELETE CASCADE` elimina automáticamente los registros hijos asociados).
```sql
-- Ejemplo básico de relación entre tablas
CREATE TABLE Clientes (
    id_cliente INT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL
);

CREATE TABLE Pedidos (
    id_pedido INT PRIMARY KEY,
    fecha DATE NOT NULL,
    id_cliente INT,
    FOREIGN KEY (id_cliente) REFERENCES Clientes(id_cliente)
);
```