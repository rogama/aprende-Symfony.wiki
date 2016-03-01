Lo primero que necesitamos es tener CURL instalado, como nosotros trabajamos en Windows, os dejo un Tutorial para hacerlo en este SO:
[http://www.rogamainformatica.es/2015/11/instalar-curl-en-windows.html](http://www.rogamainformatica.es/2015/11/instalar-curl-en-windows.html)

El Siguiente paso sera instalar symfony en nuestro directorio de proyectos:
Para ello nos moveremos en la consola hasta el directorio deseado, en nuestro caso:

`cd  C:\\xampp\htdocs\aprende-symfony`

Y ejecutaremos:

`**php -r "file_put_contents('symfony', file_get_contents('http://symfony.com/installer'));"**`

Lo cual nos creara un fichero Symfony en ese directorio, y ejecutaremos

`**php symfony**`

para probarlo, esto nos data unos pequeños tips, para crear nuevos proyectos.
Ejecutaremos

` php symfony self-update` para segurarnos de tener la última versión