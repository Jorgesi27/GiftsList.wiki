Welcome to the GiftsList wiki!


# Introduction
A responsive web application must be developed using Java 17+, Spring Boot 3+, Vaadin 24+, and MariaDB/MySQL or any other relational database. The web app will allow users to create and manage gift lists to simplify shopping for key events such as Christmas, Epiphany, etc.

As a developer, I am responsible for delivering a web application with the following features:

* User registration: Users can sign up by providing their name, email, and password. The registration process includes two steps, requiring email confirmation via a link sent to the user’s inbox.

* Secure login and logout: Authentication will be based on the credentials created during user registration.

* Management of contacts: Users can add, edit, and view people close to them (family or friends they might give gifts to). These contacts are not users of the application.

* My Lists: A summary screen will display the created gift lists, showing the total cost (sum of all gift prices) and a global status:

* CLOSED: All gifts for the people on the list have been purchased.

* PENDING: At least one person on the list still doesn't have a purchased gift.

* Gift list editing: The system will allow users to edit gift lists. Each list will have a descriptive name (e.g., "Epiphany 2024"), a group of selected contacts, and one or more gifts assigned to each person. Each gift will include a name, a status (TO_BUY, PENDING_DELIVERY, RECEIVED), and optionally, a price and a URL to an external website.

### ## Tools Used
IDE: IntelliJ IDEA Community Edition

Database: MySQL (via XAMPP)

Deployment: AWS


--------------------------------------------------------------------------------------------------------------------------------------------------------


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

