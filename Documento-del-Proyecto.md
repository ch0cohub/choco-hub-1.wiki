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
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración: 
* [Choco-Hub-2](https://github.com/ch0cohub/choco-hub-2): Nos hemos integrado con choco2 para poder optar a la nota máxima, la integración se realiza en nuestro repo mediante la generación automática de pull request con los cambios que ellos incluyen en main

## Resumen ejecutivo (800 palabras aproximadamente)
Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información: 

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
Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

### Conclusiones y trabajo futuro
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega
