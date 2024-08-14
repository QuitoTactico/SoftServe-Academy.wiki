## 1. Alcance 
Se refiere al alcance del sistema, que hará y hasta donde se realizará,
se complementa además con el producto mínimo viable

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