# practica-01-daw-rehecha

Empezamos con la creación de la instancia EC2 de AWS. Se introduce el nombre de la instancia y el tipo de imagen (Ubuntu).
![CreacionInstancia1](images/CreacionInstancia1.png)

Se asigna su tipo como t3.small y se le asigna un par de claves Vockey.
![CreacionInstancia2](images/CreacionInstancia2.png)

Se configuran los puertos que estarán abiertos para poder conectarnos por SSH y para acceder por HTTP/HTTPS.
![CreacionInstancia3](images/CreacionInstancia3.png)

Se crea una dirección elástica:
![DireccionElastica1](images/DireccionElastica1.png)

Seleccionamos dicha dirección:
![DireccionElastica2](images/DireccionElastica2.png)

Asignamos la dirección elástica:
![DireccionElastica3](images/DireccionElastica3.png)

Se comprueba que la dirección está asociada a la instancia.
![DireccionElastica4](images/DireccionElastica4.png)

000-default.conf es el archivo de configuración del VirtualHost de Apache. Se deja activada la directiva AllowOverride All dentro de /var/www/html para que luego funcione el control de acceso con .htaccess sin tener que tocarlo de nuevo (CONSULTAR EL ARCHIVO).

index.php comprueba desde el navegador que Apache interpreta correctamente el código PHP (CONSULTAR EL ARCHIVO).

En install_lamp.sh, se incluyen las instrucciones de la instalación de Apache, MySQL Server y PHP, la copia de la configuración y el reinicio del servidor web (CONSULTAR EL ARCHIVO).

Dentro del archivo config se introducen algunos datos de la instancia, junto a la dirección del archivo vockey.pem.
![configMod](images/ConfigMod.png)

Dentro de la terminal, empezamos con el despliegue de la pila LAMP, conectando a la instancia por SSH.
![pila1](images/pila1.png)

Se clona el repositorio.
![pila2](images/pila2.png)

Dentro de la carpeta de scripts del repositorio se ejecuta el script de instalación con el comando sudo bash install_lamp.sh (aunque otra forma de hacer la instalación es usar los comandos chmod +x install_lamp.sh   y    sudo ./install_lamp.sh).
![pila3](images/pila3.png)

Por último, se accede a la dirección de la instancia desde el navegador.
![web](images/web.png)