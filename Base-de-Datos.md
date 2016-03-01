Deberemos asegurarnos de tener nuestro MySQL configurado correctamente, para ello abriremos nuestro **my.cnf**, como nota si no tenemos ese ficher los instaladores tipo Xampp suelen tener otro llamado **my.ini**

y añadiremos las siguientes lineas en el apartado [mysqld]

    [mysqld]
    collation-server = utf8_general_ci
    character-set-server = utf8