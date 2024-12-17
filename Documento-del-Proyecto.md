# Apartados del documento 


### Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)
https://github.com/ch0cohub/choco-hub-1/graphs/contributors

Miembro del equipo | Commits | LoC | Test | Issues | Work Item|
------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[ALONSO LANZARÁN, ALFONSO LUIS](https://github.com/alfalolan) | 10 | 462 | 4| 3 | Permite que puedas editar un UVL para luego copiarlo o guardarlo y exportarlo
[CABALLERO MARÍA, PABLO](https://github.com/Pablo-Caballero-Maria) | 70 | 771 | 14 | 8 | Generar nuevos criterios de búsqueda para el módulo "explore" e implementar un sistema de descarga para los resultados filtrados 
[CARREÑO MARIÑO, RICARDO](https://github.com/RIKICARRE) | 9 | 802 | 7 | 3 | Subir datasets de manera anónima y poder hacerlos públicos más tarde
[DELL AGUILA UREÑA, FRANCO](https://github.com/FrancoDellAguila) | 43 | 1378 | 9 | 17 | Ver datasets de un autor - Ver uvl en distintos formatos 
[GONZÁLEZ BENITO, CLAUDIO](https://github.com/ClaudioGonzalezBenito) | 30 | 1299 | 8 | 11 | Rate Data Set and Models 
[PORCAR ARAGÓN, ANTONIO DANIEL](https://github.com/antporara) | 16 | 903 | 37 | 13 | Generar nuevos casos de prueba para aumentar la cobertura y poder detectar fallos en el sistema.
**TOTAL** | tXX | tYY | tZZ | tII | Descripción breve 


### Integración con otros equipos 
* [Choco-Hub-2](https://github.com/ch0cohub/choco-hub-2): Nos hemos integrado con choco2 para poder optar a la nota máxima, la integración se realiza en nuestro repositorio mediante la generación automática de pull request con los cambios que ellos incluyen en main

## Resumen ejecutivo

El repositorio **choco-hub-1** se centra en la gestión y análisis de modelos de características utilizando el formato UVL (Universal Variability Language). Este proyecto integra herramientas como **Zenodo** (en nuestro caso **Fakenodo**) y **Flamapy**, promoviendo los principios de la ciencia abierta.

### Estructura del Repositorio:

- **.github/workflows**: Contiene flujos de trabajo de GitHub Actions para automatizar tareas como despliegues y análisis de código. Por ejemplo, el archivo `render.yml` define un flujo para desplegar la aplicación en la plataforma Render, incluyendo pasos para ejecutar pruebas con Pytest y verificar la salud del servicio tras el despliegue.

- **Documentación**: Proporciona guías y manuales para facilitar la comprensión y uso del proyecto.

- **App**: Incluye el código fuente principal de la aplicación, implementado mayoritariamente en Python, con componentes en HTML y JavaScript.

- **Core**: Contiene módulos esenciales que gestionan la lógica principal del sistema.

- **Docker y Vagrant**: Proporcionan configuraciones para la creación de entornos de desarrollo y despliegue consistentes, facilitando la replicabilidad y portabilidad del proyecto.

- **Migrations**: Almacena scripts para la gestión y actualización de la base de datos, asegurando la integridad de los datos a lo largo del desarrollo.

- **Scripts**: Incluye herramientas auxiliares para tareas automatizadas, como la configuración de hooks de Git mediante `setup-hooks.sh`, que establece verificaciones de sintaxis y pruebas automatizadas antes de cada commit.

### Integraciones y Herramientas:

- **Zenodo** (en nuestro caso **Fakenodo**): Facilita la preservación y compartición de datos científicos, permitiendo la asignación de DOI a los modelos de características almacenados, lo que mejora su citabilidad y acceso.

- **Flamapy**: Una plataforma modular para el análisis de modelos de características, que permite realizar operaciones como la validación, configuración y optimización de dichos modelos.

- **GitHub Actions**: Automatiza procesos de integración continua y despliegue continuo (CI/CD), garantizando que las pruebas se ejecuten automáticamente y que el código se despliegue de manera eficiente.

- **SonarCloud**: Realiza análisis estáticos del código para identificar posibles vulnerabilidades y asegurar la calidad del mismo.

### Pruebas y Calidad del Código:

El proyecto implementa pruebas automatizadas utilizando **Pytest**, asegurando que las funcionalidades se comporten según lo esperado y facilitando la detección temprana de errores. Además, se han configurado hooks de Git para verificar la sintaxis y ejecutar pruebas antes de cada commit, manteniendo la integridad y calidad del código.

### Gestión de Versiones y Despliegue:

Se han establecido ramas específicas para el desarrollo y producción, siguiendo buenas prácticas en la gestión de versiones. Recientemente, se decidió renombrar la rama `develop` a `main` y eliminar la rama `master` para alinearse con convenciones modernas.

El despliegue de la aplicación se realiza en la plataforma **Render**, aprovechando flujos de trabajo automatizados que incluyen la ejecución de pruebas, despliegue del código y verificación de la salud del servicio post-despliegue. Esto garantiza que la aplicación esté siempre en un estado funcional y accesible para los usuarios.

### Colaboración y Comunidad:

El proyecto está abierto a la comunidad, fomentando la colaboración a través de **issues** y **pull requests** en GitHub. Se han etiquetado issues con descripciones claras y se ha mantenido una comunicación activa con los colaboradores para resolver problemas y mejorar continuamente el proyecto.

### Principios de Ciencia Abierta:

Siguiendo los principios de la ciencia abierta, el repositorio promueve la transparencia y reproducibilidad, permitiendo que otros investigadores y desarrolladores accedan, utilicen y contribuyan al proyecto. La integración con **Zenodo** (en nuestro caso **Fakenodo**) facilita la preservación a largo plazo de los datos y modelos, asegurando su disponibilidad para futuras investigaciones.

### Conclusión:

El repositorio **choco-hub-1** representa un esfuerzo significativo en la gestión y análisis de modelos de características, integrando herramientas modernas y siguiendo prácticas recomendadas en el desarrollo de software. Su enfoque en la automatización, calidad del código y principios de ciencia abierta lo convierten en un recurso valioso para la comunidad de investigadores y desarrolladores interesados en la variabilidad del software y la gestión de configuraciones.

## Descripción del sistema 

El repositorio [ch0cohub/choco-hub-1](https://github.com/ch0cohub/choco-hub-1) alberga un sistema desarrollado por DiversoLab que se centra en la gestión y análisis de modelos de características utilizando el formato UVL (Universal Variability Language). Este proyecto sigue los principios de ciencia abierta, integrándose con plataformas como Zenodo y herramientas como Flamapy para facilitar la colaboración y la reproducibilidad en la investigación.

### Descripción Funcional del Sistema

El sistema tiene como objetivo principal proporcionar una plataforma para almacenar, gestionar y analizar modelos de características en formato UVL. Estos modelos son esenciales en la ingeniería de software para representar y gestionar la variabilidad en líneas de productos de software. La integración con Zenodo permite el almacenamiento y la asignación de DOI a los modelos, facilitando su citación y acceso en la comunidad científica. Además, el uso de Flamapy proporciona herramientas para el análisis de estos modelos, permitiendo operaciones como la validación, configuración y optimización.

### Descripción Técnica y Arquitectónica

El sistema está desarrollado principalmente en Python y se estructura en varios componentes clave:

- **Aplicación Principal**: Reside en el directorio `app` y contiene la lógica de negocio y las funcionalidades centrales del sistema.

- **Componentes Core**: Ubicados en el directorio `core`, incluyen módulos esenciales que soportan las operaciones fundamentales del sistema.

- **Scripts Auxiliares**: Almacenados en el directorio `scripts`, facilitan tareas de desarrollo, despliegue y mantenimiento.

- **Configuraciones de Docker**: En el directorio `docker`, se encuentran las configuraciones necesarias para la creación de contenedores Docker, lo que permite una implementación y despliegue consistentes en diversos entornos.

La arquitectura del sistema sigue una estructura modular que facilita la escalabilidad y el mantenimiento. La integración continua y despliegue continuo (CI/CD) se gestionan mediante GitHub Actions, con flujos de trabajo definidos en el directorio `.github/workflows`. Por ejemplo, el archivo `deploy_to_render.yml` automatiza el despliegue de la aplicación en la plataforma Render, asegurando que las actualizaciones se implementen de manera eficiente. 

### Relación entre Componentes y Subsistemas

Los diferentes componentes del sistema interactúan de manera cohesiva para proporcionar las funcionalidades previstas:

- **Aplicación Principal y Componentes Core**: La aplicación principal utiliza los módulos del núcleo para ejecutar operaciones específicas, garantizando una separación clara de responsabilidades y facilitando la reutilización de código.

- **Scripts Auxiliares y Configuraciones de Docker**: Los scripts y configuraciones de Docker permiten la creación de entornos de desarrollo y producción consistentes, asegurando que los diferentes subsistemas funcionen armoniosamente.

- **Integración con Flamapy y Zenodo**: La aplicación se comunica con Flamapy para realizar análisis avanzados de los modelos de características y con Zenodo para el almacenamiento y gestión de los modelos, permitiendo una integración fluida con estas plataformas externas.

### Cambios Desarrollados para el Proyecto

A lo largo del desarrollo del proyecto, se han implementado varios cambios y mejoras significativas:

- **Work Items**: Se han desarrollado e implementado una serie de nuevas funcionalidades destinadas a resolver necesidades específicas del sistema. Durante su implementación, se utilizaron prácticas de desarrollo limpio y eficiente, además se realizaron pruebas unitarias y funcionales para validar su correcto funcionamiento, y se documentaron los cambios para facilitar la comprensión y el futuro desarrollo del sistema.

- **Automatización del Despliegue**: Se ha configurado un flujo de trabajo en GitHub Actions (`deploy_to_render.yml`) que automatiza el proceso de despliegue en la plataforma Render, mejorando la eficiencia y reduciendo errores humanos. 

- **Validación de Nombres de Ramas**: Se ha añadido un flujo de trabajo (`choco1_Validate_branch_name.yml`) que valida los nombres de las ramas en el repositorio, asegurando que sigan un formato predefinido y mejorando la organización del código. 

- **Integración con SonarCloud**: Se ha implementado un flujo de trabajo para realizar análisis estático del código utilizando SonarCloud, identificando posibles vulnerabilidades y garantizando la calidad del código.

- **Mejoras en la Documentación**: Se ha actualizado el archivo `README.md` para proporcionar una visión más clara del proyecto, incluyendo instrucciones detalladas de instalación, configuración y uso, facilitando la adopción por parte de nuevos usuarios y desarrolladores.

- **Automatización de las pruebas**: Se configuró un flujo de trabajo en GitHub Actions (check_tests.yml) para automatizar la ejecución de pruebas en el sistema. Esta automatización permite verificar la estabilidad y fiabilidad del código de forma continua, detectando fallos en etapas tempranas del desarrollo al integrar cambios en el repositorio. 

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

### Entorno de desarrollo (800 palabras aproximadamente)
Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 

### Ejercicio de propuesta de cambio
Se propone realizar un cambio menor, cambiar la línea 9 del archivo choco-hub-1/app/modules/public/templates/public
/index.html para que aparezca todo el texto en negrita. De esta forma centrarnos en el proceso de evolución y gestión de la configuración.

En primer lugar se debe crear una issue en el repositorio asignándole la etiqueta task y alta prioridad, esta issue debe seguir lo definido en la política de gestión de issues un ejemplo de esto sería:

Título: Task: modificar texto
Descripción: introducir la palabra datasets en la etiqueta <b></b> para que aparezca en negrita
Etiquetas: Task, High Priority.

Tras crear la issue se le asignará un responsable, por ejemplo antporara.
Dicho responsable creará una rama a partir de main para realizar los commits necesarios hasta solventar el issue. Esta rama debe seguir las directrices descritas en la política de ramas, un nombre válido sería WI-9-Task_M3 (No sería necesario crear una rama para un cambio tan pequeño pero se hace para ilustrar el proceso completo)

Una vez creada la rama se realizarán los cambios en el código y se enviarán en un commit que siga lo definido en la política de commit, un commit válido sería.

Título: Task(public): Cambiar texto latest datests a negrita.

Tras realizar el commit que introduce el cambio sería el momento de hacer los tests pertinentes, debido a la trivialidad del cambio no sería necesario.

Con los test ya implementados se crearía una solicitud de cambio a main, el responsable del cambio(antporara en el ejemplo) asignará como revisor a un miembro del equipo diferente(por ejemplo Franco Dell Águila).

El encargado de revisar la solicitud de cambio solucionará los conflictos en caso de que los hubiera y aprobará o no la solicitud de cambio.

Una vez aprobada la solicitud de cambio se cerrará la issue, preferiblemente añadiendo closes #nº de issue en el commit de fusión.

Al hacer un commit a main aceptando la solicitud de cambio se desencadena la ejecución de diferentes workflows de CI y CD, entre ellos uno que envía a ch0cohub2 una petición de cambio con la ultima actualización de main.

Por último se borrará la rama utilizada para introducir el cambio.


### Conclusiones y trabajo futuro
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega
