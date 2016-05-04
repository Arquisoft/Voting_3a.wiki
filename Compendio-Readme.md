## Censuses3A

Censuses es un subsistema que permite cargar los datos de un determinado censo electoral contenidos en ficheros con extension XSLX o TXT. AdemÃ¡s tambiÃ©n permite generar las cartas que serÃ¡n enviadas a los electores

### Forma de ejecuciÃ³n
Para la ejecuciÃ³n del programa se deben proporcionar tres parÃ¡metros:
* -x | -t -> Formato del fichero de entrada (Excel o TXT)
* nombrefichero -> Ruta y nombre del fichero de entrada
* word txt -> Formato de salida de las cartas
Un ejemplo serÃ­a:
```
-x src/test/resources/test.xlsx word
```

## Voters

Los usuarios podrÃ¡n acceder al sistema para comprobar que han sido dados de alta, a partir de la informaciÃ³n de la carta recibida. Para ello disponen de un servicio Web sencillo que toma como parÃ¡metros codificados en una llamada POST el nombre de usuario y la clave, y devuelva informaciÃ³n sobre el cÃ³digo de colegio electoral del votante en caso correcto o informa del error en case incorrecto. Tanto los parÃ¡metros como la respuesta se envÃ­an en formato JSON.

Dispone de un sencillo interfaz html para facilitar la interaccion con el usuario.

### Pasos para lanzar el sistema


* Descargar el codigo del repositorio mediante la instruccion de git ```git clone https://github.com/Arquisoft/voters_3a```
* Lanzar la aplicacion mediante la instruccion de maven ```mvn spring-boot:run```
* Ahora tendremos la aplicacion corriendo en local y tan solo tendremos que poner en el navegador ```localhost:8080```


## Vote Counting

Realiza un recuento de los votos y publica los resultados para que sean accesibles de forma pÃºblica.

## Voting System

Voting System es un sistema de gestiÃ³n de votaciones de manera on-line. PermitirÃ¡ tanto la configuraciÃ³n de los parÃ¡metros de gestiÃ³n de las votaciones como tambiÃ©n la funcionalidad de permitir a los votantes emitir su voto de manera electrÃ³nica durante el periodo que se estime oportuno.

### Lanzamiento de la aplicaciÃ³n
La aplicaciÃ³n puede ser lanzada ejecutando mediante lÃ­nea de comandos la instrucciÃ³n ```spring-boot:run``` y se accede mediante el navegador en la URI ```http://localhost:8281```

TambiÃ©n puedes ver la aplicaciÃ³n desplegada en Heroku presionando el botÃ³n inferior

[![Deploy to Heroku](https://www.herokucdn.com/deploy/button.png)](https://votingsystem3a.herokuapp.com)

### Bases de datos de la aplicaciÃ³n
Para el tratamiento de los datos se han empleado tres bases de datos diferentes:
* ```HSQLDB``` Para los datos en producciÃ³n (en local). Se encuentra disponible en el siguiente [enlace](https://www.dropbox.com/sh/g3y9b00ascxo7js/AACNzXSTuYbxXI3vyRGSJFE5a?dl=0)
* ```HSQLDB``` Para pruebas en local. Se encuentra disponible en el siguiente [enlace](https://www.dropbox.com/sh/tyk6nnxkzb1kamd/AACQoa-V5mFDNLrnGiaa8MVva?dl=0)
* ```MySQL``` Para pruebas en remoto.
