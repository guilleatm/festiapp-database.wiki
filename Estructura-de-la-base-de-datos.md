# Previo
ºSe puede ver fácilmente la estructura de la base de datos echándole un vistazo a la estructura de carpetas y a los archivos del repositorio [festiapp-database](https://github.com/guilleatm/festiapp-database). (rama main)

> Aunque los datos están guardados en ficheros JSON, hablaremos de *tablas*. Cada elemento (fila) de la *tabla* será un *objeto*

## Contenido JSON
La base de datos contiene 2 archivos JSON, serán nuestras *tablas*, la tabla **groups** y la tabla **festis**. Cada fila de la *tabla* contiene información sobre un *objeto*, es decir un grupo o un festival.

## Leer datos
Gracias al servicio de Github Pages, tendremos una web estática que nos puede devolver ficheros *.json*.
La url base es "https://guilleatm.github.io/festiapp-database/" , esta nos lleva a la [página principal de la base de datos](https://guilleatm.github.io/festiapp-database/).

A partir de aquí, tenemos dos opciones, acceder a los festivales o a los grupos.

| Acceso a	| Clave		| Url							|
| -:		| ------------- | ----------------------------------------------------- |
| Festivales	| festis	| https://guilleatm.github.io/festiapp-database/festis/	|
| Grupos	| groups	| https://guilleatm.github.io/festiapp-database/groups/ |

Una vez en el directorio adecuado podremos obtener la información tanto de los festivales como de los grupos añadiendo a la url la **clave** + .json, es decir (ejemplo para grupos) groups.json --> "https://guilleatm.github.io/festiapp-database/groups/groups.json".

Para los logos tanto de los festivales como de los grupos, accederemos al directorio logos dentro del respectivo directorio. Aquí tenemos las imágenes de los logos de los festivales y grupos. Para de forma programática saber qué logo es de qué grupo o festival, hemos de saber que el nombre del fichero está compuesto por:

* ID del grupo o festi (group.id / festi.id)
* Fromato de imagen (group.logo_type / festi.logo_type)

> Estas dos variables están guardadas en los .json

Para el festival Pirata Rock, con id: pirata_rock y logo_type: .jpg, accedemos a la imagen con la url: "https://guilleatm.github.io/festiapp-database/festis/logos/pirata_rock.jpg"

# IDs

Las IDs de los festivales y grupos están compuestas tal que:

1. Nombre del *group* o *festi* (clave.name).
2. Pasamos todo a minúsculas.
3. Sustituimos los espacios por *barra baja* (_)

Para el festival con name: Pirata Rock, su id sería "pirata_rock"  
Para el grupo con name: Los de Marras, su id sería "los_de_marras"

# Otros campos

El resto de los campos pueden ir variando ya que la base de datos está en desarrollo, por esto mismo no hay documentación.  
En general, son bastante intuitivos.

# Uris

Las uris se pueden obtener [aquí](https://www.spotifycodes.com/#) pegando el enlace de la canción / grupo y dándole a **Get spotify code**.  
El enlace de la canción grupo lo podemos obtener tanto en la aplicación de escritorio de spotify como en el reproductor web.  
Click derecho (o click 'normal' en los tres puntitos), Compartir --> Copiar enlace <de la canción poe ejemplo>

[¿Qué son las uris?](https://community.spotify.com/t5/FAQs/What-s-a-Spotify-URI/ta-p/919201)