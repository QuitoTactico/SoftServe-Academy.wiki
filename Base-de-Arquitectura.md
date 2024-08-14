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
Enumerar y describir los componentes de la arquitectura del
proyecto, entendiendo como componente una parte modular y
autocontenida que desempeña una función específica dentro del
sistema más grande. Cada componente tiene su propia funcionalidad
y puede interactuar con otros componentes a través de interfaces
definidas.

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