# Sección 1. Generalidades del proyecto 

## 1.1 Descripción del problema y su solución software
La Empresa SoftServe nos solicitó un Diseñador de rutas de aprendizaje Tech.

El aprendizaje permanente y autónomo es una de las principales características en la
industria de la tecnología. Es posible encontrar en internet casi todos los recursos necesarios para
aprender un lenguaje de programación, framework, tecnología o rol; pero no es tan simple encontrar
contenido curado, organizarlo más allá de una lista de enlaces, evaluarlo o compartirlo. Este proyecto
busca el desarrollo de una plataforma colaborativa para la construcción, evaluación, curación, organización
y difusión de rutas de aprendizaje orientadas a la industria de la tecnología.

Planeamos darle solución desarrollando una aplicación web, usando un framework de Javascript como React en el frontend y un framework basado en Python como son FastAPI o Django en el backend.

## 1.2 Personas y roles del proyecto
Una tabla que lista los integrantes del equipo, una forma de contacto y el rol que desempeña (desarrollador, arquitecto, analista, tester o SCRUM Máster)

|Nombre|Correo|Rol|
|-|-|-|
|Esteban Vergara Giraldo|evergarag@eafit.edu.co|Desarrollador, Arquitecto|
|Miguel Ángel Cock Cano|macockc@eafit.edu.co|Tester|
|Jonathan Betancur Espinosa|jbetancur3@eafit.edu.co|Desarrollador|
|Moises David Arrieta Hernandez|mdarrietah@eafit.edu.co|Analista|
|Pablo Baez Santamaria|pbaezs@eafit.edu.co|UX/UI, Scrum Master|

## 1.3 Público objetivo y contexto
### Público Objetivo:

- Desarrolladores de Software y Programadores:
  - Descripción: Profesionales en la industria del software que buscan mejorar o actualizar sus habilidades técnicas en lenguajes de programación, frameworks y tecnologías emergentes. Estos usuarios tienen experiencia previa en desarrollo de software y están familiarizados con conceptos técnicos avanzados.
  - Interacción con el sistema: Utilizan la plataforma para acceder a rutas de aprendizaje personalizadas y curadas que les permiten aprender de manera más eficiente y organizada. También pueden contribuir con la creación y curación de rutas, compartir recursos, y evaluar el contenido.

- Estudiantes de Tecnología:
  - Descripción: Estudiantes de carreras relacionadas con la informática, ingeniería de software, ciencias de la computación o áreas afines que buscan complementar su educación formal con conocimientos prácticos en tecnologías específicas.
  - Interacción con el sistema: Acceden a rutas de aprendizaje para guiar su autoaprendizaje, participar en evaluaciones y actividades interactivas, y colaborar con otros estudiantes en el intercambio de recursos y conocimientos.

- Profesores y Mentores:
  - Descripción: Profesionales dedicados a la enseñanza de tecnologías que buscan recursos estructurados para apoyar la formación de sus alumnos. Estos usuarios tienen experiencia en la enseñanza y buscan herramientas para facilitar el proceso de aprendizaje.
  - Interacción con el sistema: Utilizan la plataforma para crear y compartir rutas de aprendizaje con sus alumnos, evaluar el progreso de sus estudiantes, y proporcionar retroalimentación y orientación personalizada.

- Reclutadores y Empresas de Tecnología:
  - Descripción: Profesionales en recursos humanos y empresas de tecnología que buscan evaluar y mejorar las competencias técnicas de sus empleados o candidatos potenciales.
  - Interacción con el sistema: Utilizan la plataforma para diseñar rutas de aprendizaje específicas para sus empleados, evaluar habilidades técnicas y certificar el cumplimiento de las rutas de aprendizaje como parte del proceso de desarrollo profesional continuo.

- Curadores de Contenido:
  - Descripción: Expertos en diversas tecnologías que colaboran en la selección y evaluación del contenido disponible en la plataforma para asegurar su calidad y relevancia.
  - Interacción con el sistema: Participan en la creación, organización y curación de rutas de aprendizaje, evaluando y seleccionando recursos que cumplan con altos estándares de calidad.

