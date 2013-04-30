Many organizations have little resources for "extra" activities, such as create their own Open Data portals. For example, small municipalities and towns do not have the time, personel or budget to expose datasets that could be useful and relevant for the community. In order to alleviate this situation, I present a simple method to publish Open Data using Github.

##What is GitHub?

Github is a company that offers hosting for software projects, based on the [GIT](http://en.wikipedia.org/wiki/Git_(software)) version control system. The service is free for Open Source projects. In general, there is no problem for projects smaller than 1GB in size, which is more than enough to host a large amount of datasets.

##If it is for software, why usiing it for data?

For the sake of this example, data and software are the same :-) GIT provides a versioning system for files that makes it easy to add and keep track of changes in datasets. Also, GitHub provides a feature called _forks_, where other users can replicate an existing repository. This copy can be modified and it is independent of the original version. Eventually, it is possible to apply the changes to the original repository (e.g., a patch fixing a bug). Github makes this proces easy, by providing _pull requests_, i.e., it is possible to ask the owner of the original repository to accept and adopt the changes made in the fork. Since GIT is a versioning control system, any change will be recorded and can be seen in the historical logs. All of the above makes GIT a nice system to publish and keep track of Open Data.

##Ok, you convinced me, what's next?

First, it is necessary to got to http://github.com and create an account if you don't have one already. Second, it is highly recommended to download the Github cliente (only for Mac and Windows), which provides a nice GUI.

![Bajar cliente github](https://raw.github.com/alangrafu/github-open-data-portal/images/images/od_github1.png)

##Create a repository

In the client, we can create a new repository. For this example I will call it `github-open-data-portal`:

![Create new repository 1](https://raw.github.com/alangrafu/github-open-data-portal/images/images/od_github2.png)

![Create new repository 2](https://raw.github.com/alangrafu/github-open-data-portal/images/images/od_github3.png)

Inside the repository I'll create a new folder called `data`:

![Create directory data](https://raw.github.com/alangrafu/github-open-data-portal/images/images/od_github4.png)

##Add datasets

Para efectos del ejemplo, simplemente bajé datos de datos.gob.cl: el listado de cooperativas de transporte (http://datos.gob.cl/datasets/ver/3877) y listado de cooperativas de trabajo (http://datos.gob.cl/datasets/ver/3870). Tomé estos archivos y los guardé en el directorio data recién creado.

Si vamos al cliente de GitHub, veremos que ha detectado que los archivos han sido agregados

![Agregando datasets](https://raw.github.com/alangrafu/github-open-data-portal/images/images/od_github5.png)


Para subirlos, sólo necesitamos hacer un commit, es decir, se guarda el estado actual del repositorio: Los archivos ya están seleccionados por defecto y sólo debemos describir qué cambio estamos haciendo al repositorio.


![Haciendo commit](https://raw.github.com/alangrafu/github-open-data-portal/images/images/od_github6.png)


Finalmente presionamos en commit & sync, lo que subirá los cambios a GitHub

![Haciendo commit 2](https://raw.github.com/alangrafu/github-open-data-portal/images/images/od_github7.png)

##Modificando datasets

En el caso del archivo Transporte.csv, las últimas 3 líneas en realidad no sirven para nada, y queremos eliminarlas. Abrimos el archivo con un editor de texto y las eliminamos.

![Editando dataset](https://raw.github.com/alangrafu/github-open-data-portal/images/images/od_github8.png)

Después de guardar el archivo, vamos nuevamente al cliente de github, el cual ha detectado el cambio. Las líneas en rojo indica líneas que han sido eliminadas, si hay líneas en verde quiere decir que han sido agregada.

![Guardando cambios](https://raw.github.com/alangrafu/github-open-data-portal/images/images/od_github9.png)

Creamos un nuevo commit, esta vez indicando que hemos eliminado las líneas sin usar.


Cada vez que agreguemos nuevos datasets o editemos algunos existentes, debemos crear un nuevo commit y sincronizar, de manera que los cambios se vean reflejados en github. github mantendrá todo el historial de cambios realizados, los archivos agregados y eliminados, quién realizó los cambios, etc.

##Licencia

Es importante dejar en claro cómo estamos publicando los datos en términos legales. Una medida sencilla y razonable es tener un archivo LICENCIA (o LICENSE en inglés) que describa estos términos. En nuestro ejemplo, los datasets publicados por datos.gob.cl están licenciados bajo [CC-3.0-BY](http://creativecommons.org/licenses/by/3.0/cl/), por lo que agregamos esa licencia en nuestro repositorio.

#¿Cómo acceder a los datos?

Para que un tercero pueda acceder a nuestros datos, sólo es necesario proveer la URL del repositorio, en este caso https://github.com/alangrafu/github-open-data-portal/tree/master/data. Desde ahí es posible bajar cada dataset. También es posible bajar TODO el repositorio accediendo a la copia master de éste que genera github, en nuestro caso https://github.com/alangrafu/github-open-data-portal/archive/master.zip. Finalmente, cualquiera puede clonar nuestro repositorio, obteniendo así todos los datos y las versiones anteriores de estos usando el cliente provisto por GitHub.
Demo

Para simplificar el proceso de mostrar el contenido del repositorio en otros sitios, hice una pequeña aplicación que usa la API de GitHub donde se lista todos los archivos disponibles en el directorio data del repositorio a definir. Para hacer esto, es necesario copiar el siguiente código dentro de una página web:

```
<div id="datasets"></div>
  <script src="https://raw.github.com/alangrafu/github-open-data-portal/master/app/js/jquery.min.js"></script>
  <script src='https://raw.github.com/alangrafu/github-open-data-portal/master/app/js/main.js'></script>
  <script>
  GDP.config.userName = 'alangrafu'; //Nombre del usuario
  GDP.config.projectName = 'github-open-data-portal'; //nombre del repositorio
  GDP.render("#datasets");
</script>
```
##Demo
Un ejemplo del script en acción puede ser visto en [http://graves.cl/example-github-opendata](http://graves.cl/example-github-opendata)

##En resumen

Cada vez se hace más fácil publicar datos en la Web. Utilizando este método es posible publicar datos en 10 minutos o menos. Los pasos a seguir serían:

* Crear cuenta en github y bajar cliente
* Crear repositorio (o hacer un fork al de ejempo github-open-data-portal)
* Agregar todos los datasets que se quiera en directorio data
* Opcionalmente, usar el sistema de listado disponible en el ejemplo para listar los archivos disponibles en otras páginas web