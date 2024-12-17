# Apartados del documento 


### Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)
https://github.com/ch0cohub/choco-hub-1/graphs/contributors

Miembro del equipo | Commits | LoC | Test | Issues | Work Item|
------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[ALONSO LANZARÁN, ALFONSO LUIS](https://github.com/alfalolan) | 10 | 462 | 4 | 3 | Permite que puedas editar un UVL para luego copiarlo o guardarlo y exportarlo
[CABALLERO MARÍA, PABLO](https://github.com/Pablo-Caballero-Maria) | 70 | 771 | 14 | 8 | Generar nuevos criterios de búsqueda para el módulo "explore" e implementar un sistema de descarga para los resultados filtrados 
[CARREÑO MARIÑO, RICARDO](https://github.com/RIKICARRE) | 9 | 1072 | 7 | 3 | Subir datasets de manera anónima y poder hacerlos públicos más tarde
[DELL AGUILA UREÑA, FRANCO](https://github.com/FrancoDellAguila) | 43 | 1378 | 9 | 17 | Ver datasets de un autor - Ver uvl en distintos formatos 
[GONZÁLEZ BENITO, CLAUDIO](https://github.com/ClaudioGonzalezBenito) | 30 | 1299 | 8 | 11 | Rate Data Set and Models 
[PORCAR ARAGÓN, ANTONIO DANIEL](https://github.com/antporara) | 16 | 903 | 37 | 13 | Generar nuevos casos de prueba para aumentar la cobertura y poder detectar fallos en el sistema.
**TOTAL** | 178 | 5615 | 79 | 55| Descripción breve 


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

## Visión global del proceso de desarrollo

El proyecto **choco-hub-1** se centra en la gestión y análisis de modelos de características utilizando el formato **UVL** (Universal Variability Language). Para asegurar la calidad, eficiencia y colaboración dentro del equipo, se ha seguido un proceso estructurado que integra diversas herramientas y metodologías.

#### Proceso de Desarrollo

El ciclo de vida de choco-hub-1 se basa en los principios de desarrollo ágil, destacando la automatización de **CI/CD** (Integración Continua y Despliegue Continuo).

#### Planificación

Se identifican **requisitos**, se definen **funcionalidades** y se establecen **prioridades** mediante historias de usuario detalladas. Usando las issues de GitHub, clasificamos las tareas a realizar en Low, Medium o High Priority. Usamos la herramienta de gestión de proyecto **GitHub Project** para facilitar la transparencia y la agilidad.

#### Desarrollo

Se implementa el **código** siguiendo especificaciones previas, enfocándose en código limpio y mantenible. **GitHub** gestiona el control de versiones, permitiendo colaboración eficiente y seguimiento de cambios.

#### Pruebas

Se asegura la **calidad del software** mediante un enfoque integral de pruebas automatizadas y manuales. **Pytest** realiza pruebas automatizadas para verificar funcionalidad, rendimiento y seguridad. **GitHub Actions** automatiza la ejecución de estas pruebas con cada cambio de código, previniendo la introducción de errores. Las pruebas manuales complementan este enfoque, evaluando aspectos como la usabilidad y experiencia del usuario, y se realizan pruebas de regresión para asegurar que nuevas funcionalidades no afecten negativamente las existentes.

#### Despliegue

El **despliegue** se realiza de manera automatizada utilizando **Render**, garantizando consistencia del entorno y facilitando la replicabilidad. Se emplean técnicas de **despliegue continuo (CD)** para minimizar el tiempo entre desarrollo y disponibilidad. Durante el despliegue, se implementan medidas de **monitoreo** y **logging** para supervisar rendimiento y detectar problemas en tiempo real.

#### Mantenimiento

Incluye **monitoreo continuo**, **corrección de errores** y **actualización de funcionalidades** basadas en retroalimentación de usuarios. Se gestionan incidencias y solicitudes de mejora de manera ágil, revisando periódicamente el código y la arquitectura para optimización. La documentación actualizada y la capacitación continua del equipo son esenciales para mantener la calidad y coherencia del sistema.

### Herramientas Utilizadas

Diversas herramientas se integran para optimizar cada fase del desarrollo:

#### GitHub

Plataforma principal para **control de versiones**, gestión de código fuente y colaboración del equipo. Utiliza ramas específicas para desarrollo y producción, siguiendo buenas prácticas. Recientemente, se renombró la rama `develop` a `main` y se eliminó `master` para alinearse con convenciones modernas e inclusividad. Las **pull requests** facilitan revisiones de código por pares, asegurando calidad antes de integrar cambios al código principal.

#### GitHub Actions

Automatiza flujos de trabajo de **integración y despliegue continuo (CI/CD)**. Configura pipelines que ejecutan pruebas automatizadas, compilan código y despliegan la aplicación eficientemente. Se integra con otras herramientas para personalización avanzada, reduciendo errores humanos y acelerando desarrollo y despliegue.

#### Render

**Render** es la plataforma utilizada para simplificar el despliegue de aplicaciones en entornos consistentes y reproducibles. Proporciona un flujo de trabajo unificado que permite desplegar la aplicación directamente desde el repositorio de código, asegurando que se ejecuta de manera idéntica en diferentes entornos. Render automatiza el proceso de configuración y escalado del entorno, eliminando la necesidad de gestionar manualmente servidores o infraestructura, y facilitando la colaboración al ofrecer un entorno homogéneo para desarrollo, pruebas y producción.

#### Pytest

Framework para **pruebas automatizadas**, soportando pruebas unitarias, de integración y funcionales. Facilita una cobertura completa que mejora la calidad del código y detecta errores tempranamente. Su flexibilidad y variedad de plugins permiten integración y personalización según necesidades del proyecto.

#### SonarCloud

Realiza **análisis estático del código**, identificando vulnerabilidades, bugs y malas prácticas. Proporciona informes y métricas sobre la salud del código, permitiendo al equipo detectar y corregir problemas proactivamente. Integrado con GitHub Actions, ejecuta análisis automáticamente con cada cambio de código, manteniendo altos estándares de calidad.

#### Zenodo (en nuestro caso Fakenodo)

Plataforma para **preservación y compartición de datos científicos**, almacenando modelos UVL con **DOI** (Digital Object Identifier). Mejora la citabilidad y acceso a modelos, facilitando su referencia en trabajos académicos y aumentando visibilidad y reutilización. Garantiza almacenamiento a largo plazo y accesibilidad segura, cumpliendo con estándares de apertura y transparencia.

#### Flamapy

Plataforma modular para **análisis de modelos de características**, permitiendo validación, configuración y optimización de modelos UVL. Proporciona una interfaz intuitiva y funcionalidades avanzadas que apoyan al equipo de desarrollo y usuarios finales, integrándose con otras herramientas del stack tecnológico para gestionar eficientemente los modelos.

### Ejemplo de Implementación de un Cambio

#### Propuesta de Cambio: Cambiar el texto a negrita

**Objetivo:** Se propone realizar un cambio menor en la línea 9 del archivo `choco-hub-1/app/modules/public/templates/public/index.html` para que todo el texto aparezca en negrita. Este cambio se enfoca en el proceso de evolución y gestión de la configuración. Este cambio se explica más en detalle en la sección de _Ejercicio de propuesta de cambio_.

### Beneficios del Enfoque Adoptado

El enfoque basado en metodologías ágiles y herramientas especializadas aporta múltiples beneficios al desarrollo de choco-hub-1:

1. **Flexibilidad y Adaptabilidad:** Permite al equipo responder rápidamente a cambios en requisitos y prioridades, adaptándose a necesidades emergentes sin perder foco en los objetivos principales.
2. **Calidad del Software:** Pruebas automatizadas, análisis estático de código y revisiones por pares aseguran altos estándares de calidad, minimizando errores y vulnerabilidades.
3. **Colaboración Eficiente:** Herramientas como GitHub facilitan comunicación y colaboración, promoviendo cohesión y eficiencia en el desarrollo.
4. **Automatización de Procesos:** GitHub Actions reduce tiempo dedicado a tareas repetitivas y minimiza errores humanos, acelerando el ciclo de desarrollo y despliegue.
5. **Escalabilidad y Mantenibilidad:** Arquitectura modular y uso de contenedores aseguran que el sistema pueda escalar eficientemente y que el mantenimiento sea manejable, permitiendo futuras expansiones y mejoras sin comprometer estabilidad.
6. **Retroalimentación Continua:** Recopilación y análisis constante de retroalimentación de usuarios permiten al equipo identificar áreas de mejora y ajustar la dirección del desarrollo según necesidades reales, aumentando satisfacción y adopción de la plataforma.
7. **Preservación y Compartición de Datos:** Uso de Zenodo (en nuestro caso Fakenodo) para preservación y compartición de modelos UVL asegura accesibilidad y citabilidad, promoviendo transparencia y facilitando colaboración con otros investigadores y desarrolladores.

### Desafíos y Soluciones

Durante el desarrollo de choco-hub-1, el equipo ha enfrentado diversos desafíos:

1. **Gestión de la Complejidad de los Modelos UVL:** Los modelos UVL son altamente complejos. Se diseñó una arquitectura modular que descompone los modelos en componentes manejables y reutilizables, facilitando análisis y optimización.
2. **Integración de Herramientas Diversas:** Integrar múltiples herramientas puede ser complicado. Se optó por plataformas compatibles y bien documentadas, como GitHub y Render, que facilitan integración y automatización de flujos de trabajo.
3. **Mantenimiento de la Calidad del Código:** A medida que el proyecto crece, mantener la calidad del código es más desafiante. El uso de SonarCloud y revisiones de código rigurosas ayudan a identificar y corregir problemas antes de integrar cambios al código principal.
4. **Escalabilidad del Sistema:** Asegurar que la plataforma maneje un aumento en la cantidad de modelos y usuarios requiere planificación cuidadosa y tecnologías escalables.
5. **Gestión de la Retroalimentación de Usuarios:** Recopilar y analizar retroalimentación de usuarios efectivamente es crucial. Se implementaron mecanismos estructurados para recoger comentarios y un equipo dedicado a analizar y priorizar mejoras basadas en esta retroalimentación.

### Conclusión

El proyecto **choco-hub-1** de DiversoLab representa un esfuerzo significativo en la gestión y análisis de modelos de características utilizando el formato UVL. A través de un proceso de desarrollo estructurado basado en metodologías ágiles y respaldado por herramientas especializadas, el equipo ha construido una plataforma robusta, escalable y centrada en el usuario. La implementación de funcionalidades adicionales, como la capacidad de calificación y comentarios, demuestra la capacidad del equipo para responder efectivamente a las necesidades de los usuarios y mejorar continuamente el sistema.

La combinación de una **arquitectura modular**, **prácticas de desarrollo de alta calidad** y una **cultura de colaboración y mejora continua** posiciona a choco-hub-1 como una herramienta valiosa en la gestión de modelos de características. Mirando hacia el futuro, el proyecto está bien encaminado para seguir evolucionando, incorporando nuevas tecnologías y funcionalidades que aumenten su utilidad y relevancia en un entorno tecnológico en constante cambio.

### Entorno de desarrollo 
El entorno de desarrollo utilizado en ch0cohub/choco-hub-1 está cuidadosamente configurado para facilitar el desarrollo, despliegue y colaboración. A continuación, se presenta una descripción detallada de los componentes, herramientas y pasos necesarios para configurar y ejecutar el sistema al completo.
Herramientas y Tecnologías Utilizadas

El sistema está desarrollado principalmente con Python. Este lenguaje se seleccionó por su flexibilidad y su ecosistema maduro, adecuado para realizar análisis y manipulación de modelos. Las versiones de Python utilizadas están documentadas en los archivos del proyecto y se pueden gestionar mediante virtual environments para evitar conflictos entre dependencias.

Para garantizar consistencia en todos los entornos, se utilizan Docker y archivos de configuración específicos como .env.docker.example y .env.local.example. Docker proporciona contenedores que incluyen todas las dependencias y configuraciones del sistema, garantizando que el proyecto pueda ser ejecutado en cualquier máquina sin problemas de compatibilidad.

Adicionalmente, se implementaron flujos de trabajo mediante GitHub Actions para la integración y el despliegue continuo (CI/CD). Estos flujos permiten automatizar tareas críticas como la ejecución de pruebas, validación del código y despliegue en plataformas como Render.
Instalación del Sistema y Subsistemas Relacionados

Para instalar y ejecutar el sistema, es necesario seguir una serie de pasos:

    Requisitos Previos
    Antes de comenzar, asegúrate de tener instaladas las siguientes herramientas:
        Python 3.8+: La versión recomendada del lenguaje de programación.
        Docker y Docker Compose: Herramientas para la creación y administración de contenedores.
        Git: Para clonar y gestionar el repositorio del proyecto.

    Clonación del Repositorio
    Clona el proyecto desde GitHub:

git clone https://github.com/ch0cohub/choco-hub-1.git
cd choco-hub-1

Creación del Entorno Virtual
Se recomienda el uso de un entorno virtual de Python para instalar las dependencias sin interferir con otras configuraciones.

python3 -m venv venv
source venv/bin/activate  # En sistemas UNIX
venv\Scripts\activate     # En Windows

Instalación de Dependencias
Las dependencias necesarias para ejecutar el sistema están definidas en requirements.txt. Instálalas con el siguiente comando:

pip install -r requirements.txt

Configuración del Entorno
Configura las variables de entorno usando los archivos de ejemplo proporcionados en el proyecto. Copia uno de los archivos .env según el entorno deseado:

cp .env.docker.example .env

Ejecución con Docker
Para garantizar que todo funcione correctamente, se utiliza Docker Compose para construir y ejecutar el proyecto. Este proceso creará los contenedores necesarios para el sistema.

docker-compose up --build

Ejecución Local
Si prefieres ejecutar el sistema localmente sin contenedores, puedes utilizar directamente el servidor de desarrollo de Python:

    python app/main.py

Entorno de Desarrollo y Equipos de Trabajo

El proyecto permite flexibilidad para que cada miembro del equipo utilice su entorno de desarrollo preferido. Algunos miembros han utilizado entornos como VS Code o PyCharm debido a su soporte robusto para Python y herramientas de integración con Docker y Git. Para proyectos más complejos, se ha empleado Vagrant para crear máquinas virtuales con configuraciones predefinidas.

Los flujos de trabajo automatizados con GitHub Actions facilitan la colaboración, ya que se ejecutan pruebas automáticamente y se validan los nombres de las ramas al hacer push al repositorio. Herramientas como SonarCloud también se integran para garantizar la calidad del código y detectar posibles vulnerabilidades. 

## Ejercicio de propuesta de cambio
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

Al hacer un commit a main aceptando la solicitud de cambio se desencadena la ejecución de diferentes workflows de CI y CD, entre ellos uno que envía a ch0cohub2 una petición de cambio con la ultima actualización de main y otro que genera un versionado, por defecto será un patch

Por último se borrará la rama utilizada para introducir el cambio.


### Conclusiones y trabajo futuro
Durante el transcurso de esta asignatura, hemos aprendido conceptos muy relevantes para la práctica de la ingeniería de software. En primer lugar, hemos aprendido a trabajar colaborativamente, algo que realmente es desafiante ya que involucra trabajar tanto con complejos factores humanos, como tecnológicos. En cuanto al primer punto, todos en mi grupo hemos aprendido de forma práctica el valor de las conocidas como "soft skills". Tras la finalización de este proyecto, hemos podido acercarnos a este campo en principio tan técnico, desde una perspectiva diferente. Al final del día, las personas no son máquinas, y por ende están sujetas a condiciones personales y emocionales muy variables, por lo que es importante demostrar un alto grado de empatía con ellas. Asimismo, la capacidad de liderazgo y de cohesión de grupo son factores fundamentales para la adecuada compleción de un proyecto, ya no solo ingenieril, sino también de otras áreas.

En cuanto a los desafíos de carácter tecnológico, el hecho de que hay tantas personas, y en 2 grupos, hacen de la integración una tarea sin duda alguna compleja. Adicionalmente, nos hemos tenido que formar en un amplio conjunto de tecnologías, tanto de desarrollo como de control de versiones, empezando por todo un sistema operativo (GNU/Linux) ya que, para muchos, era la primera vez usándolo. Para todos, esta fue una perfecta oportunidad para aprender un framework potente, que es considerado estándar de industria, como es Flask. En mi caso, aproveché personalmente la asignatura para aprender a usar vim y hacer algunas contribuciones a la wiki, inspirado por la filosofía open source. Otros compañeros optaron por aprender una versión distinta de GNU/Linux de la propuesta por los profesores. En general, considero que es positivo que los miembros de mi grupo hayan ido más allá de la asignatura, y hayan tomado la oportunidad de incrementar su desarrollo personal. Asimismo, hemos podido contrastar que un ordenador es una máquina sumamente compleja, que es un ecosistema en continuo cambio y que la reproducibilidad del software, tanto cuando este funciona como cuando no, es realmente uno de los conceptos claves de esta disciplina. También hemos aprendido la importancia de la aplicación de patrones, estándares y, en general, buenas prácticas que ayudan a la homogeneización del código, algo que propicia la mantenibilidad y escalabilidad del mismo, así como a su interpretación por el resto de miembros del equipo.

Haciendo retrospectiva, somos conscientes de que no siempre pudimos aplicar la metodología de integración continua propuesta por Martin Fowler, aunque estamos contentos y satisfechos con nuestro trabajo, ya que sabemos que todos nosotros dimos en cada momento lo mejor de nosotros mismos, y al final, solo somos estudiantes que están en el proceso de dar sus primeros pasos en la larga travesía que es una carrera de ingeniería, y que en cada momento intentaron llevar a cabo las tareas de la forma que humildemente consideramos más adecuada. Por otra parte, y como he mencionado anteriormente, han surgido una serie de circunstancias personales, desde personas que tenían un trabajo de prácticas de forma paralela al transcurso del cuatrimestre académico, como personas que se dedicaron en cuerpo y alma a la organización de las jornadas Innosoft.

De cualquier forma, si tuviera que destacar algo de lo que me siento particularmente orgulloso acerca de la metodología de trabajo de mi grupo, es el espíritu inquebrantable de solidaridad y hermandad que en todo momento estuvo presente entre nosotros, y que claramente fue clave para llegar al resultado que mostramos hoy, un proyecto funcional donde todos los work items brillan por sí mismos, y que es el fruto de todos estos meses de esfuerzo, y durante el que, en ocasiones, por qué no decirlo, no veíamos la luz al final del túnel.

Antes de terminar, me gustaría proponer una serie de mejoras que, teniendo todo el conocimiento acumulado a día de hoy, podríamos haber hecho desde el principio. No me atormenta este pensamiento, ya que, fuera de las asignaturas, en la vida en general, se necesita de experiencia práctica para realmente obtener conocimiento que nos prevenga de tropezar con la misma piedra en el futuro. Creo que deberíamos haber desarrollado una comunicación más intensiva y persistente con el grupo con el que estamos colaborando. En mi opinión, esto habría evitado ciertos problemas de naturaleza técnica que sucedieron en ocasiones al fusionar cambios de ambos repositorios. Por último, desde mi punto de vista, considero que en más de una ocasión pecamos de apatía, y no siempre se realizó en el momento el trabajo, sino que se aplazó en el tiempo, lo cual originó a su vez algunas contrariedades.

Deseo finalizar esta sección con una mirada esperanzadora hacia el futuro. En mi grupo, somos una miscelánea de individuos con objetivos, experiencias y formas de ser muy diversas. No obstante, tenemos algo en común, y es que nadie sabe que le deparará el destino. Actualmente estamos terminando el último curso de el grado, posteriormente algunos se embarcarán en la aventura de la vida laboral; mientras que otros proseguirán realizando estudios. Estoy seguro que con los valores y aptitudes que hemos aprendido a lo largo de estos 4 largos y dificultosos años, podremos lograr un impacto positivo en la vida de las personas, que es al fina y al cabo el por qué estamos aquí. Creo por ello que está plantada en cada uno de nosotros una semilla muy potente de evolución y desarrollo personal, que es capaz de dar grandes frutos.
