Welcome to the GiftsList wiki!

## Introducción

Se deberá construir una aplicación web responsive con Java 17+, Spring Boot 3+, Vaadin24+ y MariaDB/MySQL o cualquier otra base de datos relacional. La aplicación web permitirá elaborar y gestionar listas de regalos para facilitar las compras de cara a citas claves como Navidades, Reyes, etc.

Como desarrollador tengo que proporcionar una aplicación web con las siguientes características:

* Registro de usuarios: Los usuarios podrán darse de alta registrando su nombre, correo electrónico y contraseña. El registro se hará en dos pasos, de modo que el usuario tendrá que confirmar el registro a través de un enlace que recibirá mediante su correo electrónico.
* Inicio y cierre seguro de la sesión. Se utilizarán las credenciales establecidas en la creación del usuario.
* Mantenimiento de allegados: Alta, modificación y consulta de las personas allegadas (nombre/apodo de los familiares o amigos a los que en algún momento se les regala algo). Estas personas no son usuarios de la aplicación.
* Mis listas: Se mostrará una pantalla resumen con las listas de regalos creadas donde, para cada una de ellas, se mostrará el coste total (sumatorio de todos los precios de los regalos) y un estado global (CERRADA, si se han comprado ya todos los regalos para las personas incluidas; PENDIENTE, si hay al menos una persona de la lista que no tiene aún comprado el regalo)
* Edición de listas de regalos: El sistema permitirá editar las listas de regalos, las cuales vendrán determinadas por un nombre descriptivo (por ejemplo, Reyes 2024), el conjunto de personas de entre los allegados a las que se desea regalar algo y el/los regalo(s) asignado(s) a cada persona. Cada regalo vendrá determinado por un nombre, un estado (POR_COMPRAR; PENDIENTE_DE_RECIBIR; RECIBIDO) y, opcionalmente, su precio y una URL a una web externa.

### Herramientas utilizadas

* IDE: IntelliJ Idea Community Edition.
* BD: MySQL, xampp.
* Despliegue: AWS.

