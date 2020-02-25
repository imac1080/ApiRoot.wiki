# **Introducción al projecto**
- Buscamos crear una serie de medios para conseguir una mayor eficiencia haciendo un menor esfuerzo por parte de los trabajadores de la empresa de Intercruises.
- El objetivo es centralizar todos los datos de los trabajadores en una base de datos que estara controlada por uno o varios administradores, para ello usaremos una aplicación desktop, un servidor y una API.
- Se controlara esto mediante un sistema de usuarios y privilegios otorgados dependiendo de la función que tengan en la empresa.
# **Backlog**

### **Usuarios**
- Crear calendari.
- Crear enllaç a dia.
- Detallar el dia.
- Crear interficie de login.
- Crear base de dades mongo amb els login.
- Autenticació de login.
- Ver datos del usuario.

### **Desktop - Administrador**
- Crear interfaz gráfica login y que acceda a la página principal al logarse. → Login
- Que valide los datos introducidos con el servidor. → Validación
- Crear interfaz gráfica con Menutab (Usuarios, eventos) → Página principal
- Crear internal frames para  cada una de los secciones dentro del Menutab Usuarios: Crear usuarios, listar usuarios, modificar usuarios, eliminar usuarios, etc...
- Crear internal frames para cada una de las secciones dentro del Menutab Eventos: Crear evento, listar eventos, modificar eventos, eliminar eventos, etc...
- Buscar documentación sobre como compartir la ubicación en tiempo real.
- Crear calendario para los eventos.


### **Servidor WEB (nodejs)**
- Creación proyecto nodejs local.
- Creacion cuenta heroku (https://signup.heroku.com/dc).
- Descargar heroku (https://devcenter.heroku.com/articles/getting-started-with-nodejs#set-up).
- Subir proyecto local a heroku y probar que funcione.

# **Diagrama de desplegamiento de sistema**
![image](https://i.imgur.com/0Bfmbln.png)
# **Repositorios Github**
https://github.com/imac1080/AppCordovaRoot

https://github.com/imac1080/ApiRoot

https://github.com/imac1080/JavaAppAdminRooot

# **Mongodb example database**
Usuario:
![image](https://i.gyazo.com/c82da75a8b35339aaf92414c97545e59.png)
Evento:
![image](https://i.gyazo.com/9ce26c128987ef96c8a377d4c9ecfb8e.png)

# **Wireframes**
![image](https://i.imgur.com/usc95zf.jpg)
![image](https://i.imgur.com/Aq4Cgkw.jpg)
![image](https://i.imgur.com/rgjGbLd.jpg)
