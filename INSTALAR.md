# Instalar Onda 0.20 en tu ASUS TUF A15

Hecha para el modelo FA506NFR, que solo tiene gráfica NVIDIA (RTX 2050). Windows no se borra: Onda queda al lado y tú eliges al encender.

## Antes

1. Copia a otro lado los archivos que no quieras perder.
2. Entra a [aka.ms/myrecoverykey](https://aka.ms/myrecoverykey) con tu cuenta de Microsoft y guarda la clave de BitLocker en el celular o en papel. No se la mandes a nadie.
3. Conecta el cargador y déjalo puesto hasta el final.

## 1. Descargar

1. Baja la imagen [en 15 pedazos](DESCARGAR.md), desde la PC o desde el celular. Pide entrar a GitHub. No los descomprimas.
2. Baja [PrepararOnda.exe](descargas/PrepararOnda.exe). Si ya tenías uno, bórralo y usa este: los de antes no juntan los pedazos.

## 2. Apagar Secure Boot

Sin esto Onda abre igual, pero con gráficos básicos: lenta y sin juegos.

1. En Windows entra a **Inicio, Configuración, Sistema, Recuperación**. En **Inicio avanzado** toca **Reiniciar ahora**. Después elige **Solucionar problemas, Opciones avanzadas, Configuración de firmware UEFI, Reiniciar**. La PC entra sola a la pantalla de ASUS.
   Con el teclado también se puede: apaga la PC, deja apretado F2 y, sin soltarlo, toca el botón de encendido.
2. Toca F7 para ver todas las opciones. Si no hace nada, prueba **Fn + F7** o toca con el panel táctil **Advanced Mode** o **Advanced Settings**.
3. Entra a **Security**, luego **Secure Boot**, y pon **Secure Boot Control** en **Disabled**.
4. Toca F10 y confirma.
5. Deja que Windows encienda una vez. Si pide la clave de BitLocker, escribe la que guardaste.

## 3. Preparar

1. Abre **PrepararOnda.exe** en Windows.
2. Si no encontró sola la imagen, toca **Buscar** y elige cualquiera de los pedazos.
3. Toca **No tengo USB**, mueve la barra para elegir cuánto espacio darle a Onda y marca la casilla.
4. Toca **Preparar**. No apagues la PC mientras copia.
5. Toca **Reiniciar en Onda**.

## 4. Probar antes de instalar

1. En el menú, elige **Probar o instalar Onda**.
2. Abre **Revisar mi equipo** en el escritorio y mira que tengas gráfica, wifi, sonido y Bluetooth.
3. Prueba el brillo, el volumen, las teclas Fn + flechas y la cámara.

Hasta aquí no se ha instalado nada. Si algo grande falla, reinicia y vuelves a Windows.

## 5. Instalar

1. Abre **Instalar Onda** en el escritorio y avanza hasta **Particiones**.
2. Elige **Reemplazar una partición**.
3. En la barra de arriba toca el pedazo **gris**, el que dice **Espacio libre**. No toques el amarillo grande: ese es Windows.
4. Mira la barra de abajo antes de seguir. Onda tiene que quedar en rojo justo donde estaba el gris, y el amarillo tiene que seguir igual. Si no se ve así, toca **Atrás**.
5. No marques **Cifrar sistema**. Pon tu nombre y tu clave, y toca **Instalar**.
6. Al terminar, reinicia.

![Así se tiene que ver antes de tocar Siguiente](web/instalar/disco.jpg)

Desde ahí, al encender sale un menú. Onda entra sola a los pocos segundos. Para Windows, baja con la flecha hasta **Windows** y toca Enter.

![El menú al encender](web/instalar/menu.jpg)

## Si algo sale mal

| Qué pasa | Qué hacer |
| --- | --- |
| La pantalla queda negra al probar | Mantén apretado el botón de encendido, prende otra vez, abre Onda y elige **Onda con gráficos básicos** |
| Ya instalada, no llega al escritorio | Apágala y préndela. Al tercer intento entra sola sin NVIDIA, y si no, con gráficos básicos |
| Ya instalada, algo quedó mal | Al encender, entra a **Más opciones de Onda** y elige la que dice **para reparar**. Sale un menú en español y tus archivos no se tocan |
| No hay wifi | Onda prueba sola con el otro núcleo y te avisa. También está en **Bienvenida, Drivers y núcleo** |
| El brillo no cambia | **Ajustes, Pantalla y sonido, El brillo no cambia** |
| Quieres mandar lo que falla | **Revisar mi equipo, Ver código**. Léelo con la cámara del celular y copia el texto |

## Los primeros minutos

Abre **Bienvenida** y toca **¿Vienes de Windows?**. Ahí está dónde quedó cada cosa y las teclas que ya te sabes. En Inicio también puedes escribir el nombre de siempre, como «panel de control» o «Paint».

## Sobre dormir la PC

En este modelo se sabe que Linux a veces despierta con la pantalla negra. Por eso Onda viene con el sueño apagado: al cerrar la tapa se bloquea y apaga la pantalla. Cuando quieras probarlo, entra a **Ajustes, Batería** y toca **Probar**. Si no despierta, Onda lo recuerda y no lo vuelve a intentar.

## Quitar Windows

No lo hagas todavía. Cuando Onda lleve varios días andando bien, está en **Ajustes, General, Almacenamiento, Quedarme solo con Onda**.
