# DOCUMENTACIÓN DEL PROYECTO	
## Decide-Moltres-Visualización

* Grupo 1
* ID de opera: 152
* Curso escolar: 2019/2020
* Asignatura: Evolución y gestión de la configuración
* Milestone en el que se entrega la documentación: M3

## Miembros del grupo

* Dorante Cardoso, Marta - 8
* Garrido López,  Belén - 8
* Piñero Pastor, María de Gracia - 8
* Portillo Jurado, Ezequiel - 10
* Rodriguez Díaz, Alejandro - 9

## Enlaces de interés

### [Repositorio del código](https://github.com/decide-moltres/decide-visualizacion)

### [Sistema desplegado](https://decide-moltres-visualizacion.herokuapp.com)

**user admin:** visualizacion

**contraseña admin:** visualizacion

## Índice   
1. [Resumen ejecutivo](#id1)

1.1 [Indicadores del proyecto](#id2)

1.2 [Integración con otros equipos](#id3)

2. [Descripción del proyecto](#id4)

3. [Visión global del proceso de desarrollo](#id5)

4. [Gestión de incidencias](#id6)

5. [Entorno de desarrollo](#id7)

6. [Gestión del código fuente](#id8)

7. [Gestión de la construcción e integración continua](#id9)

8. [Gestión de liberaciones, despliegues y entrega](#id10)

9. [Ejercicio de propuesta de cambio](#id11)

10. [Conclusión y trabajo futuro](#id12)

## Resumen ejecutivo<a name="id1"></a>

Nuestro aporte dentro del proyecto Decide como módulo de visualización nace de la necesidad de tomar los datos obtenidos de módulos anteriores y mostrarlos de forma gráfica y agradable para que el usuario pueda disfrutar de una grata experiencia a la hora de utilizar la página web. Partiendo de esta premisa, nuestro objetivo ha sido en todo momento anteponer la simplicidad y la estética y así ofrecer una interfaz amigable. Los principales cambios que se podrán observar están relacionados con la creación de gráficas, la implementación de descarga de los datos de las votaciones, un css amigable, diferentes páginas informativas y de contacto para los usuarios, así como diferentes modos de visualización que permitirán al usuario mejorar su experiencia dependiendo de las necesidades. La página web estará disponible tanto en inglés como en español y será accesible desde diferentes dispositivos. 

### Indicadores del proyecto<a name="id2"></a>

![](https://fotos.subefotos.com/215a7788f03cd43ebe9b9ecb6f0c16bao.png)

Toda la información de la tabla se puede ver con más profundidad en el [siguiente enlace](https://github.com/decide-moltres/decide-visualizacion/graphs/contributors), además de la siguiente imagen. 

![](https://fotos.subefotos.com/c2faad61b2c81e5fbb055affc35de320o.png)

Para mas información acerca de las tareas asignadas a cada miembro puede acceder al [siguiente enlace](https://github.com/decide-moltres/decide-visualizacion/issues?utf8=%E2%9C%93&q=is%3Aissue+).

Para más información acerca de las horas dedicadas al proyecto se puede consultar la siguiente tabla en la que aparece un desglose de las horas invertidas en el proyecto:

![](https://fotos.subefotos.com/6f9a112ecad6cd83c71af5f44fbcf458o.png)

En la tabla puede verse la siguiente información sobre la contribución de cada miembro del equipo al proyecto:

* Commits: Commits hechos por cada miembro.
* LoC (Líneas de código): Líneas de código generadas por cada miembro.
* Test: Tests generados por cada miembro.
* Issues: Issues internas gestionadas por cada miembro del equipo.
* Incremento: Principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### Integración con otros equipos<a name="id3"></a>

A continuación se puede ver los equipos con los que hemos decidido integrarnos. Uno de los mayores problemas a los que nos hemos enfrentado es que al ser el módulo de visualización, dependíamos directamente de los datos que nos llegasen desde el módulo de postprocesado, por lo que el hecho de que en nuestro equipo no tuviésemos módulo de postprocesado nos restringía las posibilidades a la hora de trabajar, pues no obtenemos los datos de las votaciones. Aun así, decidimos integrarnos con todos los módulos posibles dentro del equipo de desarrollo Moltres, que son los siguientes:

[Cabina](https://github.com/decide-moltres/decide-cabina-angular), [Autenticación](https://github.com/decide-moltres/decide-Auth) y [Votación](https://github.com/decide-moltres/decide-votacion)

La integración se realizará mediante Pull-Requests al [repositorio general](https://github.com/decide-moltres/decide), dónde los diferentes módulos revisarán los cambios para asegurar el correcto funcionamiento. Como módulo de visualización les ofreceremos una forma de visualizar los datos de las votaciones de forma gráfica, sencilla y amigable, a la vez que obtener todos los datos de las votaciones mediante diferentes exportaciones.

## Descripción del proyecto<a name="id4"></a>

Decide es una plataforma de voto electrónica educativa que permite un voto seguro que cumpla garantías básicas como la anonimicidad y el secreto de voto. Al tratarse de un sistema educativo, el sistema intentará ser lo más sencillo posible, aunque ello implique que pueda llegar a ser menos eficiente. 

Para entender el proyecto primero hay que entender los subsistemas que lo componen. Decide está compuesto por diferentes subsistemas que son más o menos independientes entre sí y que se interconectan implementando una API concreta. A continuación definiremos brevemente los subsistemas de los que se compone: 

**Autenticación:** Subsistema que se encarga de la autenticación de los votantes. Este subsistema deberá asegurar que los votantes puedan votar correctamente o que no puedan votar más de una vez en la misma votación para asegurar la veracidad de la misma.

**Censo:** El censo es el grupo de personas que pueden votar en una votación. La tarea de este subsistema será gestionar el censo y así comprobar quién ha votado y quién no. 

**Votación:** El subsistema de votación se encarga de gestionar las votaciones del sistema. La creación, modificación o eliminación de las mismas. 

**Cabina:** La cabina de votación es la interfaz que permite el voto. Este subsistema se encarga de mostrar la interfaz que permite a un usuario votar de la manera más amigable y sencilla posible.

**Almacenamiento de votos (cifrado):** Este subsistema se encarga de asegurar que la votación sea segura a la hora de almacenarse en la base de datos, de tal forma que se pueda conocer quién ha realizado el voto per no qué ha votado.

**Recuento / MixNet:** Este subsistema se encarga de la parte criptográfica de una votación. La mixnet es una red de ordenadores que generarán una clave compartida para cifrar los votos. De esta manera sólo se podrá descifrar un voto cuando todas las autoridades se pongan de acuerdo, a la hora de hacer el recuento.

**Post-Procesado:** Este subsistema se encarga de procesar la lista de números obtenida después de realizar la votación y el recuento y traducirla a un resultado coherente con la votación. 

**Visualización:** Este subsistema se encarga de coger los datos obtenidos tras el post procesado y mostrarlos de una forma gráfica y entendible, mediante tablas, gráficas, o diferentes herramientas visuales. De la misma manera también tendrá que ofrecer la generación de informes de estos resultados.

Una vez explicados los diferentes subsistemas de forma funcional, vamos a proceder a entender cómo funcionan de forma técnica estos subsistemas y cómo se hace posible la integración de los mismos. 

Partimos de que Decide es un proyecto Django que estará dividido en sus apps (subsistemas y proyecto base), dónde todas las apps pueden ser remplazadas manualmente. Dentro de nuestro grupo de proyecto constabamos de los siguientes módulos con los que trabajar: Votación, Autenticación, Cabina, Censo y Visualización. Nuestro grupo se ha encargado de la visualización, tarea que ha sido completa debido a la falta de postprocesado. 
En primer lugar, para poder comenzar a trabajar y organizarnos se disponen de 3 repositorios diferentes. El primero es el repositorio base, con el código plano heredado de Decide. El segundo, el repositorio base del proyecto, en nuestro caso de nuestro equipo “DECIDE-MOLTRES”, dónde nos encontrábamos los módulos que he mencionado anteriormente. En este repositorio es dónde se llevará a cabo la integración continua con los otros módulos. Finalmente disponemos del repositorio del equipo de visualización, dónde se ha llevado a cabo todo el desarrollo de nuestro módulo por los diferentes miembros del equipo. 

Para ofrecer un punto de entrada conocido para todos los subsistemas existe el llamado gateway que no es más que una ruta disponible que redirigirá todas las peticiones al subsistema correspondiente, de tal forma que cualquier cliente que use la API no tiene por qué saber en qué servidor está desplegado cada subsistema.

**Cambios desarrollados por visualización durante el desarrollo del proyecto**

Cómo bien hemos mencionado anteriormente, el módulo de visualización se encarga de coger los datos obtenidos tras el post procesado y mostrarlos de una forma gráfica y entendible, mediante tablas, gráficas, o diferentes herramientas visuales. De la misma manera también tendrá que ofrecer la generación de informes de estos resultados. Es por ello que tras diferentes reuniones decidimos implementar los siguientes cambios al proyecto principal:

**1. Exportación de los resultados de la votación a PDF:** Se permite al usuario la opción de descargar los resultados de la votación que esté visualizando a formato PDF. Esto se hace de una forma sencilla y con una interfaz amigable a través de un botón. 

**2. Exportación de los resultados a PNG:** Se permite al usuario la opción de descargar los resultados de la votación que esté visualizando a formato PNG. Esto se hace de una forma sencilla y con una interfaz amigable a través de un botón.

**3. Exportación de los resultados a EXCEL:** Se permite al usuario la opción de descargar los resultados de la votación que esté visualizando a formato EXCEL. Esto se hace de una forma sencilla y con una interfaz amigable a través de un botón.

**4. Compartir los resultados a través de Twitter:** Se permite al usuario la opción de compartir los resultados de la votación a través de Twitter de forma sencilla a través de un botón.

**5. Compartir los resultados a través de Facebook:** Se permite al usuario la opción de compartir los resultados de la votación a través de Facebook de forma sencilla a través de un botón.

**6. Compartir los resultados a través de Reddit:** Se permite al usuario la opción de compartir los resultados de la votación a través de Reddit de forma sencilla a través de un botón.

**7. Implementación de gráficas:** Implementación de gráficas para la visualización de votos. Actualmente hemos implementado gráficas de barras y gráficas de donuts que permiten al usuario una visualización mucho más sencilla y agradable de los resultados de la votación. 

**8. Implementación de una página de ayuda “Contáctanos”:** creación de una página de ayuda para que los usuarios puedan fácilmente contactar con el equipo de desarrollo en caso de que necesiten ayuda. 

**9. Implementación de una página informativa “Sobre nosotros”:** creación de una página informativa con toda la información sobre DECIDE y sobre el equipo de desarrollo.

**10. Implementación de un modo de alto contraste:** Implementación visual de un modo para daltónicos en la aplicación. Este será accesible a través de un botón que permitirá mediante un simple click cambiar todos los colores y la estética de la página web para hacerla visible para daltónicos.

**11. Implementación de un modo oscuro:** Implementación visual de un modo oscuro para la página web. Este será accesible a través de un botón que permitirá mediante un simple click cambiar todos los colores y la estética de la página web para adaptarla a tonos más oscuros que permitirán que no dañe visualmente a los usuarios de noche, haciendo la experiencia de uso más grata. 

**12. Creación de CSS para la página de visualización:** Implementación completa para toda la página de un CSS que permita que la experiencia de usuario sea lo más grata posible. Gracias a este, se dispone de una interfaz amigable y agradable a la vista.

**13. Implementación de CSS responsive:** Implementación a mejorar. Se intenta hacer que la página sea lo más responsive posible con diferentes resoluciones y dispositivos. 

**14. Traducción de la aplicación Español-Inglés:** Traducción de toda la página al inglés para así facilitar a los usuarios un idioma internacional además del español.

## Visión global del proceso de desarrollo<a name="id5"></a>

A la hora de abordar el desarrollo del proyecto debemos diferenciar las diferentes fases que hemos seguido según el acuerdo de planificación que se elaboró de primera instancia. Para definir este proceso vamos a dividirlo en las diferentes etapas de las que se compone, explicando cada una de ellas y a su vez enlazándolas con la solución tecnológica utilizada para las mismas. 

1. **Reuniones:** Para comenzar el desarrollo del proyecto se plantean diferentes reuniones dónde se decidirán cuáles serán los incrementos que van a desarrollarse y la división de los mismos en tareas a ser asignadas a los diferentes miembros del equipo. Estas reuniones son de vital importancia, ya que todos los miembros deben asistir para ponerse de acuerdo en qué cosas serán posibles de realizar y cuales no, dependiendo del tiempo y de los recursos disponibles. Estas reuniones se han llevado a cabo de forma presencial y virtual, haciendo uso de dos herramientas de comunicación: Skype y Discord. Para más información de estas reuniones se puede consultar el Diario del equipo, situado en la wiki del repositorio, dónde podrán ver con mayor precisión las decisiones que se tomaron.
2. **Creación de las Issues:** Una vez decididos los incrementos a realizar, se llevará a cabo la creación de los mismos en el repositorio de GitHub asociado al equipo de trabajo. Para ello se dispone de una plantilla generada de forma conjunta por el grupo, para que todas las tareas estén estructuradas de la misma manera y sea más fácil su entendimiento. La plantilla consta de la siguiente información: Se deberá introducir un título que resuma bien la tarea a realizar. De igual manera será necesaria una descripción breve sobre la tarea que se va a llevar a cabo. De manera opcional podrá seleccionar las herramientas que van a necesitar para el desarrollo de la tarea así como cualquier información adicional que pueda ser de ayuda. Junto con la creación de la plantilla también se crearon diferentes etiquetas para clasificar con mayor exactitud tanto el tipo de la tarea como el estado en el que se encuentra en cada momento.

![](https://fotos.subefotos.com/bc7728eac12c6035b59946ec27633889o.png)

3. **Creación de ramas:** Una vez las tareas ya estén creadas y asignadas se procederá a trabajar individualmente en cada tarea. Cada miembro del equipo creará su propia rama dependiendo la funcionalidad en la que esté trabajando en cada momento. Esto es muy útil ya que protege al proyecto frente a posibles errores durante el desarrollo, y al estar divididos por funcionalidades facilita a los miembros del equipo el poder acceder a cualquier rama en caso de necesitar una parte del código en concreto. Una vez creada la rama y se empiece a trabajar en la tarea, se deberá cambiar el estado de la tarea mediante las etiqueta, ya que esta pasará de ser “nueva” a estar “en progreso”. En las siguientes imágenes se puede ver tanto la diferencia de estados en las tareas, así como algunas de las diferentes ramas creadas a lo largo del desarrollo del proyecto.  De igual manera, toda la información acerca de estas tareas se puede ver en gestión de incidencias.

![](https://fotos.subefotos.com/e17e5d0771d52fea7c81641c6776c89eo.png)

4. **Desarrollo de la funcionalidad:**  Una vez la rama ya esté activa, cada miembro trabajará individualmente en su rama desarrollando la funcionalidad correspondiente. Algo importante en esta fase del proceso serán los commits, ese decir, las diferentes subidas que se van realizando a la rama para tener el código en el repositorio. Siguiendo el manual de buenas prácticas,  los commits son una parte muy importante, ya que según cómo se realicen estos, será más fácil o más complejo entender que se está aportando con cada subida. Es por ello que también consideramos crear una plantilla para los commits, que consta de lo siguiente:

![](https://fotos.subefotos.com/86334c7049c53b2702b78e3dafceab2do.png)

**#56:** Id de la Issue

**Creación de test contacto**: Resumen del commit realizado

**1.0.0:** Versión 

**Prueba:** Tipo de commit

![](https://fotos.subefotos.com/0b699e3d32372f590f4326e39f2c9e92o.png)

Haremos especial hincapié en la versión, ya que se decidió organizar los commits según la versión en la que se estuviese trabajando a través de 3 cifras, dónde la primera refleja un cambio muy significativo de código, la segunda cifra un cambio normal y la tercera un cambio pequeño. 

5. **Pull-request:** Una vez finalizado todo el trabajo y completada la tarea en la rama, se deberá solicitar un pull-request para realizar un merge entre la rama de desarrollo y la rama master. Una vez la pull-request sea realizada, un miembro del equipo deberá revisarla y aceptarla. En caso de que algún miembro encuentre un error en la subida a master, se deberá proceder a la gestión de errores, creando una y asignándola a otro miembro del equipo. 

6. **Travis:**  Una vez se haya hecho el merge a master, gracias a la herramienta Travis que tenemos configurada para que se active cada vez que se realice un merge a master, se realizará un análisis para comprobar la seguridad de la subida que se acaba de realizar. Travis-CI es un sistema de Integración Continua, gratuita para proyectos Open Source y de pago para proyectos privados. Se integra sin problemas con GitHub y automáticamente ejecuta el pipeline definido en cada push o pull requests. Testea y buildea aplicaciones escritas en Ruby, Node, Objective-C, Go, Java, C# y F#, entre otras (que corran en Linux). En nuestro caso, Travis lanzará todos los tests de los que se disponga y seguidamente se volverán a lanzar realizando un coverage de toda la aplicación. Si esto no desencadena ningún error, Travis avisará a Codacy y a Heroku, que seguirán con el proceso.

7. **Codacy:**  Codacy es una herramienta que nos proporciona una plataforma de análisis automatizado de código, capaz de integrarse con múltiples repositorios y servicios como GitHub, Bitbucket, Slack o Jira, de forma que no solo nos permite ver la calidad de nuestros proyectos sino gestionar desde un único lugar las tareas a realizar para mejorar o solucionar incidencias detectadas por la herramienta. Codacy realizará un informe completo de la aplicación, analizando los resultados obtenidos. Esto es de gran utilidad, ya que podremos analizar la calidad de nuestro código junto con mucha más información como commits, lineas de código, etc.

8. **Heroku:** Heroku es una plataforma como servicio de computación en la nube que soporta distintos lenguajes de programación. Ésta nos ofrece servicios de servidores y redes administrados por Heroku en donde se pueden alojar aplicaciones de diferentes lenguajes de programación como Python, Java, PHP y más. Tras el análisis de Travis, si todo ha funcionado correctamente, la aplicación será desplegada a través de Heroku y podremos acceder a ella para completar así el proceso de desarrollo. 

## Gestión de incidencias <a name="id6"></a>

En este apartado veremos en profundidad cómo se han trabajado las incidencias en este proyecto, desde la creación de éstas hasta la finalización de las mismas. 
En primer lugar, una incidencia o tarea es un trabajo que debe de realizarse en un tiempo determinado. Llamaremos incidencias a la división de trabajo de los diferentes incrementos que debemos realizar durante el desarrollo de nuestro proyecto. Estas incidencias se crean a partir de varias reuniones de planificación, donde se definen y se asignan entre los diferentes miembros del equipo de desarrollo. 
Para facilitar el sistema de creación de incidencias, se deciden realizar plantillas que indican que formato han de seguir todos los miembros del equipo. Con esto no solo se consigue uniformidad, si no también entendimiento común y seguridad de que toda la información necesaria estará cumplimentada, además de agilizar el trabajo.
Diferenciaremos dos tipos de issues, las de tareas, que serán las funcionalidades a  desarrollar durante el proyecto y las de error, que se crearán cuando uno de los miembros del equipo detecte un error en el proyecto principal. Estas serán muy importantes ya que deberán ser resueltas para el correcto funcionamiento final del proyecto. Veremos ambas plantillas y explicaremos todas las posibles clasificaciones y etiquetas que se consideran para la creación de las mismas.
En primer lugar, incidencias de tarea:

![](https://fotos.subefotos.com/0351c6bb93893c9c22e3ca33029bb70do.png)

Cómo podemos ver se requieren diferentes campos, en primer lugar un título que resuma con claridad la tarea que se va a realizar, procedido de una breve descripción que explique con mayor detalle la tarea. Como contenido opcional se podrá especificar qué solución tecnológica se va a aplicar para realizar la tarea, y si procede, información adicional sobre ésta. Una vez rellenados estos campos se deberá pasar a la selección de los siguientes: 
Asignados: se especificará a qué miembro del equipo se le asigna la tarea.
Etiquetas: Las etiquetas ayudan a entender en que estado se encuentra la tarea. Las etiquetas disponibles para nuestro proyecto son las siguientes: 

![](https://fotos.subefotos.com/b2489bd7638469b90e4fbca8e4b7ab74o.png)

Al crear una incidencia por primera vez, su estado será “Nueva”. Este se irá modificando dependiendo del estado en el que se encuentre. Una vez que se haya creado la rama para trabajar en la tarea, este pasará a ser “En progreso”, y finalmente cuando se haya terminado el desarrollo de esta tarea y se haya subido a la rama principal, se dará por finalizada si no se ha encontrado ningún error que deba de tratarse antes. En el caso de que una tarea esté cerrada pero un miembro del equipo encuentre algún fallo, la tarea se reabrirá y además se creará una nueva incidencia de error que deberá ser tratada con posterioridad.  
En cuando a la prioridad, se seleccionan unos estándares básicos dependiendo de el tipo de tarea y del momento en el que se encuentre el proyecto. Esto dependerá mucho también de las fechas de entregas del proyecto y de que se necesite para cada una de ellas. Todo lo que sea estrictamente necesario para el funcionamiento del proyecto y qué, además, deba de hacerse con rapidez, será clasificado con una prioridad “Alta”, mientras que pequeños incrementos que mejoran la calidad del proyecto pero no son estrictamente necesarios o aun hay mucho tiempo disponible para realizarlos, se clasificarán con una prioridad “Media” o “Baja”. 
En cuanto al tipo de incidencia, especificará si esta añade una funcionalidad, una prueba, como podrían ser los test del sistema, o algo visual, como por ejemplo modificaciones en el CSS.
En cuanto al apartado “Proyecto”, simplemente se especificará el proyecto al que pertenece la tarea, y finalmente “Milestones” se refiere para que entrega se debe de tener lista la tarea. En este proyecto hay tres Milestones o entregas, y es por ello que se hace una diferenciación, sería algo similar a una fecha de entrega. 
A continuación se puede ver tanto en el siguiente link como en la imagen, una incidencia creada de ejemplo durante el proyecto bajo los criterios que se acaban de explicar: [Enlace](https://github.com/decide-moltres/decide-visualizacion/issues/4)

![](https://fotos.subefotos.com/bdd759c36b48c6040c987c1be734a8c4o.png)

Como hemos explicado anteriormente, siguiendo buenas prácticas, los commits están relacionados con la incidencia de la que proceden mediante la Id.  En la siguiente imagen se puede ver cómo gracias al uso de esto, podemos acceder fácilmente a los commits que están asociados a esta incidencia:

![](https://fotos.subefotos.com/447ce7f1f63de2ce44eb85f03ee58994o.png)

Pasemos al siguiente tipo de incidencias, incidencias de error. Estas son las incidencias donde un miembro del equipo ha detectado un error en el proyecto y deben ser solventadas con la mayor prioridad posible. Al crear una incidencia seleccionaremos que es de tipo “Error” y accederemos al siguiente formulario con la plantilla ya creada. 

![](https://fotos.subefotos.com/8380ab49ccbe53fae9a8f9d86e172e5ao.png)

Aquí podemos ver la plantilla completa a seguir:

_**Descripción del problema**_
_Breve descripción del problema encontrado._

_**Pasos seguidos para reproducir el error**_
_Lo pasos a seguir son:_
_1. Usted va a '....'_
_2. Clica '....'_
_3. Baje '....'_
_4. Mire_

_**Resultado deseado tras corregir el error**_
_Reasumen del resultado que debemos obtener al arreglar el error._

_**Pantallazos**_
_Si es posible, adjuntar pantallazos del error._

_**Información de la maquina utilizada:**_
 _- Sistema operativo:_
 _- Buscador usado:_
 _- Versión del sistema operativo:_

_**Posible solución**_
_Explique resumidamente una o varias posibles soluciones._

_Al TERMINAR LA INCIDENCIA BORRE LAS SIGUIENTES LÍNEAS_
_**RECUERDE AÑADIR:**_
_- ¡¡¡Añadir un estado a la incidencia con las etiquetas!!!_
_- ¡¡¡Añadir una prioridad a la incidencia con las etiquetas!!!_
_- ¡¡¡Añadir un tipo a la incidencia con las etiquetas!!!_
_- ¡¡¡Asignar la incidencia a una persona y al proyecto!!!_

En primer lugar habrá que elegir un titulo que defina brevemente y con claridad el error que ha de corregirse, seguido de una descripción del error. Posteriormente, se deberán explicar los pasos que se van a seguir para solucionar el error encontrado. Es importante explicaros con claridad para que otros miembros del equipo sepan cómo afrontar este problema en otras situaciones futuras. Será importante también especificar cuál será eel resultado que debemos obtener una vez que el error detectado sea resuelto, ya que así sabremos con seguridad cuando se puede dar por finalizada la incidencia de error. En adición, se deberán incluir capturas de pantallas que muestren el error detectado para que los miembros del equipo puedan ver rápidamente dónde se encuentra el error, ya que a lo mejor es un error con el que ya tienen experiencia y pueden resolverlo rápidamente. Se deberá adjuntar información de la máquina utilizada durante la aparición del error, ya que puede ser un fallo de incompatibilidad o configuración, y finalmente, dejar una o varias posibles soluciones planteadas para solucionar el error. 

En cuanto a las etiquetas que se pueden seleccionar son las mismas que ya hemos explicado anteriormente con el desarrollo de las incidencias de tarea.

En el siguiente enlace se puede ver un ejemplo de una incidencia de error que ha sido tratada durante el desarrollo de nuestro proyecto: [Enlace](https://github.com/decide-moltres/decide-visualizacion/issues/21)

![](https://fotos.subefotos.com/d6edaf17586731f2497a85bc3f4e3813o.png)

![](https://fotos.subefotos.com/92bdfd71f22e4868c2dee26c4bc04ec1o.png)

![](https://fotos.subefotos.com/75689236611dde9b4c1cd1ceaee130c8o.png)

## Entorno de desarrollo <a name="id7"></a>

A la hora de crear arte hecho código fuente, muchas veces necesitamos un buen editor para escribir nuestro código, un compilador a mano o interprete según corresponda a nuestro lenguaje de programación, una conexión a su base de datos fácil y rápida si es que utilizamos. 

Muchas veces necesitamos escoger para nuestro lenguaje un Entorno de Desarrollo Integrado (IDE).

Un entorno de desarrollo integrado o en inglés Integrated Development Environment (IDE) es un programa compuesto por un conjunto de herramientas para un programador.  Los IDEs proveen un marco de trabajo amigable para la mayoría de los lenguajes de programación. En algunos lenguajes, un IDE puede funcionar como un sistema en tiempo de ejecución, en donde se permite utilizar el lenguaje de programación en forma interactiva, sin necesidad de trabajo orientado a archivos de texto.

En Decide-visualización, hemos dedicado un breve espacio de tiempo a dedicir cuál entorno de desarrollo íbamos a utilizar. Esto es debido a que preferimos utilizar entre todos uno mismo, por si se producía cualquier tipo de problema, saber resolverlo.

Contábamos con dos opciones principales, según habíamos estudiado en asignaturas de cursos anteriores. Estas dos opciones eran Pycharm o Visual Studio Code.

PyCharm es un IDE que pertenece a la empresa JetBrains, propietaria de IntelliJ IDEA. En el caso de PyCharm, se cuenta con dos versiones, una versión premium por la cual hay que pagar y otra versión freemium o comunitaria que es gratuita pero que no cuenta con el mismo soporte que la versión premium. Por otro lado, Visual Studio es un editor de código fuente desarrollado por Microsoft para Windows, Linux y macOS. Este es bastante famoso en nuestro entorno y se usa muchas veces para desarrollar código tanto en el entorno profesional como el nuestro propio en la escuela de informática.

Finalmente, nos decantamos por Visual Studio Code porque ofrecía una visión rápida y simple de los cambios que se hacían en los archivos de cara al uso de Github y sus correspondientes commits, pull requests… Cosa que nos ha facilitado mucho la comprobación de posibles conflictos y problemas con relación a lo encontrado en la rama “master”. Además, Visual Studio nos permitía que, una vez cambiada la rama de git en la que nos encontrábamos, se actualizasen rápidamente todos los archivos a los encontrados en esta nueva rama. Al mismo tiempo también nos permitía directamente desde el IDE anular alguno de los cambios para que no se añadieran al commit que fuéramos a realizar y de esta forma nos librarnos de algunos errores entre los archivos que van a ser subidos a github.

Gracias al uso de un IDE tenemos un editor de código fuente con herramientas de construcción automática y también herramientas para la depuración que nos pueden ser muy útiles para detectar errores en el código que el equipo desarrolle y su fácil arreglo. Estas herramientas en concreto han sido muy utilizadas por todos los integrantes del grupo y nos han ayudado a arreglar muchos de los problemas encontrados.

Es por ello, que el equipo empezó a utilizar Visual Studio Code 26076a4d como entorno de desarrollo. Para instalarlo, utilizamos la tienda de Ubuntu, “Software de Ubuntu”, en la que buscamos Visual Studio Code y lo instalamos.
Antes de continuar, es necesario realizar una serie de pasos para poder utilizar Visual Studio y posteriormente desarrollar Decide en él:

1. Tener acceso al repositorio de [GitHub del equipo](https://github.com/decide-moltres/decide-visualizacion)
2. Clonar este repositorio en nuestro equipo.
3. Abrir, ahora sí, Visual Studio Code.
4. Finalmente, para abrir la carpeta que contiene el proyecto y empezar a trabajar, seguimos la siguiente ruta: _File > Open Folder…_
5. Ya estamos utilzando el proyecto de Decide. Para nuestro módulo, visualización, nos centraremos en el archivo visualizer.html, que está en la siguiente ruta: _decide > visualizer > templates > visualizer > visualizer.html_

No obstante, debido a problemas con las máquinas virtuales, un miembro de nuestro equipo se vio en la necesidad de utilizar [PyCharm Community 2019.3.1.](https://confluence.jetbrains.com/display/PYH/PyCharm+2019.3.1+Release+Notes) Nosotros hemos utilizado la versión gratuita, por supuesto. Para su instalación, en Ubuntu, solo sería necesario la ejecución del siguiente comando en la consola de Ubuntu: 

`sudo snap install pycharm-community –classic`

Para trabajar en Decide, hemos utilizado los lenguajes de programación acordes a la visualización del proyecto, tales como HTML5, JavaScript, jQuery y Python.
Para la exportación del pdf, hemos utilizado la librería de jsPDF. Luego, para la exportación de Excel, hemos utilizado un par de métodos hechos con Python. Para la creación de las gráficas de barras y de “queso”, hemos utilizado la librería de morris.js.

## Gestión del código fuente <a name="id8"></a>

Para la gestión del código fuente se tomó la decisión en común con el resto de módulos de utilizar GitHub. Como el proyecto de subdivide en diferentes módulos cada uno formado por un equipo diferente, cada equipo dispone de su propio repositorio de GitHub en el que trabajar en el desarrollo de su módulo, a la vez que se dispone de un repositorio común dónde se realiza la integración de todos los módulos. 
A continuación explicaremos los procesos que hemos seguido de trabajo gracias a las herramientas que nos facilita GitHub para trabajar como equipo: 
En primer lugar disponemos de nuestro panel de proyecto, donde con un vistazo rápido se pueden ver las tareas disponibles junto con el estado en el que se encuentran en cada momento. 

![](https://fotos.subefotos.com/238b33ad5f4ba3152f9f3b3cd34786f1o.png)

Esta pantalla es muy útil ya que en todo momento cualquier miembro del equipo puede acceder y ver rápidamente cual es el estado del proyecto en todo momento, así como gestionares sus propias tareas según sus necesidades y sus preferencias. Se tomó como decisión común que la mejor manera de trabajar sería gestionando las ramas todos por igual, es decir, que todas las ramas que se creasen fuesen según la funcionalidad a implementar en cada momento, así si algún miembro del equipo quiere obtener una parte del código que aun no está lo suficientemente refinada como para subirla a la rama principal, pueda de un simple vistazo buscar por nombre cual es la rama en la que se encuentra el código que busca. En la siguiente imagen se pueden ver algunas de las ramas del proyecto que siguen este patrón de rama por funcionalidad.

![](https://fotos.subefotos.com/3e8fcb51a9dda19207d45c4e07deb14do.png)

Dentro del trabajo de cada usuario en su rama, era importante poner en común una plantilla a la hora de subir el trabajo desde local hacia el repositorio. Esto se hace a través de unos commits controlados desde el principio, para que en todo momento si hubiese algún fallo se pudiese revertir fácilmente sabiendo que ocurre en cada commit sin importar quién sea el autor. A continuación vamos a ver una guía interactiva sobre como se realizaría un commit bajo esta normativa:

Para elegir la rama hacia la que queremos hacer el commit sería tan fácil como hacer:

`git status`: Para ver cuales son los archivos que hemos modificado en local y que se van a hacer con nuestro próximo `commit. git add nombrearchivo o git add .` : Mediante estos comandos seleccionamos los archivos que queremos subir al repositorio, con git add . estaríamos seleccionado todos los archivos que nos han aparecido tras realizar git status. `git commit -m “#XX | Título del commit | X.X.X | Tipo de commit” -m “Descripción del commit”`

Este es el comando que seguiríamos para realizar un commit en nuestro proyecto, que sigue la siguiente plantilla: 
`XX: Id de la tarea asociada al commit`
`X.X.X: Versión de la subida a realizar`
Podemos ver muchos ejemplos en el repositorio de nuestro proyecto accediendo a [este enlace](https://github.com/decide-moltres/decide-visualizacion/commits/master)
En la siguiente imagen también dejamos algunos ejemplos de esto mismo:

![](https://fotos.subefotos.com/f4ac4cd645b1ac03d113467ce97ef01bo.png)

Una vez esto, deberíamos ejecutar el siguiente comando:
git push origin “nombre de la rama en la que hemos hecho el commit”. Y así subiríamos los cambios del local a nuestra rama en el repositorio. 
Otra parte importante referente a la gestión del código serían las Pull-Request, que es la acción de validar un código cuando una rama se va a mergear con otra. Estas validaciones son importantes para la seguridad del código y del repositorio, y así proteger la rama principal de posibles pérdidas o conflictos. Las Pull-Request las realizaremos con frecuencia cada vez que queramos subir nuestros cambios a la rama principal o master. Una vez que hagamos la Pull-Request nos aparecerán, si procede, diferentes conflictos que tendremos que arreglar manualmente antes de poder proceder con la subida. Una vez que sea aceptada, en este proceso de validación, se utilizarán herramientas externas a GitHub como Travis, que validará la veracidad del código y valorará si se puede realizar el despliegue a través de Heroku. Es importante mencionar la responsabilidad del desarrollado a la hora de realizar una Pull-Request, ya que el resto del equipo podrá ver el nombre que queremos poner al Commit de esta, e implica que nuestra rama acabará siendo una con la rama principal master. 

Revertir cambios en local es mucho más sencillo con diferentes comandos como git reset, pero una vez que están subidos al repositorio puede ser algo más tedioso. Mediante el comando git log —oneline podemos ver fácilmente los commits que han sido realizados en una rama junto con la id del commit, lo cual es realmente útil en caso de necesitar revertirlo o modificarlo, es por ello la importancia de seguir la plantilla estipulada a la hora de realizar los commits, para que todos los miembros del equipo puedan reconocer con facilidad cual es el commit que buscan. 
Para finalizar con esta explicación sobre gestión del código fuente, menciona que el proceso de subida de código hacia el repositorio general del proyecto dónde se unen todos los módulos será el mismo, mediante una Pull-Request que nos informará si se deben realizar cambios frente a los posibles conflictos que aparezcan. Al ser un proyecto grande con diferentes equipos trabajando será importante llevar una buena gestión de la integración continua que asegure que la unión del código será segura y práctica, y no supondrá una carga de esfuerzo manual muy grande por tener que resolver demasiados conflictos. 

## Gestión de la construcción e integración continua <a name="id9"></a>

Desde el principio de la asignatura, todos los miembros del equipo de Decide-moltres-visualización estuvimos de acuerdo en integrarnos con los demás equipos de decide-moltres. Otra cosa que teníamos clara todos los equipos es que para que esta integración pudiese realizarse con éxito, tendríamos que utilizar la herramienta de GitHub.
GitHub es una forja para alojar proyectos utilizando el sistema de control de versiones Git. Se utiliza principalmente para la creación de código fuente de programas de ordenador. El software que opera GitHub fue escrito en Ruby on Rails.
Es por ello, que en un principio creamos una organización, decide-moltres, con la que hicimos un “fork” del [repositorio](https://github.com/EGCETSII/decide) que se nos había proporcionado desde la asignatura. Una vez hecho este Folk, creamos distintos repositorios en la organización, uno para cada módulo (cabina, votación, auth, visualización…). La dirección de la organización es [esta](https://github.com/decide-moltres).
Una vez que cada equipo tuvo su repositorio, comenzamos a trabajar. Nuestro repositorio de visualización es [el siguiente](https://github.com/decide-moltres/decide-visualizacion). Lo primero que hicimos fue realizar las plantillas de incidencias, con motivo de facilitar la correcta incorporación de cada miembro del equipo a esta integración y también para que todos supiésemos qué y cómo escribir cada una de estas incidencias.
Después, tuvimos una reunión en la que nos dividimos qué íbamos a hacer cada uno. Comenzamos con la configuración del proyecto, y, una vez hecha esta configuración, empezar la implementación de las diversas cosas que habíamos pensado como: creación de gráficas que visibilicen los resultados, creación de un css más amigable al usuario, implementación de una exportación de los resultados y estas gráficas tanto a PDF como a Excel, traducción de la página principal, creación de una página que facilite el contacto del usuario con los desarrolladores y otra que presente a cada miembro de decide-moltres.
El proceso de creación de una incidencia depende del tipo que sea. A continuación, explicamos qué contiene cada una de ellas:

_Tarea:_
_**Descripción breve de la tarea a realizar**_

_Descripción resumida que explique que hay que implementar._

_**Indique, si es posible, con que herramientas se podría realizar esta tarea**_

_Enumere las herramientas_

_**Contenido adicional**_

_Añádase en caso necesario._

_Incidencia de error:_

_**Descripción del problema**_

_Breve descripción del problema encontrado._

_**Pasos seguidos para reproducir el error**_

_Los pasos a seguir son:_

_1. Usted va a '....'_
_2. Clica '....'_
_3. Baje '....'_
_4. Mire_

_**Resultado deseado tras corregir el error**_
_Reasumen del resultado que debemos obtener al arreglar el error._

_**Pantallazos**_
_Si es posible, adjuntar pantallazos del error._

_**Información de la maquina utilizada: **_
 _- Sistema operativo:_
 _- Buscador usado:_
 _- Versión del sistema operativo:_

_**Posible solución**_
_Explique resumidamente una o varias posibles soluciones._

_Al TERMINAR LA INCIDENCIA BORRE LAS SIGUIENTES LÍNEAS_
_**RECUERDE AÑADIR: **_
_- ¡¡¡Añadir un estado a la incidencia con las etiquetas!!!_
_- ¡¡¡Añadir una prioridad a la incidencia con las etiquetas!!!_
_- ¡¡¡Añadir un tipo a la incidencia con las etiquetas!!!¡¡¡Asignar la incidencia a una persona y al proyecto!!!_


Una vez creada la incidencia correspondiente, esta es asignada a uno de los miembros del equipo, además de colocársele una serie de etiquetas: 

**Estado**: que puede ser Nueva, En proceso, Terminada

**Prioridad**: que puede ser Alta, Media o Baja

Según si es una incidencia de tarea o de conflicto:

Si es de tarea, la etiqueta Tipo: que puede ser Configuración, Implementación o Prueba.
Si es de conflicto, la etiqueta Tipo: que puede ser Funcionalidad, Prueba o Visual.

Después de colocar las etiquetas, debe indicarse a qué proyecto pertenece la incidencia, en nuestro caso pertenece a decide-moltres-visualización.
Y, por último, se indica la milestone a la que pertenece, que, según la asignatura, puede ser M1, M2, M3 y M4.
Una vez creadas las incidencias, se empieza a trabajar. Para ello, se crea una rama acorde en la que cada miembro trabaja.
A la hora de realizar commits tanto al repositorio propio como a la rama correspondiente a cada tarea, seguimos el siguiente patrón:
`#NúmeroDeIncidenciaAsociada Nombre del commit | Versión | Tipo (Funcionalidad, Configuración o Prueba)`
Después del commit, que será siempre en nuestra rama (en la que estemos trabajando), desde Github.com realizamos un pull request a máster.
Esto es así puesto que el comando $ git merge, nunca nos funcionó como debería. Por ello, nos vimos obligados a utilizar la herramienta de pull request, que nos permite, tanto comprobar cómo va Travis como los posibles conflictos que haya con la rama máster.
Travis-CI es un sistema de Integración Continua, gratuita para proyectos Open Source y de pago para proyectos privados. Se integra sin problemas con GitHub y automáticamente ejecuta el pipeline definido en cada push o pull requests. Testea y buildea aplicaciones escritas en Ruby, Node, Objective-C, Go, Java, C# y F#, entre otras (que corran en Linux).
Una vez solucionados los conflictos y terminado el proceso de Travis, se sube todo a la rama principal.

## Gestión de liberaciones, despliegues y entrega <a name="id10"></a>

A continuación vamos a proceder a explicar la gestión de liberaciones, despliegue y entregas, teniendo en cuenta las herramientas y soluciones técnicas que hemos utilizado para nuestro proyecto según las necesidades de cada uno de los miembros. 
Partimos de que los miembros de nuestro equipo de desarrollo disponen de sistemas operativos distintos: Mac y Windows. Para poder trabajar todos con un entorno común, que en este caso sería una máquina virtual de Ubuntu hemos encontrado dos posibles soluciones técnicas: 

* Virtual Box para los usuarios de windows
* Parrallels para los usuarios de Mac

Pese a que Virtual Box es compatible con Mac la virtualización resultó problemática debido a problemas de lentitud con la máquina virtual, problema solucionado con Parallels, que está especializada en virtualización con macOs
Para liberar nuestro código fuera de nuestro entorno local, es decir, nuestra máquina virtual este debe de estar sin errores funcionales. Para esto solo hay permiso de desplegar la aplicación cuando esté en master, es decir cuando la funcionalidad de cada rama de integración está terminada.
Todo esto está configurado a través de Travis que se encarga de comprobar ciertas cosas como, por ejemplo, los test, para verificar en un alto porcentaje que nuestro software desarrollado no tiene problemas. Si Travis detecta algún tipo de problema en la producción del código o en los Test, mostrará un error que no permitirá lanzar el aviso a Codacy y a Heroku para que la aplicación pueda proceder al despliegue. Es decir, esto nos dará un garantía de seguridad de que nuestra aplicación no se desplegará en la web y no será mostrada al público sin estar completamente funcional. De esta forma también sabemos que si algo está desplegado quiere decir que está funcional y por tanto siempre hay una última versión funcional pese a que haya habido cambios, que sería la que está desplegada.

Tras analizar la situación de nuestro proyecto y hacer un breve estudio sobre cómo utilizar Travis para sacar la mayor rentabilidad posible, concluimos que lo que mejor funcionaría con nuestro estilo de trabajo sería que Travis solo subiera cada vez que se actualizaba un cambio en la rama master. Esto es debido a que al trabajar en las ramas hacemos constantemente diferentes  subidas de código con actualizaciones de pequeñas versiones, y por motivos de tiempo y comodidad no considerábamos necesario que se comprobase el funcionamiento o la  calidad de un código que no estaría subido a la rama principal. 
Con esta decisión también hacíamos cumplir la idea de realizar la integración continua del grupo. Finalmente, nuestra decisión fue poner que Travis desplegara una vez a la semana con lo último que tuviera en master. También es verdad que los últimos días antes de la entrega eso se cambió a una subida diaria para ir comprobando más diariamente la subida final. En casos que quisiéramos comprobar algún error en heroku o Travis sí que cambiábamos la configuración para que con cada nuevo merge se hiciera la subida.
Con todo esto nos hemos asegurado de tener una versión de nuestro proyecto final en heroku.
Tras tener toda la aplicación desplegada con la última versión del repositorio GitHub procedemos a la entrega del proyecto. Podemos diferenciar dos partes de la entrega: Código y documentación.

* Por una parte, el código estará subido en su última versión completa al repositorio del [equipo de desarrollo](https://github.com/decide-moltres/decide-visualizacion).
* A la vez que estará en funcionamiento desplegado en Heroku a través del [siguiente enlace](http://decide-moltres-visualizacion.herokuapp.com/).
* Se tendrá que rellenar el [siguiente formulario](https://forms.office.com/Pages/ResponsePage.aspx?id=TmhK77WBHEmpjsezG-bEaQKkCykoczJPnsNJZMMkCNlUMVJIOVMwSE9EOUgxNjVBTUJaOVY0MkNDRy4u) completo con la información correspondiente del grupo. 
El código será revisado por todos los componentes del grupo, así como probando la aplicación tanto en local como desplegada para asegurar que todo funcione correctamente antes de la entrega. Es importante que todo esté entregado correctamente antes del 12 de enero a las 23:59, ya que una vez que pase esta fecha no se podrán realizar modificaciones de la entrega, y en caso de hacerlo supondrá el suspenso inmediato o el rechazo del proyecto.

La otra parte que jugará un gran papel en la gestión de entregas será la entrega de documentación. La documentación requerida para este proyecto es la siguiente:

* Portada
* Documentación del proyecto
* Diario del equipo

Todos estos documentos deben de ser rellenados con formalidad, cumpliendo la normativa que se puede ver en el [siguiente enlace](https://github.com/EGCETSII/Entregables/wiki/Documento-del-proyecto), además de cumplir los criterios de evaluación que exige el proyecto, los cuales se pueden ver también en el [siguiente enlace](https://1984.lsi.us.es/wiki-egc/images/egc/5/56/TrabajoEGC_1920.pdf).

La documentación será subida a la wiki del repositorio del equipo  de desarrollo, y podrá acceder a  ella a través del [siguiente enlace](https://github.com/decide-moltres/decide-visualizacion/wiki).

La documentación también pasará un control para ser entregada, dónde menos 3 miembros del equipo comprobarán cada parte de la documentación que no hayan hecho ellos, es decir, no se podrá entregar nada de la documentación sin que esta haya sido revisada por alguien más a parte del propio autor. 

Una vez la documentación sea completada por los miembros del grupo y sea unificada, deberá pasarse a lenguaje markdown, ya que será alojada como hemos mencionado anteriormente en la wiki del repositorio de GitHub. 

Una vez que todo esto esté  completo, la entrega habrá sido realizada con éxito.

## Ejercicio de propuesta de cambio <a name="id11"></a>

Para realizar un cambio de funcionalidad en nuestro proyecto lo primero que se debe de hacer, antes de nada, es buscar una funcionalidad que mejore nuestra aplicación y que con las herramientas de las que disponemos sea factible su realización. 
A continuación, debemos resumir toda la información que conocemos de esa nueva funcionalidad en una incidencia con una plantilla de la cual disponemos en nuestro repositorio de código en Github.

![](https://fotos.subefotos.com/24ee6249cf5e11076ee9437a7d02f0dfo.png)

Rellenando esta información puede facilitar mucho el trabajo de la persona que se encargue de integrar la nueva funcionalidad en el proyecto.
Tras rellenar la incidencia correspondiente no se nos debe olvidar añadirle las distintas “etiquetas” que sirven para diferenciar ciertos aspectos de la incidencia. En nuestro caso serían:

* Etiquetas de estado: sirven para medir en que momento se encuentra la implementación de la funcionalidad. Puede ser nueva (no se ha iniciado), en proceso (se está implementando en este momento) o terminada si la funcionalidad ya está acabada.
* Etiquetas de prioridad: esta etiqueta sirve para medir la importancia de realizar esa implementación. Si ponemos la prioridad Alta quiere decir que la implementación se debe realizar en un periodo de tiempo corto, prioridad Media quiere decir que hay que hacerla, pero no para un periodo corto de tiempo y Baja quiere decir que la tarea se debe de realizar antes de que se llegue a la fecha fin del proyecto, pero sin darle una importancia muy alta.
* Etiquetas de conflicto: estas etiquetas sirven para diferenciar el tipo de error que nos hemos encontrado durante el testeo de la aplicación y por tanto hemos realizado una incidencia añadiendo esta etiqueta. En nuestro caso tenemos una para un error en las pruebas, para un error visual y para un error de funcionalidad.
* Etiquetas de tareas: estas etiquetas sirven para diferenciar el tipo de tarea, es decir, el tipo de implementación que debemos realizar. Las podemos diferenciar entre tareas de configuración, tareas de implementación y tareas relacionadas con las pruebas.

![](https://fotos.subefotos.com/bc7728eac12c6035b59946ec27633889o.png)

Cuando nuestra incidencia esté completa también es importante acordarse de asignársela a una persona (solo una) al mismo tiempo que le asignas el proyecto de GitHub donde vamos a poder ver esa incidencia y el Milestone correspondiente al que se va a añadir.
Con todo esto ya tenemos nuestra incidencia subida a Github. A continuación, la persona que tiene asignada esta incidencia deberá de leer la incidencia detenidamente y empezar a realizar los cambios en su IDE. En nuestro caso tenemos una maquina virtual en Ubuntu con visual estudio instalado la cual usamos para implementar los cambios de decide.
Antes de nada, para que no haya conflictos en el repositorio nos vamos a la rama Master y continuación desde master creamos una nueva rama en donde iremos subiendo nuestra implementación. Escribimos los siguientes comandos en la terminal de comandos de Ubuntu:

`git status (comprobamos donde estamos)`

`git checkout master (nos cambiamos a la rama master)`

`git status (confirmamos el cambio de rama)`

`git pull (actualizamos la rama master a su ultima versión para no tener conflictos)`

`git branch -b nombreNuevaRama (creamos la rama nombreNuevaRama)`

`git checkout nombreNuevaRama (nos movemos a la nueva rama creada)`

`git status (confirmamos el cambio de rama)`

Con estos comandos ya tenemos nuestra rama en local para realizar cambios.
Vamos a dirigirnos al repositorio de github y en nuestro proyecto podemos poner la incidencia con el estado de “En proceso” para empezar a codificar la implementación que debemos hacer.
Cuando tengamos una parte del código escrito y funcional y vemos que tiene sentido subirlo a GitHub debemos usar los siguientes comandos:

`git status `(además de decirnos en que rama estamos también podemos ver con este comando que archivos hemos modificado)

`git add .` (añadimos todos los cambios realizados al commit que vamos a subir a github, en su defecto si no queremos subir todo podemos hacer git add urlArchivoQueQueramos y así subir solo algunos archivos en concreto)

`git commit -m “Titulo del commit” -m “cuerpo del commit”`
**(**)** es importante recalcar que el titulo del commit debe de cumplir la plantilla para commits que el grupo haya acordado

`git push origin nombredeLaRama `(así subimos a la rama que queramos los cambios implementados)

Esta lista de comandos la repetimos tantas veces como queramos subir una actualización al repositorio de GitHub.
Finalmente, cuando toda la implementación esté realizada y todo el código este subido a la rama correspondiente debemos de unir nuestra rama con la de master. Ya se con el git merge o con un pull request hacia master. De las dos formas (si se diera el caso) podemos encontrar conflictos los cuales tenemos que solucionar con la ayuda de GitHub. Cuando los conflictos estén resueltos las dos ramas se fusionarán y quedara la unión de estas en la rama master. 
Nos dirigimos a la rama master y nos traemos los cambios para comprobar que no ha surgido ningún problema, si esto es así podemos ir a nuestra incidencia asignada, poner su estado en “Terminada” y cerrarla para que los demás integrantes del grupo sepan que has terminado tu tarea.

## Conclusión y trabajo futuro <a name="id12"></a>

Tras haber finalizado con el desarrollo del proyecto, todos los miembros del equipo en conjunto hemos elaborado las siguientes conclusiones: 

Nos sentimos agradecidos por haber ganado la experiencia, no solo de aprender a trabajar por primera vez en un proyecto con tantos equipos implicados, dónde la comunicación es vital tanto con los miembros de tu propio equipo tanto con el resto de módulos, si no que también hemos aprendido a utilizar diferentes tecnologías nuevas en las que no teníamos tanta experiencia como pueden ser Heroku, Travis, Codacy, Django, etc.

Sentimos que todo lo aprendido nos va a ser realmente útil ya que se asemeja mucho a lo que nos encontraremos una vez que salgamos al mercado laboral, y por lo tanto haber obtenido esta experiencia nos facilitará el proceso de adaptación a alguna empresa cuando demos nuestros primeros pasos.

También hemos aprendido de nuestros errores, dándonos cuenta de la importancia de establecer unas fechas límites de entrega a la hora de integrarnos con el resto de grupos, ya que uno de nuestros problemas principales ha sido la independencia con la que se ha tratado cada uno de los módulos, no teniendo en común ninguna herramienta como podría ser Trello para establecer en común unos deadlines para mantener una cohesión mucho mayor entre los propios módulos. Esto se ha reflejado en mucha integración dentro de cada módulo por su correspondiente equipo, pero muy poca integración entre todos los módulos, que se han visto obligados a unirse al final, lo cual ha generado diversos conflictos que podrían haber sido resueltos de haber seguido los consejos de buenas prácticas. 
Finalmente, nos gustaría cerrar esta breve conclusión exponiendo mejoras que nos gustaría haber implementado como módulo de visualización, pero que por problemas de tiempo y recursos finalmente no se han podido llevar a cabo y se esperan implementar en un futuro por otros alumnos:

* Implementación de resultados de las votaciones en tiempo real
* Perfeccionar el CSS de la aplicación para que sea completamente responsive.
* Compartir los resultados a través de LinkedIn
* Compartir los resultados a través de Telegram
* Tener disponible la página en más idiomas