### Contexto del Sistema:
Interacción con componentes de hardware y software como

- Frontend (Cliente):
  - Hardware: Dispositivos de los usuarios finales, que pueden incluir PCs, laptops, tablets y smartphones.
  - Software: Navegadores web modernos compatibles con React (Google Chrome, Mozilla Firefox, Safari, etc.).

- Backend (Servidor):
  - Hardware: Servidores en la nube que soportan la ejecución de aplicaciones web. Estos servidores deben ser escalables para manejar múltiples solicitudes simultáneas.
  - Software: Frameworks como FastAPI o Django, bases de datos relacionales o NoSQL (dependiendo de la elección del proyecto), y servicios de autenticación y seguridad.

- Sistemas Externos:
  - APIs de Terceros: APIs de contenido educativo.
  - Plataformas de Evaluación y Certificación: Herramientas externas que podrían integrarse para evaluar el progreso de los usuarios y emitir certificaciones. (Opcional, probablemente no se integre)

### Diagrama de contexto

[EN PROCESO]

## 1.4 Descripción del proceso de interacción

### 1. Usuario de Rutas de Aprendizaje
Esto engloba a Desarrolladores de Software, Programadores, y Estudiantes de Tecnología.

1. **Registro e Inicio de Sesión:**
   - El usuario se registra en la plataforma o inicia sesión utilizando un sistema de autenticación.

2. **Configuración del Perfil:**
   - El usuario completa su perfil indicando su nivel de conocimiento actual en diversas tecnologías, lo que desea aprender, el tiempo disponible, y sus preferencias de contenido (videos, lecturas, ejercicios, etc.).

3. **Generación de Ruta de Aprendizaje:**
   - Con base en los parámetros ingresados, la plataforma genera automáticamente una ruta de aprendizaje personalizada que incluye contenido relevante y secuencial.

4. **Consumo del Contenido:**
   - Accede a los recursos (videos, lecturas, ejercicios) proporcionados en la ruta generada.
   - Marca las secciones completadas.

5. **Evaluación y Retroalimentación:**
   - Completa evaluaciones interactivas (quizzes, ejercicios de código) para medir su comprensión.
   - Proporciona retroalimentación sobre la calidad y utilidad del contenido.

6. **Monitoreo de Progreso:**
   - Puede ver su progreso en la ruta, recibir recomendaciones adicionales, o ajustes en la ruta según nuevas preferencias.

**Inicio de Sesión/Registro → Configuración de Perfil → Generación de Ruta → Consumo de Contenido → Evaluación → Retroalimentación → Monitoreo de Progreso.**

### 2. Gestores de Contenido
Esto engloba a **Profesores, Mentores, y Curadores de Contenido.**

1. **Registro e Inicio de Sesión:**
   - El gestor de contenido se registra o inicia sesión.

2. **Creación y Curación de Contenido:**
   - Sube o vincula recursos educativos externos (videos, lecturas, ejercicios) y los clasifica según tecnologías enseñadas, habilidades requeridas, nivel de dificultad, y otros parámetros relevantes.
   - Actualiza o ajusta el contenido según las necesidades de los usuarios o la retroalimentación recibida.

3. **Asignación de Parámetros:**
   - Define tecnologías necesarias, habilidades, y niveles de conocimiento previos que el usuario debe tener para acceder al contenido.

4. **Monitoreo y Evaluación del Uso del Contenido:**
   - Monitorea el uso del contenido a través de un panel de control.
   - Proporciona recomendaciones y actualizaciones basadas en las estadísticas de uso y el feedback recibido.

**Inicio de Sesión/Registro → Creación y Curación de Contenido → Asignación de Parámetros → Monitoreo del Uso del Contenido**


[DIAGRAMA DE FLUJO EN PROCESO]

## 1.5 Glosario de términos 
Identifique e incluya una definición de los conceptos, términos o
expresiones particulares al problema que se está trabajando.

# Sección 2. Determinación de necesidades

