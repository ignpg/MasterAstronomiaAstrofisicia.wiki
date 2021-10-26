He buscado diferentes proyectos cuyos objetivos interseccionen con alguno de los nuestros, desde la toma automática de imágenes de gran campo, pasando por su análisis, calibración y extracción, y terminando en la emisión de alertas de los transitorios encontrados. Os dejo aquí lo que encontré:

Estado del arte en cuestiones de detección y clasificación de eventos transitorios:
[Apr 2021] Real-Time detection and classification of astronomical transient events: The state-of-the-art, https://arxiv.org/abs/2105.00089

De aquí he sacado los siguientes proyectos:

1. Catalina Real-time Transient Survey (**CRTS**)
2. Legacy Survey of Space and Time (**LSST** o Vera C. Rubin)
3. The Panoramic Survey Telescope and Rapid Response System (**Pan-STARRS**)
4. Zwicky Transient Factory (**ZTF**) [Continuación del Palomar Transient Factory (**PTF**)]

A los que he añadido los siguientes:

5. All Sky Automated Survey for Supernovae (**ASAS-SN**) [Continuación de All Sky Automated Survey (**ASAS**)]
6. Sloan Digital Sky Survey (**SDSS**)

A continuación recojo toda la literatura que he ido recopilando:

# CRTS
* Objetivo: Monitorización de galaxias confirmadas espectroscópicamente con SDSS en busca de SNe.
* Instrumentación (https://catalina.lpl.arizona.edu/about/facilities/telescopes): 
  1. MLS-1: 1.5 m. Reflector f/1.6. 10560x10560 CCD. Campo de visión de 5 grados cuadrados. Manitud límite 21.5 en V.
  1. MLS-2: 1.0 m. Reflector f/2.6. 2048x2048 CCD. Campo de visión de 0.3 grados cuadrados. Magnitud límite 22.0 en V.
  1. CSS: 0.7 m. Catadióptrico f/1.8. 10560x10560 CCD. Campo de visión de 19.4 grados cuadrados. Magnitud límite 19.5 en V.
  1. SSS

* Particularidades: 
> No usan filtros. Para la calibración fotométrica usan la banda V mediante una transformación descrita en [Drake et al. [2013]](https://arxiv.org/abs/1211.2866)
> No barre indistintamente todo el cielo disponible. Tienen una lista de unas ~1.4 millones de galaxias a z < 0.5 a las cuales imponen 2 condiciones: (1) lejanía con fuentes brillantes y (2) descarte de la zona del plano galáctico abs(Latitud) < 15 grados.

Resumen de 9 años de funcionamiento: https://arxiv.org/abs/1810.01448











# The Palomar Transient Factory (PTF)
https://arxiv.org/abs/0906.5350
https://arxiv.org/abs/0906.5355

# The Zwicky Transient Facility (ZTF)
https://arxiv.org/abs/1902.01932


## Caracteristicas
Dos instrumentos: P48 y P60, 1.2 y 1.5 m de apertura respectivamente. Similar a nuestro BOOTES-1, el primero (8.1 grados) para mapear el cielo y el segundo para realizar seguimiento de objetos concretos.


# The Panoramic Survey Telescope and Rapid Response System (Pan-STARRS)

## Objetivo
Elaboración de survey en los filtros grizy (PS1) de todo el cielo por encima de -30 grados en declinación. Mientras se realizaba este survey pusieron el foco en todo objeto desconocido que pudieran encontrar, desde cuerpos menores del sistema solar hasta cuásares de alto redshift.

## Caracteristicas
* Observatorio Haleakala, Hawái
* Un telescopio como prototipo, dos en la actualidad. El objetivo final es disponer de 4.
* Imágenes de de 3.3 rgados con poca distorsión y un viñeteo mínimo.
* FWHM entre 1.51 y 0.7 arcsec.
* Mosaico de CCDs con una resolución final de 4846x4846 píxeles.
* Filtros propios usados: http://svo2.cab.inta-csic.es/svo/theory/fps3/index.php?mode=browse&gname=PAN-STARRS

THE PAN-STARRS1 SURVEYS
https://arxiv.org/abs/1612.05560

![Flujo de información a través del sistema Pan-STARRS](https://i.ibb.co/S5HZ2nH/ps1.png)

THE PAN-STARRS DATA PROCESSING SYSTEM
https://arxiv.org/abs/1612.05240

## Workflow general

1. Summit Processing: Sería nuestro BASS, que programa las observaciones a realizar cada noche.
1. Image Processing Pipeline: A partir de las imágenes programadas y tomadas, este subsistema convierte dichas imágenes en medidas calibradas de objetos astronómicos. Sería nuestro TREVLE.
1. Moving Object Processing System: No tenemos nada que se encargue de esto.
1. Publised Science Products Subsystem: Por último, esto encajaría con la base de datos que tenemos.

PAN-STARRS PHOTOMETRIC AND ASTROMETRIC CALIBRATION
https://arxiv.org/abs/1612.05242




# Proyecto All Sky Automated Survey (ASAS)

## The All Sky Automated Survey (Prototipo)
https://arxiv.org/pdf/astro-ph/9712146.pdf

### Objetivo
Monitoriación de amplias regiones del cielo de una forma automática en busca de estrellas variables.

### Características inciales
* Las Campanas, Chile.
* Teleobjetivo F135/1.8 y filtro I Johnson.
* CCD de 512x768 píxeles.
* Campo de visión: 3x2 grados, con una escala de 14.2 arcsec/pix. 
* Magnitud límite de 13 (I) en 3 min de exposición.

### Comparativa
* Imágenes de calibracion cada noche. Reducción automática.
* Interacción humana necesaria para el control de cúpula.
* Interacción humana no necesaria para: Reducción, extracción de fuentes, calibración fotometrica (aunque la comprueban manualmente), astrométrica y actualización de catálogo.
* Solución astrométrica usando el catálogo GSC. Error típico 3 arcsec, aunque usan una distancia de emparejamiento de 15 arcsec.
* Barren varias veces(x5-x10) por noche la misma región del cielo.
* ~120 imágenes por noche.
* Fotometría de apertura.

## Linea de investigación posterior

### ASAS Survey I (Octubre 2003) - 0h-6h (RA)
https://arxiv.org/abs/astro-ph/0210283

* Cambian instrumentación. 
> 1. Dos sistemas de gran campo (9x9 grados) con filtros I y V. 
> 1. Otro sistema de campo 'medio' (2x2 grados) con filtro I.
> 1. CCDs 2048x2048.
> 1. Cambian teleobjetivo a Minolta F200/2.8.
* Misma pipeline.
* Catálogo usado en astrometría ACT (Urban et al. 1998). RMS en solución astrométrica 3" (0.2 pix).
* Para fotometría Hipparcos.
* Usan polinómios de 3er grado para la corrección (igual que nosotros en B1A).
* Usan 2 bases de datos. En la primera meten todas las detecciones, en la segunda dejan las detecciones espureas.
* Introducen un algoritmo de clasificación automática para el tipo de variabilidad de las estrellas que encuentran.
* Aún no consiguen la automatización completa de la calibración fotométrica.

### ASAS Survey II (Enero 2004) - 6h-12h (RA)
https://arxiv.org/abs/astro-ph/0401125
* Introducen un cuarto instrumento. 
> 1. Sistema de gran campo (36x36 grados) con filtro R y misma CCD.

### ASAS Survey III (Junio 2004) - 12h-18h (RA)
https://arxiv.org/abs/astro-ph/0406256
* Cambian al catálogo Tycho para el cálculo de la fotometría.
* Consiguen la automatización completa del proceso, disponiendo además de las medidas tras unos minutos desde la toma de la imagen en su base de datos conectada a internet.

### ASAS Survey IV (Diciembre 2004) - 18h-24h (RA)
https://arxiv.org/abs/astro-ph/0412645

### ASAS Survey V (Agosto 2005) - 0°-28° (Dec)
https://arxiv.org/abs/astro-ph/0508017

### Resumen de todos los catálogos elaborados previamente
https://arxiv.org/abs/1411.1277

## Spinoffs del proyecto (A partir de aquí la instrumentación se 'va de madre'):
* 2013−2014
The ASAS-SN Bright Supernova Catalog − I
https://arxiv.org/abs/1604.00396

* 2015
The ASAS-SN Bright Supernova Catalog − II 
https://arxiv.org/abs/1610.03061

* 2016
The ASAS-SN Bright Supernova Catalog - III
https://arxiv.org/abs/1704.02320

* 2017
The All-Sky Automated Survey for Supernovae (ASAS-SN) Light Curve Server v1.0
https://arxiv.org/abs/1706.07060

* 2018
The ASAS-SN Catalog of Variable Stars I: The Serendipitous Survey
https://arxiv.org/abs/1803.01001

* 2018
The ASAS-SN Catalog of Variable Stars II: Uniform Classification of 412,000 Known Variables
https://arxiv.org/abs/1809.07329

* 2018
The ASAS-SN Catalog of Variable Stars III: Variables in the Southern TESS Continuous Viewing Zone
https://arxiv.org/abs/1901.00009

* 2019
The ASAS-SN Catalog of Variable Stars IV: Periodic Variables in the APOGEE Survey
https://arxiv.org/abs/1906.06340

* 2019
The ASAS-SN Catalog of Variable Stars V: Variables in the Southern Hemisphere
https://arxiv.org/abs/1907.10609

* 2019
The ASAS-SN Catalog of Variable Stars VI: An All-Sky Sample of δ Scuti Stars
https://arxiv.org/abs/1910.14187

* 2019
The ASAS-SN Catalog of Variable Stars VII: Contact Binaries are Different Above and Below the Kraft Break
https://arxiv.org/abs/1911.09685

* 2020
The ASAS-SN Catalog of Variable Stars VIII: "Dipper" Stars in the Lupus Star-Forming Region
https://arxiv.org/abs/2005.14201

* 2020
The ASAS-SN Catalog of Variable Stars IX: The Spectroscopic Properties of Galactic Variable Stars
https://arxiv.org/abs/2006.10057

* 2021
ASAS-SN search for optical counterparts of gravitational-wave events from the third observing run of Advanced LIGO/Virgo
https://arxiv.org/abs/2108.04839