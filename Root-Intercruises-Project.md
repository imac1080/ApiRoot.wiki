# **Introducción al projecto**
- Buscamos crear una serie de medios para conseguir una mayor eficiencia haciendo un menor esfuerzo por parte de los trabajadores de la empresa de Intercruises.
- El objetivo es centralizar todos los datos de los trabajadores en una base de datos que estara controlada por uno o varios administradores, para ello usaremos una aplicación desktop, un servidor y una API.
- Se controlara esto mediante un sistema de usuarios y privilegios otorgados dependiendo de la función que tengan en la empresa.
# **Backlog**

### **Usuarios - App móvil**
- Crear view calendari. 6h
- Crear enllaç a dia. 1h
- Detallar el dia. 5h
- Crear interficie de login. 4h
- Crear base de dades mongo amb els login. 8h
- Autenticació de login. 4h
- Configuracion del usuario. 4h

### **Desktop - Administrador**
- Crear interfaz gráfica login (nombre de usuario y contraseña) y que acceda a la página principal al logarse. En caso  de login incorrecto, siempre saldra que el login es erroneo sin especificar si es la contraseña o el usuario para evitar posibles hackeos. → Login - 3h
- Que valide los datos introducidos con el servidor y buscar informacion de como hacerlo. → Validación - 3h
- Crear interfaz gráfica con Menutab (Usuarios, eventos) → Página principal - 2h
- Crear panels para  cada una de los secciones dentro del Menutab Usuarios sin diseño interno. - 1h

**Crear usuarios**: Panel para introducir la informacion del nuevo empleado. Nombre, apellidos, e-mail, telf., direccion, empleo, idiomas. - 3h

**Listar Usuarios**: Lista con todos los usuarios y con sus diferentes estados dependendiendo si estan trabajando o no. - 1h

**Modificar usuarios**: Panel similar al de creacion de usuarios pero para modificar los datos. - 1h

**Elminiar usuarios**: Icono al lado del usuario para borrar a este (este icono se vera al listar usuarios y pedira confirmacion para realizar la accion). - 2h

-  Cuando le das a listar usuarios, aparezca una lista con el nombre de todos los trabajadores (crear booleano al lado para saber si ese trabajador esta trabajando o no). - 4h
- Crear panels para cada una de las secciones dentro del Menutab Eventos. - 2h

 **Crear evento**: Panel en el que podras poner la informacion de un evento y crearlo, en este tendras que poner el dia, la hora, la cantidad de gente que manejaran, el tipo de servicio, el idioma de los visitantes y la duracion aproximada de la tarea. - 4h

 **Listar eventos**: Sera un calendario en el cual el administrador tendra que clicar un dia para ver los eventos de ese dia. - 5h

 **Boton modificar eventos**: Cuando el administrador seleccione un dia apareceran los eventos, al clickar un evento en particular aparecera los datos del evento y abajo un boton de modificacion. - 1h

 **Modificar eventos**: Aparecera un panel similar al de creacion de eventos para modificar estos. Ademas habran 2 botones, uno para guardar las modificaciones y otro para cancelar los cambios. - 1h

 **Eliminar eventos**: Al ver los eventos cuando clicke un dia del calendario, aparecera un icono para borrar el evento al lado de cada uno de estos. - 2h

- Buscar documentación sobre como compartir la ubicación en tiempo real. - 3h
- Crear calendario para los eventos. - 8h

### **Servidor WEB - Nodejs**
- Creación proyecto nodejs local. - 1h
- Creacion cuenta heroku (https://signup.heroku.com/dc). - 1h
- Descargar heroku (https://devcenter.heroku.com/articles/getting-started-with-nodejs#set-up). - 1h
- Subir proyecto local a heroku y probar que funcione. - 1h

# **Diagrama de desplegamiento de sistema**
![image](https://i.imgur.com/0Bfmbln.png)
# **Repositorios Github**
https://github.com/imac1080/AppCordovaRoot

https://github.com/imac1080/ApiRoot

https://github.com/imac1080/JavaAppAdminRooot

# **Mongodb example database**
![image](https://i.gyazo.com/a507661e9b47dc751425814bf0d63ff8.png)

# **Wireframes**
![image](https://i.imgur.com/usc95zf.jpg)
![image](https://i.imgur.com/Aq4Cgkw.jpg)
![image](https://i.imgur.com/rgjGbLd.jpg)

# **API**
![api](https://i.imgur.com/kSgExUe.png)

# **Backlog Sprint #1**

### **Usuarios - App móvil -  Daniel Vaquer**
- Crear interfaz de login. 4h
- Crear view calendar. 6h
- Crear enllaç a dia. 1h
- Detallar el dia. 5h

### **Usuarios - App móvil - Sergio Pujol**
- Crear interfaz gráfica login (nombre de usuario y contraseña) y que acceda a la página principal al logarse. En caso de login incorrecto, siempre saldrá que el login es erróneo sin especificar si es la contraseña o el usuario para evitar posibles hackeos. → Login - 3h
- Que valide los datos introducidos con el servidor y buscar informacion de como hacerlo. → Validación - 3h
- Crear interfaz gráfica con Menutab (Usuarios, eventos) → Página principal - 2h
- Crear panels para cada una de los secciones dentro del Menutab Usuarios sin diseño interno. - 1h
- Crear usuarios: Panel para introducir la información del nuevo empleado. Nombre, apellidos, email, teléfono, dirección, empleo, idiomas. - 3h
- Listar Usuarios: Lista con todos los usuarios y con sus diferentes estados dependendiendo si están trabajando o no. - 2h
Modificar usuarios: Panel similar al de creación de usuarios pero para modificar los datos. - 2h
 
### **Servidor WEB - Nodejs - Javier Linde**
- Creación proyecto nodejs local. - 1h
- Creacion cuenta heroku (https://signup.heroku.com/dc). - 1h
-  Descargar heroku (https://devcenter.heroku.com/articles/getting-started-with-nodejs#set-up). - 1h
- Subir proyecto local a heroku y probar que funcione. - 1h
- Base de datos mongo. - 2h

