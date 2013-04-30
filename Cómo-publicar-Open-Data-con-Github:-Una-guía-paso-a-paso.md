Muchas organizaciones tienen pocos recursos para actividades "extra", tales como crear sus propios portales de OpenData. Por ejemplo, municipalidades pequeñas no tienen necesariamente el tiempo, personal o presupuesto para publicar datos que pueden ser relevantes para su comunidad. Para alivianar esta situación, les presento un método sencillo para publicar datos abiertos usando Github.

##¿Qué es GitHub?

Github es una empresa que ofrece hosting de repositorios de software, basados en el Sistema de Control de Versiones GIT. El servicio es gratuito para proyectos Open Source. En general no hay problemas para repositorios menores de 1 GB, lo que es más que suficiente para alojar una gran cantidad de datos.

##Si es para software, ¿por qué usarlo para datos?

Bueno, porque en realidad datos y software son lo mismo para este caso :-) GIT provee un sistema de versionamiento de archivos, por lo que se hace fácil hacer cambios a los datos. Asimismo, GitHub permite hacer forks, es decir, crear réplicas copias de un repositorio ya existente. Esta copia puede ser modificada a gusto y es independiente de la versión original. Eventualmente se puede aplicar los cambios realizados en la copia al repositorio original (por ejemplo, cuando se escribe un parche). GitHub facilita este proceso al permitir hacer pull requests, es decir, pedir al dueño del repositorio original que acepte los cambios hechos en la réplica. Como GIT es un sistema de control de versiones, cualquier cambio en los archivos queda marcado y es muy fácil ver el historial de estos. Todo lo anterior hace de git un sistema ideal para publicar y mantener datos abiertos.

##Ok, me convenciste, ¿Qué tengo que hacer ahora?

Lo primero es ir a http://github.com y crear una cuenta, si es que no tienes una ya. Segundo, es altamente recomendable bajar el cliente para tener una GUI amigable (sólo para Mac y Windows).
![Bajar cliente github](https://raw.github.com/alangrafu/github-open-data-portal/images/images/od_github1.png)
##Crear un repositorio

En el cliente de github, creamos un nuevo repositorio. Al mío lo llamaré github-open-data-portal:

![Crear nuevo repositorio 1](https://raw.github.com/alangrafu/github-open-data-portal/images/images/od_github2.png)

![Crear nuevo repositorio 2](https://raw.github.com/alangrafu/github-open-data-portal/images/images/od_github3.png)



Dentro del repositorio, crearé un directorio llamado data:

![Crear directorio data](https://raw.github.com/alangrafu/github-open-data-portal/images/images/od_github4.png)

##Agregar datasets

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

<div id="datasets"></div>
  <script src="https://raw.github.com/alangrafu/github-open-data-portal/master/app/js/jquery.min.js"></script>
  <script src='https://raw.github.com/alangrafu/github-open-data-portal/master/app/js/main.js'></script>
  <script>
  GDP.config.userName = 'alangrafu'; //Nombre del usuario
  GDP.config.projectName = 'github-open-data-portal'; //nombre del repositorio
  GDP.render("#datasets");
</script>

##En resumen

Cada vez se hace más fácil publicar datos en la Web. Utilizando este método es posible publicar datos en 10 minutos o menos. Los pasos a seguir serían:

* Crear cuenta en github y bajar cliente
* Crear repositorio (o hacer un fork al de ejempo github-open-data-portal)
* Agregar todos los datasets que se quiera en directorio data
* Opcionalmente, usar el sistema de listado disponible en el ejemplo para listar los archivos disponibles en otras páginas web