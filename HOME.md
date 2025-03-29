Bienvenido a la Wiki del Equipo 9 para la materia de Pruebas Automatizadas de Software. Aquí encontrarás toda la documentación relacionada con nuestras entregas semanales, procesos de prueba y resultados.

### Integrantes del Equipo
- [David Cruz Vargas] - [da.cruz84@uniandes.edu.co]
- [Daniel Ulloa] - [d.ulloa@uniandes.edu.co]
- [Nicolas Infante] - [n.infanter@uniandes.edu.co]
- [César Forero] - [[jc.foreroo1@uniandes.edu.co](mailto:jc.foreroo1@uniandes.edu.co)]

### Aplicación Bajo Prueba
- **Nombre de la aplicación:** [Ghost 5.110]
- **URL:** [Enlace a la aplicación](https://ghost.org/)
- **Descripción breve:** "Ghost is a powerful app for professional publishers to create, share, and grow a business around their content. It comes with modern tools to build a website, publish content, send newsletters & offer paid subscriptions to members."

## Entregas

- [Semana 1 - Exploración y Modelado](./Semana-1)
- [Semana 2 - Recolección y Análisis de Datos](./Semana-2)
- [Semana 3 - TBD](./Semana-3)
- [Semana 4 - TBD](./Semana-4)
- [Semana 5 - TBD](./Semana-5)

---

## Semana 1 - Exploración y Modelado

### Descripción General
Esta semana nos enfocamos en la exploración inicial de la aplicación, la identificación de funcionalidades clave, el desarrollo de pruebas exploratorias y la creación de modelos para entender mejor el sistema bajo prueba.

### Entregables

#### 1. Sistema de Registro de Incidencias
- **Herramienta utilizada:** GitHub Issues
- **URL de acceso:** [Enlace](https://github.com/JulioCesarForero/PruebasAutomatizadasS1C22025/issues)
- **Credenciales para tutores:** 
  - El acceso al proyecto es Publico y se han agregado las opciones correspondientes para que puedan acceder a Recursos de MIRO y OneDrive Respectivamente. 

#### 2. Funcionalidades Identificadas
| ID | Nombre | Descripción |
|----|--------|-------------|
| F01 | Crear cuenta inicial | Esta funcionalidad permite crear la cuenta para poder administrar la instancia de Ghost. |
| F02 | Crear post | Permite crear nuevos artículos (posts) para ser publicados en el sitio. También existe la posibilidad de crear borradores y/o programar la publicación de estos. |
| F03 | Configurar post | Esta funcionalidad permite configurar diversas opciones relacionadas con el artículo (post), por ejemplo, el nivel de acceso, o personalizar la url permanente al mismo. |
| F04 | Editar post | Permite actualizar cualquier contenido del artículo (post) o su configuración. |
| F05 | Despublicar post | Permite justamente despublicar un artículo para que ya no esté disponible en el sitio público. Al despublicarse se convierte automáticamente en un borrador. |
| F06 | Eliminar post | Permite eliminar por completo un artículo y todo su contenido. |
| F07 | Programar publicación del post | Como su nombre lo indica, permite seleccionar una fecha y hora en el futuro para que un artículo sea publicado en el sitio. |
| F08 | Filtrar post por estado | Permite filtrar la lista de artículos presentes en el sistema por diferentes criterios, como por ejemplo su estado o nivel de acceso. |
| F09 | Crear pages | Permite crear una Página (Pages) para que esta sea publicada. La página podrá obtener varias secciones como "header" y "footer", según como lo desee el administrador. |
| F10 | Editar pages | Permite modificar una página existente. El administrador podrá adicionar o quitar contenido de la página sin afectar la usabilidad. |
| F11 | Eliminar pages | Elimina una Página existente del sistema. En caso de que se ya no se requiera el uso de una página, esta podrá ser descartada del sistema. |
| F12 | Crear Tag | Permite agregar etiquetas personalizadas para organizar y clasificar las publicaciones del blog, facilitando la navegación y el filtrado de contenido. |
| F13 | Editar Tag | Permite modificar el nombre, slug, descripción o color de una etiqueta existente, actualizando cómo se agrupa y presenta el contenido relacionado. |
| F14 | Eliminar Tag | Elimina una etiqueta existente del sistema. Las publicaciones que la usaban ya no estarán asociadas a ella, pero no se eliminan ni modifican. |
| F15 | Selector de tema modo | Permite cambiar entre distintos estilos visuales del tema activo (modo claro u oscuro), adaptando la apariencia del sitio sin necesidad de editar el código. |
| F16 | Editar nombre de Blog | Permite personalizar el nombre del blog que aparece en el encabezado, pestañas del navegador y resultados de búsqueda, reflejando la identidad del sitio. |
| F17 | Configurar el idioma de publicación | Define el idioma principal del sitio. Afecta atributos como el `<html lang="">` y permite mostrar textos del tema traducidos si el tema incluye archivos de localización. Esta configuración se puede usar para asegurar la característica de internacionalización y traducción (Puede variar entre temas). |
| F18 | Configurar el acceso a membresías | Controla quién puede registrarse como miembro: cualquiera, solo invitados, solo miembros pagos, o nadie. Permite restringir el contenido y crear experiencias exclusivas. |

[Ver listado de funcionalidades](https://uniandes-my.sharepoint.com/:w:/g/personal/jc_foreroo1_uniandes_edu_co/ESnggiYAOMFHnQG3mTRxdm0B3F6VD-HGWQ_pN5LBfzu6yA?e=c5qCQ8)

#### 3. Inventario de Pruebas Exploratorias

[Ver inventario completo de pruebas](https://uniandes-my.sharepoint.com/:x:/g/personal/jc_foreroo1_uniandes_edu_co/EazTOIlXjXlNmr0hv0LDZKEB47yayH4Q612qcbIpa_7KFA?e=diVkOS)

#### 4. Defectos Reportados
| ID | Título | Severidad | Funcionalidad | Enlace al Reporte |
|----|--------|-----------|---------------|-------------------|
| D01 | [Título del defecto 1] | [Alta/Media/Baja] | F03 | [Enlace] |
| D02 | [Título del defecto 2] | [Alta/Media/Baja] | F05 | [Enlace] |
| ... | ... | ... | ... | ... |
| D10 | [Título del defecto 10] | [Alta/Media/Baja] | F12 | [Enlace] |

[Ver listado completo de defectos](./Defectos)

#### 5. Modelos
##### Modelo de GUI
![Modelo de GUI](./images/modelo-gui.png)

[Ver imagen en tamaño completo](./images/modelo-gui.png)

##### Modelo de Dominio
![Modelo de Dominio](./images/modelo-dominio.png)

[Ver imagen en tamaño completo](./images/modelo-dominio.png)

#### 6. Reporte Final
- [Descargar Reporte PDF](./files/Semana1-Reporte.pdf)

---

## Semana 2 - Recolección y Análisis de Datos

### Descripción General
Durante la segunda semana, nos enfocamos en la recolección y análisis de datos para entender mejor la experiencia de usuario y la calidad percibida de la aplicación bajo prueba.

### Entregables

#### 1. Estrategia de Contacto de Participantes
Describimos aquí la estrategia utilizada para contactar a los participantes de nuestro estudio:

- **Población objetivo:** [Descripción]
- **Canales de contacto:** [Redes sociales, correo electrónico, contactos personales, etc.]
- **Método de selección:** [Descripción]

#### 2. Formato de Recolección de Información
- **Método utilizado:** [Encuesta en línea / Entrevista / Grupo focal / etc.]
- **Herramienta:** [Google Forms, SurveyMonkey, etc.]
- **Enlace al instrumento:** [Enlace a la encuesta o guion de entrevista]

#### 3. Datos Recolectados
- **Número de participantes:** [Número] (mínimo 30)
- [Descargar archivo Excel con respuestas](./files/Semana2-Datos.xlsx)

#### 4. Análisis de Resultados
- **Video de análisis:** [Enlace al video]
- **Principales hallazgos cuantitativos:**
  - [Hallazgo 1]
  - [Hallazgo 2]
  - [...]
- **Principales hallazgos cualitativos:**
  - [Hallazgo 1]
  - [Hallazgo 2]
  - [...]
- **Reflexión sobre la estrategia:**
  - [Punto 1]
  - [Punto 2]
  - [...]

#### 5. Reporte Final
- [Descargar Reporte PDF](./files/Semana2-Reporte.pdf)

---

## Páginas Adicionales

### Funcionalidades
Lista detallada de todas las funcionalidades identificadas en la aplicación bajo prueba.

[Contenido detallado de las 15+ funcionalidades]

### Inventario-Pruebas
Inventario completo de pruebas exploratorias realizadas con enlaces a los videos correspondientes.

[Contenido detallado del inventario de pruebas]

### Defectos
Listado completo de los defectos encontrados y reportados en el sistema de registro de incidencias.

[Contenido detallado de los defectos]
