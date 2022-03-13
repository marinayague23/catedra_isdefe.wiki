# Descripción reto criptografía nope
<ol>
<li> En primer lugar, descargué el archivo nope.elf. La extensión no es muy conocida pero es un ejecutable binario, y almacenan datos sobre sistemas UNIX. Una vez descargado ese archivo, le aplico el comando xxd nope.elf, encontrando pocas cosas legibles como: la clave no es flag{ASM} y flags 1 hasta el 25.</li>
<li>Ejecuté el comando readelf --symbols nope.elf para buscr el main. Para leerlo de una forma más sencilla he ejecutado readelf -h nope.elf y confirmar dicha dirección 0x401000.</li>
</ol>
