# Usability testing

[FORM THAT WE MADE](https://forms.office.com/Pages/ResponsePage.aspx?id=XrX3mb6ce0aBQ5GXgpGK-xboB9vDj4JKsVNPef03kpJUNUtWNE4xWUxPMUExQUg0RUg3MlpGTU05Ty4u)

### Introduction

This part of the survey describes the purpose of the **Softserve Academy** application, a platform designed to create online learning paths, where users can access centralized resources in an organized way. The test asks participants to perform several steps within the app, such as creating an account, setting up their preferences, and completing a learning path with Python as the target skill.

The purpose of the test is to evaluate the **usability**, focusing on how **intuitive** the interface is, its **visual aesthetics**, and the **functionality** of the platform. This will help gather feedback on how users perceive the overall experience and whether it meets the expectations of facilitating the learning process in a fast and personalized manner.

<img src="https://github.com/user-attachments/assets/4516423d-e501-4482-bb5a-bf555a6b97fa" alt="micrsoft forms test" width="600">

### Design

This part of the survey is designed for users to share their opinion on how easy they found the application to use. They are asked about their experience with things like signing up, using the control panel, customizing their preferences, and navigating through different sections. In addition to a rating from 1 to 5, they are optionally asked to explain their answers, which helps to better understand if there was anything they didn’t like or if they encountered any problems.

<img src="https://github.com/user-attachments/assets/fcfa45df-3bd6-4d70-987f-68b5d26afa41" alt="micrsoft forms test" width="600">

### Creativity

This part of the survey focuses on the creativity and innovation of the application. Users are asked whether they consider the app to be novel or disruptive in the market. The idea is for users to give a rating from 1 to 5, depending on how much they feel the app offers something different or innovative. Then, they are optionally asked to justify their answer by explaining what aspects of the app seem original or different to them, or, if they think it doesn't bring anything new, why they believe that.

<img src="https://github.com/user-attachments/assets/c756e2d4-4239-40ec-b56a-7d6428cce5cc" alt="micrsoft forms test" width="600">

### Viability

This part of the survey focuses on evaluating the viability of the application, specifically whether it effectively fulfills its intended purpose. In this case, the question seems to ask whether the application successfully creates and displays routes as it was designed to. Users rate how well they believe the app performs this specific function, and then, optionally, they can justify their rating by explaining whether they were able to complete these actions smoothly or if they encountered any difficulties.

<img src="https://github.com/user-attachments/assets/842d64e4-8aaf-47f7-b971-2180b8adf821" alt="micrsoft forms test" width="600">

### Esthetics

This part of the survey focuses on understanding how visually appealing the application is to users. They are asked to evaluate the design and general appearance of several important sections of the app. The goal is to determine whether users find the application visually pleasant and whether its design contributes to a positive user experience. They also have the opportunity to justify their ratings, which provides valuable insight into which areas of the visual design may need improvement.

<img src="https://github.com/user-attachments/assets/99572a7c-4294-4991-869e-4dde31e2179d" alt="micrsoft forms test" width="600">

## Error reports:

[EXCEL WITH CALCULATED AVERAGES](https://eafit-my.sharepoint.com/:x:/g/personal/macockc_eafit_edu_co/ETCrPm2X075LnROWs0dhxKIBIE8BZk70KM6A7GoHyZQpkA?)

<img src="https://github.com/user-attachments/assets/388cab44-f026-4cdc-83f3-12683b94cde8" alt="micrsoft forms test stats" width="600">
<img src="https://github.com/user-attachments/assets/85e146dc-46f4-41e7-8929-e3156e68fd33" alt="excel with the info" width="600">

Design: The average score is 3.7. It's not bad, but there's room for improvement. Users think the design could be a bit easier to use, mostly in the parts of the profile since they didn't know how to fill some information.

Creativity: It scored 4.2, which is pretty good. Users see the app as innovative, but there’s always room to make it feel more unique or different.

Viability: The average here is 4, meaning the app serves its purpose, but there may be small issues that didn’t work perfectly for some users. Overall, it's on the right track.

Aesthetics: With a 3.96, most people think the app looks good, but there are a few details that could be improved to make it more visually appealing like in the design the profile was really simple in comparison to the other views.

# Functional testing

## Plan

To test our application we focus on doing E2E testing simulating all the user stories, like how the user enters the application, creates an account, logs ing, updates their profile, creates a learning route and enters a content. We made tests for the admin too, how he adds a new content to the page and how he creates an skill. 

Some parts o the test where made to be like random with the user imputing a random information in the page, like selecting between, video, text or audio for their preferences, some others where made to test the complete path of a given user.

We use Playwright as our testing tool at the end for this sprint, playwright allowed us to create the user tests with ease.

While the test where being made we manage to find many bugs of how the application behaves, but most of the come to the conclusion that we are missing information in the database, but the app worked in the parts where the data base has information.

We didn't plan any unit testing since like we saw in the class it didn't look feasible, for example testing the database alone didn't give us the whole perspective of how the user interacted with it, we may do unit testing in the future to test something like performance but we see that it's best to keep doing and improving E2E testing since most of the problems can be seen through it.

## Error reports:

### Here we can see the result view that playwright gives us to analyze where the app failed

<img src="https://github.com/user-attachments/assets/f148b371-d3d7-4efd-b5cc-10fc21a7f4cc" alt="playwright test result example" width="600">
<img src="https://github.com/user-attachments/assets/cbd22855-be84-4f41-a422-79e4b855c6ac" alt="playwright test result example" width="600">

### Error Report 1: Error when selecting video as content preference

    Title: Error when trying to create content with video preference selected
    Description: When the user selects video as the preferred content type, the application fails to create the content. This prevents further interaction with the application and blocks access to the learning route.
    Steps to Reproduce: 
    1. Log in
    2. Updating the profile selecting Video as content
    3. Selecting a technology
    4. And creating a learning path
    Expected Result: The application should allow the user to create content with video preference and provide access to the learning route.
    Actual Result: The user is unable to create content, and access to the learning route is blocked.
    Severity: High
    Environment:
        Operating System: Windows 10
        Node.js version: 21
        Playwright version: Latest
        Python version: 3.12
        Django version: 5.1

![WhatsApp Image 2024-09-09 at 6 48 49 PM](https://github.com/user-attachments/assets/d7195836-a55f-4f29-8f8a-a01b2331cda4)

### Error Report 2: Error when selecting audio as content preference

    Title: Error when trying to create content with audio preference selected
    Description: The application fails to create content when audio is selected as the preferred content type. This blocks access to the learning route and prevents the user from using the application.
    Steps to Reproduce: 
    1. Log in
    2. Updating the profile selecting Video as content
    3. Selecting a technology
    4. Creating a learning path
    Expected Result: The application should allow content creation when audio is selected and give access to the learning route.
    Actual Result: The user is unable to create content, and the learning route is inaccessible.
    Severity: High
    Environment:
        Operating System: Windows 10
        Node.js version: 21
        Playwright version: Latest
        Python version: 3.12
        Django version: 5.1

![WhatsApp Image 2024-09-09 at 6 48 49 PM](https://github.com/user-attachments/assets/d7195836-a55f-4f29-8f8a-a01b2331cda4)

### Error Report 3: User can log in while already logged in

    Title: Ability to log in when already logged in
    Description: The system allows a user to log in again even when they are already logged into their account. The previous session's data is not retained, and no security vulnerabilities were identified, but it disrupts access to the previous session's data.
    Steps to Reproduce: 
    1. Log in
    2. Go home
    3. Go to the log in view through the searching bar
    4. Log in again
    Expected Result: The system should prevent a user from logging in again while they are already logged in.
    Actual Result: A user can initiate a second login, which results in the loss of access to the previous session’s data.
    Severity: Low
    Environment:
        Operating System: Windows 10
        Node.js version: 21
        Playwright version: Latest
        Python version: 3.12
        Django version: 5.1

![image](https://github.com/user-attachments/assets/8b635f3a-c359-4afc-9d0d-0c63d8d8da02)

### Error Report 4: Negative time values can be set for resource preferences

    Title: Negative time values allowed when setting preferences
    Description: The application allows users to enter negative time values when configuring preferences, causing the system to malfunction.
    Steps to Reproduce: 
    1. Log in
    2. Go in to preferences
    3. Fill time with negative values
    4. Create a learning route
    Expected Result: The system should validate inputs and prevent negative time values from being entered.
    Actual Result: Users are able to input negative time values, causing the application to crash.
    Severity: Medium
    Environment:
        Operating System: Windows 10
        Node.js version: 21
        Playwright version: Latest
        Python version: 3.12
        Django version: 5.1

![image](https://github.com/user-attachments/assets/4a87a722-4603-4bd7-a22f-3824cb87933f)

### Error Report 5: Unrealistic large time values allowed in preferences

    Title: Unrealistically large time values allowed in preferences
    Description: The system allows users to input excessively large time values when configuring preferences, which causes the application to behave unrealistically.
    Steps to Reproduce: 
    1. Log in
    2. Go in to preferences
    3. Fill time with excessively large values
    4. Create a learning route
    Expected Result: The system should set reasonable limits for the time values allowed in preferences.
    Actual Result: Users can input extremely large time values, although the application continues to function.
    Severity: Low
    Environment:
        Operating System: Windows 10
        Node.js version: 21
        Playwright version: Latest
        Python version: 3.12
        Django version: 5.1

![image](https://github.com/user-attachments/assets/4a87a722-4603-4bd7-a22f-3824cb87933f)

# Software quality

## 1. Static code analysis

We tried to use Pylint for static code analysis to ensure that our Django project adheres to best practices in terms of code quality. We used a custom configuration file, .pylintrc, has been set up to enforce our code style, ensuring consistency across the project. This file includes specific rules and thresholds to manage warnings and errors, optimizing both development workflow and maintainability. But it didn´t work well

### Key Benefits:

Early detection of syntax errors, unused variables, and potential bugs.
Ensures adherence to naming conventions and code standards.
Improves the readability and quality of the codebase.

## 2. Naming conventions

Our project follows a strict naming convention to maintain clarity and consistency:

- **PascalCase** is used for naming Django models in alignment with Django's default style. This ensures that model class names are distinct and easily recognizable.
- **snake_case** is adopted for naming functions and variables. This is the standard in Python and provides consistency across the codebase.
- **UPPER_CASE** is reserved for constants, making them easily identifiable and ensuring that they are not unintentionally modified.

### Why This Matters?

- Enhances readability and reduces ambiguity in large codebases.
- Promotes uniformity, making the code more maintainable and easier for teams to collaborate on.

## 3. Automatic testing

Functionality | Type of Test | Justification
-- | -- | -- |
User Registration | End-to-End | Ensures that new users can successfully create accounts and start using the platform without issues. |
Profile Setup | End-to-End | Verifies that users can customize their profiles and preferences, a critical feature for personalized learning paths. |
Path Creation | End-to-End | Validates that users can create new learning paths, ensuring the core functionality of the platform works as expected. |
Resource Upload | End-to-End | Ensures that users can upload educational resources to their learning paths, maintaining the integrity of content management. |
Content Update | End-to-End | Confirms that users can update and manage existing content, ensuring flexibility and dynamic content in the platform. |

## 4. Extras

We manage to implement a Github Actions that tracks when a user does a push to the main branch, runs the apps and its tests to make sure that the bare minimum of the app is working and saves the result.

![gitActions2](https://github.com/user-attachments/assets/d57cef4f-2407-4b8a-b8f7-6f4959811c0a)

![a huevoooo](https://github.com/user-attachments/assets/17e2f057-c429-4c08-b6cc-e7cf2909ea7d)


## Error reports:

### When we tried to use Pylint, we couldn’t manage to make it work. The reason for the problem was that when we ran the analysis, the program also analyzed the libraries we used. If the libraries didn’t follow our conventions, the program failed and gave us the following console prompt.

```bash
PS C:\Users\USuario\Desktop\Code\py\SoftServe-Academy> pylint .\home\
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "C:\Users\USuario\AppData\Local\Programs\Python\Python312\Scripts\pylint.exe\_main_.py", line 7, in <module>
  File "C:\Users\USuario\AppData\Local\Programs\Python\Python312\Lib\site-packages\pylint\_init_.py", line 34, in run_pylint
    PylintRun(argv or sys.argv[1:])
  File "C:\Users\USuario\AppData\Local\Programs\Python\Python312\Lib\site-packages\pylint\lint\run.py", line 162, in _init_
    args = _config_initialization(
           ^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\USuario\AppData\Local\Programs\Python\Python312\Lib\site-packages\pylint\config\config_initialization.py", line 45, in _config_initialization
    config_data, config_args = config_file_parser.parse_config_file(
                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\USuario\AppData\Local\Programs\Python\Python312\Lib\site-packages\pylint\config\config_file_parser.py", line 126, in parse_config_file
    return _RawConfParser.parse_config_file(file_path, self.verbose_mode)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\USuario\AppData\Local\Programs\Python\Python312\Lib\site-packages\pylint\config\config_file_parser.py", line 113, in parse_config_file
    return _RawConfParser.parse_ini_file(file_path)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\USuario\AppData\Local\Programs\Python\Python312\Lib\site-packages\pylint\config\config_file_parser.py", line 40, in parse_ini_file
    parser.read_file(fp)
  File "C:\Users\USuario\AppData\Local\Programs\Python\Python312\Lib\configparser.py", line 705, in read_file
    self._read(f, source)
  File "C:\Users\USuario\AppData\Local\Programs\Python\Python312\Lib\configparser.py", line 999, in _read
    for lineno, line in enumerate(fp, start=1):
                        ^^^^^^^^^^^^^^^^^^^^^^
  File "<frozen codecs>", line 322, in decode
  File "C:\Users\USuario\AppData\Local\Programs\Python\Python312\Lib\encodings\utf_8_sig.py", line 69, in _buffer_decode
    return codecs.utf_8_decode(input, errors, final)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
UnicodeDecodeError: 'utf-8' codec can't decode byte 0xff in position 0: invalid start byte
```


# User Tests

[=====FORM=====](https://forms.office.com/Pages/ResponsePage.aspx?id=XrX3mb6ce0aBQ5GXgpGK-xGKJbYvVRZCknlc22-1igVUQTcwV0c1OUJIVUIyMVdIMFBETkg0VFRGRC4u)

## Protocolo de investigación de usuarios
SoftServeAcademy

## Objetivo principal
Evaluar la usabilidad de la plataforma web para garantizar una experiencia eficaz, eficiente y satisfactoria en la creación y seguimiento de rutas de aprendizaje personalizadas en el sector tecnológico.

### Logística de la prueba
Se evaluará la interacción de los usuarios con las funcionalidades clave del sistema, como la creación de rutas de aprendizaje, el seguimiento del progreso y la personalización de contenido, mediante una serie de tareas predefinidas que medirán la eficiencia y satisfacción de los usuarios al realizar estas actividades.

### Lugar: Donde la persona decida, ya que se le enviara un forms para solucionar la prueba.
### Fecha: Por decidir.
### Duración: 5:00 - 20:00 min
### Personas:
-	Compañeros de universidad.
-       Familiares del grupo.
### Equipos:
-	Equipos personales debido a que la prueba ya esta desplegada.

## Flujo de actividades de una sesión
Una vez se encuentre el equipo evaluador se realizarán las siguientes actividades:
1.	Adecuación del equipo para la prueba.
2.	Contextualización del usuario de prueba.
3.	Ejecución de la sesión (Realización de tareas y preguntas).
4.	Agradecimiento al usuario por su participación en la investigación.

## Hipótesis, tareas y preguntas
Hipótesis: El proceso de registro es claro y fácil de completar.
Tarea: Completar el proceso de registro.
Pregunta: ¿Encontraste algún obstáculo o confusión durante el proceso de registro?

Hipótesis: Los usuarios pueden iniciar sesión sin problemas.
Tarea: Iniciar sesión en la plataforma.
Pregunta: ¿Pudiste iniciar sesión sin error? Si no, ¿qué problema encontraste?

Hipótesis: La configuración del perfil es intuitiva y fácil de usar.
Tarea: Configurar el perfil de usuario.
Pregunta: ¿Hubo alguna parte de la configuración de perfil que consideres confusa o complicada?

Hipótesis: El proceso de creación de rutas es sencillo y no presenta dificultades.
Tarea: Crear una nueva ruta de aprendizaje.
Pregunta: ¿Pudiste crear una ruta sin problemas? ¿Qué cambiarías de este proceso?

Hipótesis: Los usuarios pueden acceder a los cursos sin inconvenientes y la información del curso es clara.
Tarea: Ingresar a un curso desde la ruta de aprendizaje.
Pregunta: ¿Pudiste ingresar al curso sin inconvenientes? ¿Te pareció clara la información del curso?


![Microsoft Forms-1](https://github.com/user-attachments/assets/58c7925e-6623-404a-9b31-534d93e7c0e7)

![Microsoft Forms-2](https://github.com/user-attachments/assets/3cb22c2a-ea17-4996-95e9-63b92a49673e)

![Microsoft Forms-3](https://github.com/user-attachments/assets/ff57db74-f33a-4569-b819-dec1fa68ca89)

![Microsoft Forms-4](https://github.com/user-attachments/assets/f3239a8c-0265-4944-bcff-b6faf811628d)

![Screenshot_4](https://github.com/user-attachments/assets/6409d56d-7313-432d-8ba6-f30ab13b8390)
![Screenshot_5](https://github.com/user-attachments/assets/e1aef262-dae8-44d3-9853-0a2856b25ad3)
![Screenshot_6](https://github.com/user-attachments/assets/ebe28324-3970-48d8-88d1-9acff21718d8)

