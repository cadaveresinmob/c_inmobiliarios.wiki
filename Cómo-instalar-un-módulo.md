Usaremos el ejmplo de piwik

1. Instalar el módulo
1. Configurar el módulo
1. (Opcional) Configurar permisos del módulo
1. Exportar la configuración del módulo al código

## Instalar el módulo 

**Desde interfaz de usuario:**

1. Descargar el módulo deseado, teniendo en cuenta lo siguiente:
 1. Todos los módulos se descargan de la página drupal.org, concretamente desde https://www.drupal.org/project/project_module (en el caso de ejemplo sería https://www.drupal.org/project/piwik)
 1. Asegurarse que se descarga una versión estable compatible con la versión de drupal utilizada (en nuestro caso usamos drupal 7, por lo que habrá que fijarse que las versiones descargadas sean siempre `7.x-`)
 1. Es posible que algunos módulos necesiten alguna dependencia (en ese caso se indica en la página de descripción del módulo). Si es el caso, habrá que repetir el proceso para los módulos dependientes.
1. Descomprimir el módulo en la carpeta `docroot/profiles/c_inmobiliarios/modules/contrib`
1. Acceder a la interfaz de administración de módulos en el path `<dominio>/admin/modules` (es necesario estar logeado y tener permisos para ello)
1. Buscar el módulo y habilitarlo

**Desde línea de comandos**

En caso de tener instalado drush, podemos ejecutar estos pasos con estos dos comandos (donde sustituiremos <modulo> por el nombre del módulo, en el ejemplo sería `piwik`):

* `drush dl <módulo> --destination=profiles/c_inmobiliarios/modules/contrib`
* `drush en <módulo>`

Con el primer comando descargamos la versión estable compatible con la versión de drupal del módulo deseado y lo colocamos en la carpeta de destino deseada. Con el segundo, lo habilitamos (y en caso de tener dependencias las descargará y activará).

## Configurar el módulo

La mayoría de módulos requieren configuración adicional después de haber sido habilitados. La mayoría de configuraciones de módulos se encuentran en la URL `<dominio>/admin/config`, pero podemos acceder directamente a la configuración de módulo deseado desde la misma página de módulos, haciendo click en la pestaña desplegable al lado del módulo.

![Captura de pantalla](img/screenshot2.png)

Una vez en la página de configuración, cambiaremos los valores deseados. Dado que variarán enormemente de un módulo a otro no podemos detallar todo en esta página. Un buen principio para ver cómo configurarlo suele ser leer el archivo readme.txt que contienen la mayoría de módulos o leer la documentación oficial den la página de descarga del módulo (muchos de ellos suelen tener un link en el sidebar que dice "Read documentation")

## (Opcional) Configurar permisos del módulo

Algunos módulos asignan permisos adicionales que deberíamos mirar.


## Exportar la configuración del módulo al código

Dado que todos los cambios que hemos hecho solo se almacenan en la base de datos (salvo la existencia de los archivos del módulo en sí), deberemos exportar la configuración al código para que:

1. Tengamos una copia versionada a través de git
1. Podamos replicar la instalación en otros entornos (por ejemplo en local) sin tener que hacer ninguna configuración adicional.

Para ello deberemos utilizar el módulo features accediendo a la URL `<midominio>/admin/structure/features`
