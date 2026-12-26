# Onda

Sistema operativo de Tomás Torres para la PC, con la manera de usar de Windows y el aspecto de vidrio de Apple. Está basado en Debian 13 con KDE. También tiene una app para el celular.

![Escritorio de Onda](web/escritorio.jpg)

**Versión actual: 0.20**

## Instalar en la PC

**[Sigue la guía paso a paso](INSTALAR.md)**. Estas son las descargas:

1. La imagen, [en 15 pedazos](DESCARGAR.md) de 493 MB. Es la forma que recomiendo: si el internet se corta, repites solo uno. También está [entera](https://github.com/tomastorres2009/Onda/actions/runs/51974419933/artifacts/17921659155) (7,40 GB), pero si se corta después de 10 minutos hay que empezar de cero. Las dos piden entrar a GitHub y vencen el 26 de marzo de 2027.
2. [PrepararOnda.exe](descargas/PrepararOnda.exe), para abrirlo en Windows. Instala con USB o directo desde el disco, sin borrar Windows.

## Celular

[onda-celular.apk](descargas/onda-celular.apk), versión 0.21. Se instala encima de la anterior sin perder nada. Esparki te escucha en la isla, y su ola se mueve con tu voz y con la suya. Desde **Mi PC** ves y manejas tu PC con Onda, y pasas archivos, leyendo el código que muestra la PC.

## Qué hay en cada carpeta

| Carpeta | Contenido |
| --- | --- |
| `pc/` | La receta del sistema, las apps, la isla y las pruebas |
| `windows/` | El código de PrepararOnda.exe |
| `frecuencia/` | Frecuencia para la PC |
| `celular/` | La app de Android |
| `web/` | La página de Onda |
| `descargas/` | Los archivos listos para instalar |

## Armar la imagen

En **Actions**, abre «Armar la ISO de Onda» y toca **Run workflow**. Tarda unos 55 minutos y queda guardada en esa misma corrida.

Las claves con las que se firman la app y las actualizaciones no están en este repositorio.
