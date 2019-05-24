# ¡¿Quihubole mundo?!
Este es el Wiki para el proyecto [cookiecutter-analisis-de-datos](https://github.com/tacos-de-datos)
> Una plantilla para proyectos de análisis de datos reproducibles inspirado [mkrapp/cookiecutter-reproducible-science](https://github.com/mkrapp/cookiecutter-reproducible-science) y [drivendata/cookiecutter-data-science](https://github.com/drivendata/cookiecutter-data-science).

Para empezar a utilizarlo necesitas instalar [`cookiecutter`](https://github.com/audreyr/cookiecutter)
puedes hacerlo desde tu línea de comandos con `pip install cookiecutter`    

Ya que tengas instalado `cookiecutter` puedes crear un nuevo proyecto ejecutando lo siguiente en tu línea de comandos:
```shell
cookiecutter gh:tacos-de-datos/cookiecutter-analisis-de-datos
```

| Nota: Este código clona la plantilla a una carpeta `.cookiecutter/` donde tendrás todas tus plantillas. Así que puedes utilizar `cookiecutter cookiecutter-analisis-de-datos` desde entonces en adelante |
|:--- |

Esto creará un proyecto con la siguiente estructura:

```
.
├── AUTORES.md
├── LICENSE
├── README.md
├── datos
│   ├── brutos          <- Datos originales, ***inmutables***.
│   ├── externos        <- Datos de fuentes de terceros.
│   ├── interinos       <- Datos intermedios que han sido transformados.
│   └── procesados      <- Datos finales, listos para tus modelos/visualizaciones.
├── docs                <- Documentación. Por ejemplo, artículos científicos, periodísticos, etc. (ignorado por git)
├── notebooks           <- Jupyter/Rmarkdown notebooks
├── reportes            <- Para cualquier reporte/informe del proyecto y/o el manusctrito final.
│   └── figuras         <- Figuras para el manuscrito o informes.
└── src                 <- Código fuente para este proyecto.
    ├── datos           <- Scripts y programas para procesar datos.
    ├── externos        <- Cualquier código fuente externo, por ejemplo, extraer otros proyectos de git o bibliotecas externas
    ├── herramientas    <- Cualquier script de ayuda entra aquí.
    ├── modelos         <- Código fuente para tu propio modelo.
    └── visualizaciones <- Scripts para la visualización de sus resultados, por ejemplo, matplotlib, ggplot2, bokeh, altair.
```

## Modificiaciones
Una de las modificaciones más comunes es el agregar tus datos a tu repositorio git. Por defecto el archivo `.gitignore` incluye el siguiente pedacito de código:
```shell
/datos/externos
/datos/interinos
/datos/procesados
/datos/brutos
```
Si deseas que agregar tus datos de manera automatica el repositorio de GitHub debes eliminar estas 4 líneas de el archivo `.gitignore`. Si tienes un archivo de más de 100 mb que quieras incluir, vas a tener que utilizar `git lfs` (Git Large File System). Lo puedes obtener aquí :arrow_right: https://git-lfs.github.com/

## Licencia
Este proyecto está licenciado bajo los términos de la Licencia MIT
