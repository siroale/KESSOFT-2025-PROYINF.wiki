## Rendimiento: Reducir tiempo de creación de boletines

El rendimiento es que tan eficaz y eficiente es el proyecto a la hora de cumplir su objetivo, esto en materias de tiempo y uso de recursos. Abarca aspectos como la velocidad de procesamiento, el consumo de recursos y la escalabilidad.

**Importancia:** El principal objetivo y la razón por la que se creó originalmente este proyecto es para reducir el tiempo de creación de los boletines, que originalmente se tardan en promedio unos 3 meses, por lo que, es imperante que esta función del sistema reduzca significativamente el tiempo de creación para que el proyecto se vea justificado. Ocupar las herramientas óptimas para el trabajo, como el uso de IA y la edición integrada de PDFs, puede reducir los tiempos de creación de meses a semanas o días.

**Como se aborda:** En el estado actual del proyecto, la funcionalidad de creación de boletines no se ha visto implementada, al haberse priorizado anteriormente otras funcionalidades relacionados con otros concerns. Por lo que, todavía estamos en la fase de decidir como implementar esta funcionalidad, donde nos estamos centrando en cual es la forma más eficaz y eficiente de hacerlo.

**Cambios a realizar:**
- Implementar algún sistema (IA u otro sistema automático) que procese la información entregada por las fuentes y cree un resumen en el formato de un boletín, adicionalmente tiene que tardar significativamente menos que 3 meses y no tiene que ocupar grandes cantidades de recursos.
- Implementar un editor de contenido que facilite la edición de los boletines generados previamente dentro del mismo sistema.
- Existencia de plantillas personalizables para los boletines para minimizar el trabajo necesario en la edición de estos.
- Poder administrar fácilmente que boletines son publicados y cuales no.

**Trade-offs:** Implementar esta reducción de tiempo en la creación de boletines requiere de un trabajo y un esfuerzo mucho mayor a que si se hubiera implementado la creación de boletines de forma manual, esto debido a tener que configurar el sistema de procesado de información, que requiere varios recursos extra para poder funcionar, lo que además puede llevar a un costo extra de mantención para que el proyecto siga andando.

**Riesgos:** Que se implemente el procesamiento de boletines de forma ineficiente puede hacer que el rendimiento sea muy bajo a la hora de crear boletines, pudiendo tardar meses en crearse, no logrando el objetivo primordial del proyecto, y de paso pudiendo consumir muchos recursos extras que no son necesarios, aumentando el costo de mantención del proyecto.

## Usabilidad: Facilidad de uso para bibliotecólogas

La usabilidad se refiere a que tan fácilmente una persona no experta en el sistema lo puede comprender y empezar a usar para lograr el objetivo del sistema. Esto abarca la interfaz de usuario, la experiencia de usuario y el flujo que existe en el proyecto.

**Importancia:** Quienes realmente van a ocupar el sistema que se está creando, no son gente experta en computación y tecnología, son bibliotecólogas y administradores que están acostumbrados a crear los boletines de una forma más manual. Por esta razón es muy importante que la forma de usar el proyecto sea lo más sencilla y amigable posible, para que la familiarización con el sistema por parte de las bibliotecólogas y los administradores sea suave y puedan ocupar el sistema sin muchos inconvenientes para poder crear los boletines.

**Como se aborda:** Actualmente estamos ocupando librerías de componentes en el frontend para crear las páginas del proyecto, estas librerías proveen componentes (botones, cartas, navegación, etc.) predefinidos que están hechos para ser lo más simples y amigables para el usuario. Además la estructura de las páginas están siendo pensadas de una forma que sean intuitivas para el usuario y no requieran de mucho esfuerzo para ser ocupadas.

**Cambios a realizar:**
- Mejorar la interfaz web del proyecto para hacerla más sencilla para el usuario y más cercana a la marca de la FIA.
- Seguir los estándares de accesibilidad web (WCAG) para que la mayor cantidad de personas puedan interactuar con la página sin ningún problema.
- Tener la posibilidad de cambiar el idioma de la interfaz para ser más inclusivos con gente extranjera que necesiten ocupar la página.
- Hacer la creación y administración centrada en el usuario para que sea lo más fácil posible de ocupar.

**Trade-offs:** Implementar una interfaz de creación y administración de boletines simple y amigable, requiere de mucho más esfuerzo que implementar una interfaz básica con la que igualmente se puede lograr el objetivo, esto debido a que aparte de las vistas de la página se debe considerar como las bibliotecólogas interactúan con esta y de esta forma elegir la estructura ideal de la página para estas. Aparte del trabajo extra requerido para implementar los estándares web y que siga el estilo de la marca FIA.

**Riesgos:** Una implementación mala de facilidad de uso del sistema no solo lleva a la complejización del uso del sistema por parte del usuario, si no que también deja una carga adicional a la hora de mantener el código del proyecto, haciendo que las futuras actualizaciones conlleven más tiempo en hacerse, relentizando el proceso completo de continua mejora del sistema.

## Seguridad: Separación de roles y de accesos

La seguridad es la característica de cualquier sistema que índica que tan protegido está el sistema frente a ataques externos, internos, y el mal uso del sistema. Esto abarca separación de roles y de accesos, autenticación y protección frente amenazas.

**Importancia:** Este es un proyecto para una organización gubernamental, cualquier cosa que vaya a ocupar el gobierno tiene que poseer un nivel de seguridad suficiente para que no sea aprovechado con fines mal intencionados. Por esta razón es importante hacer el proyecto en base a una arquitectura segura y conocida. Esto puede incluir cosas como encriptación, separación de roles, autenticación, etc.

**Como se aborda:** En los últimos 2 hitos hemos trabajado principalmente alrededor de este concern, se han implementado sistemas de roles y usuarios que limitan el acceso a ciertas partes del proyecto si no se tienen los derechos necesarios, dividiendo a los usuarios en 3 principales roles, lectores, editores y administradores, donde cada uno tiene más derechos que el anterior dentro del proyecto. Aparte para los administradores se creó una página donde pueden ver el historial de cambios que han realizado los editores y los administradores, de forma que pueden saber quien ha hecho que cosa si es que llega a haber algún problema.

**Cambios a realizar:**
- Implementar encriptación de contraseñas en la base de datos.
- Solo admitir mails relacionados con la institución a la hora de registrarse.
- Considerar implementar autenticación de dos factores para minimizar el robo de cuentas del proyecto.
- Implementar validación de formularios para evitar SQL injection y otros ataques relacionados.
- Limitar el acceso a ciertas partes del proyecto solo a gente que tengan los privilegios necesarios, y ocultar la existencia de estas partes a los que no los tengan.

**Trade-offs:** Implementar un sistema con un nivel de seguridad a la par de una institución gubernamental puede complejizar mucho el proyecto, más de lo que un proyecto no relacionado con el gobierno lo estaría. Esto debido a que la implementación de estos sistemas conlleva la adición de varios chequeos y varios tests para mantener el sistema seguro, aparte de tener que considerar muchos más casos borde que podrían llegar a ser una vulnerabilidad para el sistema.

**Riesgos:** Una mala implementación de un sistema seguro puede llevar a la generación de vulnerabilidades extra que pueden ser aprovechadas por agentes mal intencionados, que además pueden complejizar más de lo necesario el código del proyecto y pueden causar un consumo innecesario de recursos extras, lo que conllevaría a un costo de mantención mayor.