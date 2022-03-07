<h1>Documentación del reto vía telegram</h1>
 <h2>En esta página se van a describir los diferentes pasos ejecutados para la resolución del reto</h2>
 <p>Tras la descarga del archivo rar proporcionado por los profesores y la descompresión del mismo, se realizan diferentes acciones:</p>
 <ol>
     <li>Se observa la presencia de un archivo .pcapng y un txt. De primeras, la extensión .pcapng no la conozco, pero investigando sobre ella encuentro 
     que es un archivo que contiene datos capturados a través de una red, y que se puede abrir con Wireshark</li>
     <li>Tras abrir el archivo con Wireshark, a primera vista encontramos un paquete conectado a través de DNS (directorio tecnológico de internet), que 
     además aparece en rojo y en información encontramos que es una petición a geronimo.malware (un nombre algo extraño).</li>
     <li>Lo primero que se me ocurre es filtrar dicho paquete por su id de transacción y así solo mostrar los paquetes con dicho ID. Además de añadir una 
     columna para ver el tiempo de respuesta de los paquetes. Como resultado se muestran dos paquetes que se han intercambiado información a través del 
     DNS.</li>
     <li>Observado las direcciones IP encontramos estas dos: 127.0.0.1 y 127.0.0.53. La primera dirección es una dirección local, esta dirección también 
     se llama IP de loopback o bucle reverso, ya que permite utilizar herramientas TCP/IP apuntando a sí misma, es decir, modo local. 
     La segunda dirección es la dirección del solucionador de stub de almacenamiento en caché local.
     </li>
     <li>Llegados a este punto no encuentro más información así que quito todos los filtros empleados. Informándome más sobre los flags encuentro y 
     descargo un filtro llamado TCP flags y que muestra lo siguiente:</li>
![image](https://user-images.githubusercontent.com/96247119/157042335-1cfe085c-4c66-4f6d-a896-551253863228.png)

 </ol>

