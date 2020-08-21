# Documentación Proyecto 0
Por Juan Sebastián Espitia Acero

## API
Para desarrollar el API RESTful que expone el backend del proyecto se desarrolló un proyecto de Django que implementa la librería Django Rest Framework. Este API cuenta con un modelo para los eventos, y para los usuarios se utiliza el modelo predeterminado de Django. En cuanto a las vistas, se creó una vista de tipo Función para crear un usuario y una serie de vistas basadas en el modelo del Evento. 

El servidor de backend ofrece la url /api para acceder a los endpoints del REST. Para ver el detalle de las peticiones que puede realizar en este API, consulte la siguiente url: [https://documenter.getpostman.com/view/12430484/T1LTf4sA?version=latest](https://documenter.getpostman.com/view/12430484/T1LTf4sA?version=latest).


Este servidor se ejecuta sobre la máquina virtual alojada para el curso de Desarrollo de Soluciones Cloud (con la dirección ip 172.24.98.89) y se sirve sobre el puerto 8080 ejecutando el comando `python manage.py runserver 0.0.0.0:8080`.

## Base de datos
En este caso, se modificó la base de datos que utiliza Django por defecto para evitar la generación de archivos locales .db de SQLite. Se utilizó PostgreSQL en su lugar para poder visualizar los datos con mayor facilidad haciendo uso de psql o pgAdmin. La base de datos creada tiene el nombre Proyecto0Cloud y está instalada también en un servidor dentro de la máquina virtual del curso en el puerto por defecto 5432.

## Frontend
La aplicación web de eventos para la empresa ABC se realizó en el framework React.js y se ejecuta en un servidor de Node.js. Este servidor expone un Router para manejar diferentes rutas de URL con las páginas de Registro, inicio de sesión, y las relacionadas a visualizar un listado de eventos, el detalle de uno, además de crear o editar un evento. En cada uno de estos componentes se establece una conexión con el API REST haciendo uso de Axios para realizar todas las peticiones HTTP necesarias.

Este servidor se ejecuta sobre la máquina virtual alojada para el curso de Desarrollo de Soluciones Cloud (con la dirección ip 172.24.98.89) y se sirve sobre el puerto 3000 ejecutando el comando `npm start`.

## Acceso a la aplicación
El día 20 de Agosto de 2020 a las 6:43 PM se activaron los servidores de Django y React que alojan la aplicación web haciendo uso de nohup y pm2 respectivamente. Para interactuar con la aplicación puede ingresar a la dirección [http://172.24.98.89:3000/](http://172.24.98.89:3000/login). 

En cuanto a la interacción con el API REST, recuerde que puede seguir las instrucciones del enlace que contiene la documentación de Postman.

**Nota importante:** Dado que esta máquina virtual hace parte de una intranet que no es accesible desde internet, para poder interactuar con la aplicación o con el API deberá establecer una configuración de un proxy que intermedie el tráfico. El proxy que se utilizará tiene la dirección connect.virtual.uniandes.edu.co y escucha en el puerto 443.