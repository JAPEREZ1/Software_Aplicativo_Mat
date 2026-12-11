# Lo que entendí sobre Bases de Datos y CMS

## 1. Resguardo y restauración de bases de datos
Lo que entendí del primer tema es que los datos son lo más importante de cualquier sistema y pueden perderse por un fallo técnico, un error humano o un ataque, así que hacer respaldos es clave para poder volver a un estado seguro. Aprendí que existen respaldos completos, diferenciales e incrementales, cada uno con sus ventajas según el espacio que ocupan y el tiempo que tardan en restaurarse, pero lo más importante es aplicar buenas prácticas como la regla 3-2-1 y probar las restauraciones periódicamente, porque una copia que no se puede restaurar no sirve de nada.

## 2. Seguridad en CMS
Sobre la seguridad en los CMS como WordPress o Joomla, comprendí que aunque nos facilitan mucho crear páginas web sin programar desde cero, al ser tan usados también son un blanco constante para ataques. La mayoría de los problemas entran por plugins desactualizados, contraseñas débiles o falta de cifrado, por lo que protegerlos es una tarea continua que implica mantener todo actualizado, usar HTTPS, activar la verificación en dos pasos y dar a cada usuario solo los permisos estrictamente necesarios.

## 3. Tablas y llaves foráneas
Finalmente, en el tema de tablas y llaves foráneas entendí cómo se organiza y conecta la información dentro de una base de datos relacional para no repetir datos innecesariamente. Mientras la llave primaria identifica de forma única cada registro en una tabla, la llave foránea la enlaza con otra tabla asegurando la integridad referencial, es decir, evitando que queden registros huérfanos o referencias a datos que no existen, ya sea en relaciones uno a uno, uno a muchos o muchos a muchos.