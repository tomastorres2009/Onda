# Onda

Sistema operativo de Tomás Torres para la PC, con la manera de usar de Windows y el aspecto de vidrio de Apple. Está basado en Debian 13 con KDE. También tiene una app para el celular.

![Escritorio de Onda](web/escritorio.jpg)

**Versión actual: 0.20**

## Instalar en la PC

**[Sigue la guía paso a paso](INSTALAR.md)**. Estas son las descargas:

1. La imagen: [onda-0.20-iso](https://github.com/tomastorres2009/Onda/actions/runs/51974419933/artifacts/17921659155) (7,40 GB). Pide entrar a GitHub y el enlace vence el 26 de marzo de 2027. No la descomprimas.
2. [PrepararOnda.exe](descargas/PrepararOnda.exe), para abrirlo en Windows. Instala con USB o directo desde el disco, sin borrar Windows.

## Celular

[onda-celular.apk](descargas/onda-celular.apk), versión 0.2.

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
