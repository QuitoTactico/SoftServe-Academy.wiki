## 1. Alcance 

El sistema propuesto es una plataforma de aprendizaje colaborativa orientada a la creación, evaluación, curación, organización y difusión de rutas de aprendizaje en el ámbito tecnológico. El sistema permitirá a los usuarios acceder a recursos educativos externos, organizar estos recursos en rutas de aprendizaje personalizadas, y evaluar su progreso a través de actividades interactivas.

**Características Incluidas en el Alcance:**
- **Creación de Rutas de Aprendizaje:** Los usuarios podrán crear rutas de aprendizaje personalizadas que integren contenido externo, como videos y tutoriales, mediante enlaces o contenido embebido.
- **Curación de Contenidos:** Profesores, mentores, y curadores de contenido podrán seleccionar, evaluar y organizar recursos educativos externos, asegurando su relevancia y calidad.
- **Evaluación de Progreso:** Los usuarios podrán realizar evaluaciones interactivas para medir su comprensión del material y recibir retroalimentación basada en su rendimiento.
- **Generación de Recomendaciones:** La plataforma generará recomendaciones de rutas de aprendizaje basadas en el perfil, preferencias, y progreso del usuario.
- **Interfaz de Usuario Intuitiva:** El sistema contará con una interfaz de usuario amigable, desarrollada con React, que permitirá una fácil navegación y uso.

**Límites del Sistema:**
- **Dependencia de Contenido Externo:** El sistema no alojará contenido propio, sino que dependerá completamente de enlaces a tutoriales, videos y otros recursos educativos externos.
- **No Integración de Certificaciones:** No se incluirán plataformas de evaluación y certificación externas; sin embargo, es posible que en futuras versiones se considere su integración.

**Producto Mínimo Viable (PMV):**
El PMV incluirá las funcionalidades básicas necesarias para permitir a los usuarios crear y seguir rutas de aprendizaje personalizadas, curar y organizar contenido externo, y evaluar su progreso mediante actividades interactivas. Este primer lanzamiento permitirá validar la viabilidad del sistema y recoger retroalimentación de los usuarios para futuras iteraciones.

El alcance del sistema está diseñado para ofrecer una solución enfocada y eficiente a las necesidades actuales del aprendizaje autónomo en la industria tecnológica, maximizando el uso de recursos existentes en la web sin necesidad de crear o gestionar contenido propietario.

## 2. Descripción de los componentes

### Component Description

In the architecture of the learning platform, we have defined several modular components, each performing a specific function within the larger system. These components are self-contained, allowing for easy integration and maintenance. Below is a list and description of these components:

1. **Authentication:**
   - **Description:** This component is responsible for managing the security and access to the system. Its primary function is to verify the identity of users attempting to access the platform, ensuring that only authorized users can interact with the various services.
   - **Functionality:** Provides login, new user registration, password recovery, and multi-factor authentication services. This component is critical for protecting users' personal information and learning routes.
   - **Interaction:** It primarily interacts with the **Account** component to access the user details necessary for authentication and with the **Users** component to validate credentials.

2. **Account:**
   - **Description:** This component manages all information related to user accounts, such as profiles, personal settings, and preferences.
   - **Functionality:** Allows users to create, update, and delete their accounts, as well as configure their preferences to personalize the learning experience. It also manages the linking of accounts with other services or external platforms.
   - **Interaction:** It interacts with the **Authentication** component to validate credentials and with the **Users** model to store and retrieve user profile information.

3. **Learning Route Interface:**
   - **Description:** This component provides the interface through which users interact with learning routes. It is the central point for accessing, organizing, and tracking progress in learning routes.
   - **Functionality:** Allows users to view learning routes, mark content as completed, and receive recommendations based on their progress and preferences. It also supports the creation and customization of new routes.
   - **Interaction:** This component interacts with the **Learning Routes** models to fetch and display learning routes and with the **Resources** models to integrate and display educational content.

4. **Users:**
   - **Description:** This component represents the users within the system, storing all relevant information such as name, email, knowledge level, and learning preferences.
   - **Functionality:** Manages the creation and modification of user records, allowing other components to access this information to personalize the learning experience.
   - **Interaction:** It interacts with the **Authentication** and **Account** components to manage credentials and user profiles.

5. **Resources:**
   - **Description:** This component represents the various educational resources used in the learning routes, such as videos, articles, and interactive exercises.
   - **Functionality:** Stores information about the resources, including links, descriptions, and parameters such as difficulty level or covered technologies. It is crucial for the curation and organization of content.
   - **Interaction:** It is mainly used in the **Learning Route Interface** component to integrate and display resources within the learning routes.

6. **Learning Routes:**
   - **Description:** This component defines the learning routes that users follow to acquire new skills or knowledge. A route may consist of several resources organized sequentially.
   - **Functionality:** Allows the creation, modification, and storage of learning routes, including the association of resources and the definition of parameters such as the required knowledge level.
   - **Interaction:** It is closely linked with the **Learning Route Interface** component to display, organize, and update learning routes, and with the **Users** component to customize routes according to the user's profile.

## 3. Dimensión del sistema

- **Escalabilidad:**
  - **Crecimiento de usuarios y contenido:** Escalabilidad horizontal para agregar al menos 1000 usuarios adicionales por mes sin degradación del rendimiento. Capacidad de integrar al menos 100 nuevos recursos externos diariamente.

- **Rendimiento:**
  - **Tiempos de carga:** El tiempo de carga de cualquier recurso debe ser inferior a 3 segundos en un entorno con un ancho de banda de al menos 10 Mbps.
  - **Manejo de volumen:** Soportar simultáneamente al menos 1000 usuarios concurrentes con una latencia de respuesta de servidor no mayor a 200 ms.

- **Adaptabilidad:**
  - **Rutas de aprendizaje adaptativas:** Implementar un sistema que ajuste las recomendaciones de contenido en menos de 1 minuto después de que un usuario cambie sus preferencias.

## 4. Req no funcionales

- **Seguridad:**
  - **Autenticación:** Implementar autenticación de usuario con contraseña.

- **Usabilidad:**
  - **Interfaz intuitiva:** Realizar pruebas de usabilidad con al menos un grupo representativo de 5 a 10 usuarios para obtener una tasa de éxito en la realización de tareas clave de al menos el 95%.
  - **Experiencia de usuario:** El tiempo máximo para completar las principales tareas de la plataforma no debe exceder los 3 clics o 15 segundos.

- **Accesibilidad:**
  - **Cumplimiento de estándares:** Satisfacer pruebas de accesibilidad que garanticen una conformidad del 100% en las funciones principales de la plataforma.

## 5. Diagrama de clases
Desarrolle el diagrama de clases del proyecto – este diagrama de
clases se enfocará en el dominio de la aplicación (elementos del
negocio). Enfóquese en los modelos, olvídese de los controladores, u
otras clases adicionales programadas

## 6.Diagrama de componentes del sistema
Diagrama que describa la solución arquitectónica del sistema, ver
imagen de ejemplo debajo. Justifique la selección arquitectónica
hecha acorde al tipo de aplicación y los requisitos no funcionales
prioritarios