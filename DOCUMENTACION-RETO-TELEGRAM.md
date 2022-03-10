<h1>Documentación del reto vía telegram</h1>
 <h2>En esta página se van a describir los diferentes pasos ejecutados para la resolución del reto</h2>
 <p>Tras la descarga del archivo rar proporcionado por los profesores y la descompresión del mismo, se realizan diferentes acciones:</p>
 <ol>
     <li>Se observa la presencia de un archivo .pcapng y un txt. De primeras, la extensión .pcapng no la conozco, pero investigando sobre ella encuentro 
     que es un archivo que contiene datos capturados a través de una red, y que se puede abrir con Wireshark.En el segundo archivo, de extensión txt (texto) encuentro la primera flag que es, flag{buen_comienzo} </li>
     <li>Tras abrir el archivo con Wireshark, a primera vista encontramos diferentes paquetes, uno marcado en rojo que seguramente contenga un error. Pero 
      como lo que hay que encontrar son los flags, me salta uno a la vista, en concreto el 10, que en 
      información nos dice que es una imagen.</li>
     <li>Para saber cuál es la imagen, lo que hago es pinchar sobre el paquete, y en los detalles del paquete, en encapsulated multipart nos da el formato 
       de la imagen, que es jfif/jpeg, y dentro encontramos JPEG file interchange format que pinchando ahí y extrayendo la secuencia de bytes, y poniendo 
       al archivo .jpeg encontramos una imagen con el flag: flag{welcome_to_stego} </li>
     <li>No sé si otro flag escondido podría ser en el mismo paquete, el 10, en la información, al convertir la información hexadecimal 7bsigue_asi7d a 
     código ASCII encontramos el flag{sigue_así}</li>
     <li> Respecto al paquete número 14 HTTP/1.0 200 OK simplemente es un mensaje de confirmación, es decir, que la solicitud ha tenido éxito. </li>
     <li> Después de darle vueltas y estar un par de días en blanco, volví a la imagen del flag{welcome_to_stego} confiando en la posibilidad de que hubiera información oculta contenida dentro, y así fue. Me descargué dos programas, el steghide y streams. Con Strems ejecutando el comando dir /R sobre el jpeg confirmó que había información oculta, seguidamente con steghide ejecuté el comando steghide extract -sf flag2.jpeg. Me pedía contraseña pero como no sabía ninguna probé a pulsar enter sin poner nada y así fue, me metió la información en un txt. Al abrir dicho txt se encontraba el flag{este_es_casi_el_final}. </li>
 <li> Por último se valoró la opción de que pudiera haber algo oculto dentro del txt del flag anterior. Investigando sobre las herramientas para aplicar en estos casos, encontré wbstego y stegsnow. La primera no me resolvió nada y la segunda tras ejecutar xdd flag3.txt y ver el contenido en hexadecimal y un gráfico de puntos, entendí que podría haber un mensaje escondido entre tabulaciones y espacios en blanco. Primero ejecuté stegsnow flag3.txt, devolviéndome como salida el contenido que ya sabíamos (flag{este_es_casi_el_final}), y después le añadí -C que es una opción de codificación/descodificación, finalmente ejecutando stegsnow -C flag3.txt me devolvió el flag flag{este_es_el_verdadero_final}. Para guardar el flag que había salido por consola, lo único que hice fue redireccionar la salida a un txt llamado flag4.txt con el comando stegsnow flag3.txt >> flag4.txt.
Después de haber encontrado este último flag se da por terminado el reto.</li>
 </ol>


