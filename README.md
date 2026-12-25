# Onda

Sistema operativo de Tomás Torres para la PC, con la manera de usar de Windows y el aspecto de vidrio de Apple. Está basado en Debian 13 con KDE. También tiene una app para el celular.

![Escritorio de Onda](web/escritorio.jpg)

**Versión actual: 0.16**

## Instalar en la PC

1. Descarga la imagen: [onda-0.16-iso](https://github.com/tomastorres2009/prueva/actions/runs/51854019464/artifacts/17876942819) (7,08 GB). Pide entrar a GitHub y el enlace vence el 8 de enero de 2027. No la descomprimas.
2. Descarga [PrepararOnda.exe](descargas/PrepararOnda.exe) y ábrelo en Windows. Instala con USB o directo desde el disco, sin borrar Windows.
3. Antes de empezar, guarda tus archivos importantes y ten a mano la clave de recuperación de BitLocker.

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

En **Actions**, abre «Armar la ISO de Onda» y toca **Run workflow**. Tarda unos 45 minutos y queda guardada en esa misma corrida.

Las claves con las que se firman la app y las actualizaciones no están en este repositorio.
