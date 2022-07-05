<p align="center">
  <img width="160" height="150" src="https://i.imgur.com/CbEoRoI.png">

## Índice 
1. [Tecnologías](#1-tecnologías)

   i. [React Native](#i-react-native)

   ii. [Python](#ii-python)

   iii. [Git](#iii-git)

   iv. [VS Code](#iv-vs-code)

2. [Librerías necesarias](#2-librerías-necesarias)

   i. [Leaflet](#i-leaflet)

   ii. [Tailwind CSS](#ii-tailwind-css)


3. [Manejo de Errores](#3-manejo-de-errores)
4. [Licencia](#4-licencia)


***

# 1. Tecnologías
## i. React Native
<p align="center">
  <img width="160" height="150" src="https://d33wubrfki0l68.cloudfront.net/554c3b0e09cf167f0281fda839a5433f2040b349/ecfc9/img/header_logo.svg">

El proyecto Sspas es trabajado con React native; el cual es un framework que permite la creación de aplicaciones reales nativas para iOS y Android, basado en la librearía de JavaScript React para la creación de componentes visuales, es decir, en lugar de desarrollar una aplicación web híbrida, lo que se obtiene como resultado es una aplicación real nativa.

Las aplicaciones creadas con React se componen de 3 elementos principalmente:

* Código nativo: Un proyecto de React puede contener código nativo en combinación con el código de JavaScript, es decir, si se esta desarrollando una app para Android se podría tener código de JAVA aparte del proyecto de JavaScript.

* JavaScriptCore VM: Las aplicaciones de React utilizan JavaScriptCore, el motor de ejecución de JavaScript de Safari para ejecutar el código de JavaScript de la aplicación, esto significa que el código de JavaScript no será compilado, si no que será ejecutado como JavaScript dentro de la aplicación.

* React Native Bridge: El React Native Bridge es un puente que se encarga de comunicar el código de la máquina virtual de JavaScript con el código nativo y las APIs nativas de la plataforma en la que se ejecuta la aplicación en la que estemos trabajando.

Para obtener más información sobre React Native puede visitar su página web: [https://reactnative.dev/](https://reactnative.dev/)


## ii. Python
<p align="center">
  <img width="160" height="150" src="https://upload.wikimedia.org/wikipedia/commons/c/c3/Python-logo-notext.svg">

El backend del proyecto SSpas se utilizo el lenguaje de programacion Python.

Python es un lenguaje multiplataforma de código abierto y, por lo tanto, gratuito, lo que permite desarrollar software sin límites. Python facilita trabajar con inteligencia artificial, big data, machine learning y data science, entre muchos otros campos. 

Algunas caracteristicas de Pyton son:

* Propósito general: Se pueden crear todo tipo de programas.

* Multiplataforma: Originalmente se desarrolló para Unix, aunque cualquier sistema es compatible con el lenguaje siempre y cuando exista un intérprete programado para él.

* Interpretado: No se debe compilar el código antes de su ejecución.

* Interactivo: Dispone de un intérprete por línea de comandos en el que se pueden introducir sentencias, cada sentencia se ejecuta y produce un resultado visible.

* Orientado a Objetos: La programación orientada a objetos está soportada en Python y ofrece en muchos casos una manera de crear programas con componentes reutilizables.

* Funciones y librerías: Dispone de muchas funciones incorporadas en el propio lenguaje, además existen muchas librerías se pueden importar en los programas.

Para obtener más información sobre Python puede visitar su página web: [https://www.python.org/](https://www.python.org/)

## iii. Git
<p align="center">
  <img width="160" height="150" src="https://rubygarage.github.io/assets/images/git/basics/logo.svg">

Para el manejo de veriones del proyecto se hizo uso de Git.

Git es el sistema de control de versiones moderno más utilizado del mundo. Git es un proyecto de código abierto maduro y con un mantenimiento activo que desarrolló originalmente Linus Torvalds. Un gran número de proyectos dependen de Git para el control de versiones, incluidos proyectos comerciales y de código abierto. Git funciona a la perfección en una amplia variedad de sistemas operativos e IDE.

Presenta una arquitectura distribuida, es un ejemplo de DVCS (sistema de control de versiones distribuido), en lugar de tener un único espacio para todo el historial de versiones del software,en Git, la copia de trabajo del código de cada desarrollador es también un repositorio que puede albergar el historial completo de todos los cambios.

Además de contar con una arquitectura distribuida, Git se ha diseñado teniendo en cuenta el rendimiento, la seguridad y la flexibilidad.

* Rendimiento: Las características de rendimiento de Git son muy sólidas en comparación con muchas otras alternativas; los nuevos cambios, la ramificación, la fusión y la comparación de versiones se han optimizado en favor del rendimiento. Los algoritmos implementados en Git aprovechan el conocimiento sobre los atributos comunes de los auténticos árboles de archivos de código fuente, cómo suelen modificarse con el paso del tiempo y cuáles son los patrones de acceso.

* Seguridad: Git se ha diseñado con la principal prioridad de conservar la integridad del código fuente. El contenido de los archivos y las verdaderas relaciones entre estos y los directorios, las versiones, las etiquetas y las confirmaciones, están protegidos con un algoritmo de hash criptográficamente seguro llamado "SHA1". De este modo, se salvaguarda el código y el historial de cambios frente a las modificaciones accidentales y maliciosas, y se garantiza que el historial sea totalmente trazable.

* Flexibilidad: Git es flexible en varios aspectos, en la capacidad para varios tipos de flujos de trabajo de desarrollo no lineal, en su eficiencia en proyectos tanto grandes como pequeños y en su compatibilidad con numerosos sistemas y protocolos.


Para obtener más información sobre Git puede visitar su página web: [https://git-scm.com/](https://git-scm.com/)

## iv. VS Code
<p align="center">
  <img width="160" height="150" src="https://upload.wikimedia.org/wikipedia/commons/9/9a/Visual_Studio_Code_1.35_icon.svg">


El editor de código que se utilizo para el proyecto fue VS Code.

Visual Studio Code (VS Code) es un editor de código fuente desarrollado por Microsoft, es software libre y multiplataforma, está disponible para Windows, GNU/Linux y macOS. VS Code tiene una buena integración con Git, cuenta con soporte para depuración de código, y dispone de un sinnúmero de extensiones, que dan la posibilidad de escribir y ejecutar código en cualquier lenguaje de programación.

Algunas características de VS Code son:

* Multiplataforma: Visual Studio Code está disponible para Windows, GNU/Linux y macOS.

* IntelliSense: Esta característica está relacionada con la edición de código, autocompletado y resaltado de sintaxis, lo que permite ser más ágil a la hora de escribir código, proporciona sugerencias de código y terminaciones inteligentes en base a los tipos de variables, funciones, entre otros. Con la ayuda de extensiones se puede personalizar y conseguir un IntelliSense más completo para cualquier lenguaje.

* Depuración: VS Code incluye la función de depuración que ayuda a detectar errores en el código, de esta manera, se evita el tener que revisar línea por línea para encontrar errores. VS Code también es capaz de detectar pequeños errores de forma automática antes de ejecutar el código o la depuración como tal.

* Control de versiones: VS Code tiene compatibilidad con Git, por lo que se puede revisar diferencias o lo que se hace con git diff, organizar archivos, realizar commits desde el editor, y hacer push y pull desde cualquier servicio de gestión de código fuente (SMC).

* Extensiones: Las extensiones permiten personalizar y agregar funcionalidad adicional de forma modular y aislada, algunos casos donde se puede usar extensiones son: para programar en diferentes lenguajes, agregar nuevos temas al editor, y conectar con otros servicios. Las extensiones no afectan en el rendimiento del editor, ya que se ejecutan en procesos independientes.

Para obtener más información sobre VS Code puede visitar su página web: [https://code.visualstudio.com/](https://code.visualstudio.com/)

# 2. Librerías necesarias
## i. Leaflet
<p align="center">
  <img width="260" height="150" src="https://leafletjs.com/docs/images/logo.png">

Leaflet es la principal biblioteca JavaScript de código abierto para mapas interactivos compatibles con dispositivos móviles. Con un peso aproximado de 42 KB de JS , tiene todas las características de mapeo que la mayoría de proyectos necesitan.

Leaflet está diseñado teniendo en cuenta la simplicidad , el rendimiento y la facilidad de uso, funciona de manera eficiente en todas las principales plataformas móviles y de escritorio, se puede ampliar con complementos, tiene una API fácil de usar y bien documentada, así como un código fuente simple y legible.

Algunas caracteríticas de Leaflet son:

* Capas fuera de la caja: Capas de teselas, WMS Marcadores, ventanas emergentes, Capas vectoriales (polilíneas, polígonos, círculos, rectángulos),
superposiciones de imágenes, GeoJSON.

* Funciones de personalización: Ventanas emergentes y controles de CSS3 puro para cambiar el estilo fácilmente, marcadores basados ​​en imágenes y HTML,
nua interfaz simple para capas y controles de mapas personalizados, proyecciones de mapas personalizados, potentes instalaciones de programación orientada a objetos para ampliar las clases existentes.

* Controles de mapa:Botones de acercamiento, atribución, conmutador de capa, escala.

* Funciones de interacción: Arrastre paneo con inercia, Zoom de la rueda de desplazamiento, Pinch-zoom en el móvil, ampliar con doble clic, Zoom al área (shift-drag), navegación por teclado, eventos (clic, mouseover, entre otros), arrastrar marcador.

* Compatibilidad con navegador: Escritorio, Cromo, Firefox, Safari 5+, Ópera 12+, IE 7–11, Borde.

* Características visuales: Animación de zoom y panorámica, Animación de desvanecimiento de mosaicos y ventanas emergentes, diseño predeterminado muy agradable para marcadores, ventanas emergentes y controles de mapa, soporte de resolución de retina.

* Características de rendimiento: La aceleración de hardware en dispositivos móviles lo hace sentir tan fluido como las aplicaciones nativas
Utilizando las funciones de CSS3 para hacer que la panorámica y el zoom sean realmente fluidos, la representación inteligente de polilíneas/polígonos con recorte dinámico y simplificación lo hace muy rápido, sistema de construcción modular para omitir funciones que no necesita, toque la eliminación de retraso en el móvil.

* Móvil: Safari para iOS 7+, Chrome para móviles, Firefox para móvil, IE10+ para dispositivos Win8.

* Varios: Extremadamente ligero, sin dependencias externas.

![mapa](https://raw.githubusercontent.com/javierbeltran425/sspas-frontend/main/Images/Mapa.png)

Para obtener más información sobre Leaflet puede visitar su página web:  [https://leafletjs.com/](https://leafletjs.com/)

## ii. Tailwind CSS
<p align="center">
  <img img width="160" height="150" src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/d5/Tailwind_CSS_Logo.svg/2048px-Tailwind_CSS_Logo.svg.png">

Tailwind CSS es un framework CSS que permite un desarrollo ágil, basado en clases de utilidad que se pueden aplicar con facilidad en el código HTML y unos flujos de desarrollo que permiten optimizar mucho el peso del código CSS.Tailwind CSS es una potente herramienta para el desarrollo frontend, está dentro de la clasificación de los frameworks CSS o también llamados frameworks de diseño y permite a los desarrolladores y diseñadores aplicar estilos a los sitios web de una manera ágil y optimizada.

Algunas ventajas de usar Tailwind CSS son:

* Altamente personalizable: Es framework altamente personalizable, aunque viene con una configuración predeterminada, es simple sobre-escribirla gracias al fichero de configuración "tailwind.config.js", este archivo de configuración permite una fácil personalización de paletas de colores, estilizado, espaciado, temas, entre otrs.

* Patrones de utilidad comunes: La disponibilidad de patrones de utilidad comunes resuelve numerosos problemas como especificar clases, organizarlas, ponerlas en cascada y mucho más, las clases de utilidades simplifican el proceso de creación de componentes personalizados; puede aplicar la función theme() para extraer valores de los archivos de configuración.

![Página inicio](https://raw.githubusercontent.com/javierbeltran425/sspas-frontend/main/Images/Inicio.png)

Para obtener más información sobre Tailwind CSS puede visitar su página web: [https://tailwindcss.com/](https://tailwindcss.com/)

# 3. Manejo de Errores
<p align="center">
  <img width="360" height="150" src="https://csl.com.co/wp-content/uploads/2020/10/sonar.png">

Para el manejo de errores del proyecto se utilizó SonarQube.

SonarQube es una plataforma de código abierto para la inspección continua de la calidad del código a través de diferentes herramientas de análisis  de código fuente, proporciona métricas que ayudan a mejorar la del calidad del código permitiendo a los equipos de desarrollo hacer seguimiento y detectar errores y vulnerabilidades de seguridad para mantener el código limpio.

Es una herramienta esencial para la fase de testing y auditoría de código y se considera perfecta para guiar a los equipos de desarrollo durante las revisiones de código, también oporta una etapa de inspección continua. SonarQube está escrito en Java, pero puede analizar y administrar código de 29 lenguajes de programación importantes, incluidos c / c ++, PL / SQL, Cobol, Python, entre otros, a través de conjuntos de reglas incorporados que pueden ser ampliados con varios complementos.

Algunas caracteríticas de SonarQube son:

* Admite los lenguajes de programación más populares como Java, C / C ++, Objective-C, C #, PHP, Flex, Groovy, JavaScript, Python, PL / SQL, COBOL, etre otros.

* Realiza revisiones automáticas con análisis de código detectando problemas que afectan la calidad del código.

* Facilita informes ofreciendo información objetiva de la calidad actual de los proyectos utilizando métricas y gráficos de prueba de calidad avanzados, esto incluye datos sobre código duplicado, estándares de codificación, pruebas unitarias, cobertura de código, complejidad del código, errores potenciales, comentarios, diseño y arquitectura.

* Se integra con toda la cadena de herramientas de DevOps, ayudando al flujo de trabajo productivo, incluidos los sistemas de compilación, los motores de CI, utilizando webhooks y su RestAPI integral.

* Es ampliable con el uso de complementos.

<p align="center">
  <img width="800" height="550" src="https://raw.githubusercontent.com/javierbeltran425/sspas-frontend/main/Images/errores2.png">

![Errores](https://raw.githubusercontent.com/javierbeltran425/sspas-frontend/main/Images/Errores.png)

Para obtener más información sobre SonarQube puede visitar su página web: [https://www.sonarqube.org/](https://www.sonarqube.org/)


# 4. Licencia
<p align="center">
  <img width="360" height="150" src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/93/GPLv3_Logo.svg/1200px-GPLv3_Logo.svg.png">

Luego de reuniones con los equipos de trabajo involucrados en este proyecto se tomo la decisión de Licenciar el proyecto bajo la Licencia GPL v3.

El proyecto GNU, fundado en 1983 por Richard M. Stallman tiene por objetivo construir un entorno informático completamente libre. El "arma" usada para obtener esa conquista no es un programa informático, sino una pieza de texto jurídico, una licencia de software que se ha convertido en algo así como la constitución básica del movimiento denominado “copyleft“, porque el caballo de batalla en todo esto son los por todos conocidos copyright (derechos de autor). Todo software está bajo copyright desde el momento de su publicación. El software libre no es la excepción. El software es libre porque quien tiene el copyright decide publicarlo bajo una licencia que lo hace libre. Se trata pues de una cuestión jurídica, no de programación. Esa es la razón de ser de la Licencia Pública General de GNU, una licencia pensada para otorgar las libertades de usar los programas con cualquier propósito, estudiar cómo funcionan, adaptarlos a las propias necesidades, copiarlos sin limite alguno, mejorarlos y distribuir las mejoras. La única condición esencial de la licencia, es que al redistribuir el programa o sus obras derivadas, siga siendo libre. 

¿Por qué una versión 3 de GPL?
El motivo principal es que hoy existen una serie de amenazas que ponen en riesgo la libertad que no existían o eran muy incipientes en el momento de publicación de la GPLv2 y que por lo tanto no están contempladas en ella. Por otro lado, la comunidad de Software Libre ha crecido enormemente desde aquellos primeros años. La misión de GPLv3 es la misma que la de sus predecesoras: Preservar la Libertad.

Principales cambios: 

En la GPLv3 hay tres áreas de cambios importantes según el mismo Stallman, una se refiere a la Tivoización, otra tiene relación con las patentes de software y la otra está vinculada a la compatibilidad con otras licencias de Software Libre.

* Evitando la tivoización: Tivoización, es un término acuñado por los creadores de GPL. Tivo es un sistema de grabación digital de televisión que ejecuta software bajo GPL- por supuesto, libre.- Tivo cumple con las especificaciones de la licencia, sin embargo, se las ha ingeniado para impedir el ejercicio de algunas libertades, aún sin violar la licencia. Eso es lo que se llama tivoización. GPLv3 tuvo, desde el inicio de la discusión, un foco importante en la resolución del problema de los DRM, sistemas de gestión digital de restricciones diseñados para limitar lo que las personas pueden hacer con sus entornos informáticos. Estos sistemas se están popularizando masivamente y ya casi es imposible conseguir reproductores digitales de música, teléfonos móviles o sistemas de grabación digital que no los contengan. Por otro lado, saltarlos se está convirtiendo en una acción ilegal en muchos países (la Digital Millenium Copyright Act de los EEUU es la legislación bandera en este campo). La nueva versión de la licencia asegura que las personas puedan remover estas limitaciones sin tener riesgos legales. GPL v3 no prohibe los DRM ni el desarrollo de ninguna otra aplicación de esa naturaleza. Simplemente asegura la libertad de removerlos mediante un mecanismo jurídico que literalmente limita la “tivoización”.

* Patentes y licencias: El otro gran tema que aborda la GPLv3 es el de las patentes de software. Los programas de computadora están cubiertos por copyright en todo el mundo, sin embargo, en algunos países, especialmente Japón y EEUU, se ha vuelto posible registrar ideas implementadas en software bajo el sistema de patentes. Así, no sorprende encontrar en esos países patentes sobre el doble click o sobre algún algoritmo matemático específico. La GPLv3 enfoca este problema considerando que la única forma de asegurar la libertad es aboliendo las patentes de software donde ya están implementadas y evitando que se implementen en aquellos países donde aún no existe ese problema.

A diferencia de la GPLv2, la GPLv3 contiene una licencia explícita de patentes que intenta proteger al usuario de las consecuencias de los acuerdos entre los titulares de patentes y los licenciatarios de la GPL.

* Compatibilidad entre licencias: Con la GPLv3 se puede combinar el código publicado bajo la otra licencia con el código publicado bajo la GPL de GNU en un programa más amplio. Todas las versiones de la GPL de GNU permiten efectuar tal combinación de forma privada; también permiten la distribución de dichas combinaciones siempre que éstas se publiquen bajo la GPL de GNU. La otra licencia es compatible con la GPL si también lo permite.

La GPLv3 es compatible con más licencias que la GPLv2; le permite efectuar combinaciones con código que tenga determinados requisitos adicionales que no figuran en la propia GPLv3.

<p align="center">
  <img width="460" height="350" src="https://raw.githubusercontent.com/javierbeltran425/sspas-frontend/main/Images/Gplv3.png">

<p align="center">
  <img width="760" height="450" src="https://raw.githubusercontent.com/javierbeltran425/sspas-frontend/main/Images/1Gplv3.png">

Para obtener más información sobre La licencia GPL v3 puede visitar su página web: [https://www.gnu.org/licenses/gpl-3.0.html](https://www.gnu.org/licenses/gpl-3.0.html)