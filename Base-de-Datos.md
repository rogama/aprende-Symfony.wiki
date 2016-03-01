Deberemos asegurarnos de tener nuestro MySQL configurado correctamente, para ello abriremos nuestro **my.cnf**, como nota si no tenemos ese ficher los instaladores tipo Xampp suelen tener otro llamado **my.ini**

y añadiremos las siguientes lineas en el apartado [mysqld]

    [mysqld]
    collation-server = utf8_general_ci
    character-set-server = utf8

Y reiniciaremos nuestro MySql
Ahora nos moveremos hasta nuestros fichero update y editaremos alli nuestra conexion a la maquina, para despues teclear

`php app/console doctrine:database:create`

Y crear nuestra BBDD