## 2.1 Determinación de necesidades
## Técnicas elaboración de requisitos
### Entrevistas:
Las entrevistas son reuniones bien puede ser virtual o presenciales, en las que se plantean una serie de preguntas para obtener las correspondientes respuestas en el contexto de un determinado dominio de problemas para así licitar los requisitos del sistema tanto funcionales como no funcionales por medio de unas historias de usuario.
### Reuniones:
Se utilizará un esquema de reuniones periódicas con el objetivo de informar los avances del desarrollo, así como corregir problemas o discrepancias entre el requisito del usuario y el sistema desarrollado en caso de que haga falta, con el objetivo de encaminar toda la solución hacia la satisfacción y cumplimiento de requisitos correctamente.
## Sesiones: Visitar la página: "Evidencias de ceremonias"




## 2.2 Exploración de antecedentes y aplicaciones similares
Identifique por lo menos 3 aplicaciones que tengan funcionalidades
similares a las que se tiene planeado implementar en el proyecto. Por
cada aplicación identificada, indique URL de acceso, agregue pantallas
de la aplicación y también una breve descripción del factor que
diferencia a esta aplicación versus la que se está construyendo.

| Coursera  | Udemy | edX |
| ------------- | ------------- | ------------- |
| [Coursera](https://www.coursera.org/)  | [Udemy](https://www.udemy.com/)  | [edX](https://www.edx.org/) |
| ![image](https://github.com/user-attachments/assets/b9f9cbbb-f773-4eba-9834-0c0b271a0d2c)  | ![image](https://github.com/user-attachments/assets/12b21e46-1c2c-4a2e-9d8f-87953ae5bb61)  | ![image](https://github.com/user-attachments/assets/bf942b1b-edb4-4d72-af0e-424d2d15c6d9) |
| Coursera ofrece una amplia variedad de cursos y especializaciones pero su enfoque es más generalizado. Nuestra plataforma se destaca por la personalización profunda basada en el análisis de las interacciones y las inteligencias individuales de cada usuario, lo que permite crear rutas de aprendizaje únicas y adaptadas a cada necesidad.  | Udemy es una plataforma masiva de cursos online, pero su enfoque es más centrado en la oferta y demanda de cursos, nuestro enfoque se diferencia en que el aprendizaje es más personalizado ya que cada persona tiene su propio ritmo y las rutas se moldean a las inteligencias individuales, no a la producción en masa  | edX ofrece cursos de alta calidad, sin embargo, su estructura tiende a ser rígida y por ende, poco flexible, por lo que nuestro enfoque se basa en aumentar la flexibilidad para mejorar la experiencia de usuario ofreciendo una experiencia más inmersiva y atractiva |


# Sección 3. User story mapping y backlog del producto

## 3.1 Story mapping
Realice el Story Mapping del sistema que se va a desarrollar; éste
puede realizarse en páginas como Canva o Miro. Anexar el link al story
mapping.

## 3.2 Backlog del producto
Diligenciar el Backlog del producto en la plataforma de gestión de
proyectos. En esta sección de la Wiki, anexar una captura de pantalla
de dicho backlog.

Deben ser al menos 20 historias de usuario, reunidas en épicas.
Las historias de usuario relacionadas a requisitos no funcionales
deben tener algo que las diferencie de las demás, por ejemplo,
nombrarlas como HU NF.

# Sección 4. Sprint Backlog

## 4.1 Sprint Backlog
Detalle las historias de usuario asignadas para el siguiente Sprint
(Sprint 1), esto implica especificar criterios de aceptación, integrante
responsable de la historia, tareas que se deben cumplir para realizar
las historias de usuario y estimación de esfuerzo.

# Sección 5. Prototipos iniciales

## 5.1 Prototipos iniciales 
Por cada actividad identificada en el diagrama de procesos presente
la pantalla que apoyaría esta actividad. Por ejemplo: si el usuario debe
registrarse la primera vez que ingresa al sistema, presente la pantalla
de registro. Si luego el usuario debe reportar el ingreso, entonces
muestre la pantalla para reportar el ingreso.
Es posible usar herramientas para diseño de prototipos o mockups:
balsamiq, Adobe xd, figma 