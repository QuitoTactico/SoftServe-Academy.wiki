# 1. Static code analisis

We´ve tried to use Pylint for static code analysis to ensure that our Django project adheres to best practices in terms of code quality. We used a custom configuration file, .pylintrc, has been set up to enforce our code style, ensuring consistency across the project. This file includes specific rules and thresholds to manage warnings and errors, optimizing both development workflow and maintainability. But it didn´t work well

Key Benefits:

Early detection of syntax errors, unused variables, and potential bugs.
Ensures adherence to naming conventions and code standards.
Improves the readability and quality of the codebase.

# 2. Naming conventions

Our project follows a strict naming convention to maintain clarity and consistency:

**PascalCase** is used for naming Django models in alignment with Django's default style. This ensures that model class names are distinct and easily recognizable.
snake_case is adopted for naming functions and variables. This is the standard in Python and provides consistency across the codebase.
UPPER_CASE is reserved for constants, making them easily identifiable and ensuring that they are not unintentionally modified.
Why This Matters:

Enhances readability and reduces ambiguity in large codebases.
Promotes uniformity, making the code more maintainable and easier for teams to collaborate on.

# 3. Automatic testing

| Functionality     | Type of test | Justification |
|-------------------|--------------|---------------|
| user registration | end to end   |               |
| Profile setup     | end to end   |               |
| Path creation     | end to end   |               |
| Resourse upload   | end to end   |               |
| Content update    | end to end   |               |
<html>
<body>
<!--StartFragment-->
Functionality | Type of Test | Justification
-- | -- | --
User Registration | End-to-End | Ensures that new users can successfully create accounts and start using the platform without issues.
Profile Setup | End-to-End | Verifies that users can customize their profiles and preferences, a critical feature for personalized learning paths.
Path Creation | End-to-End | Validates that users can create new learning paths, ensuring the core functionality of the platform works as expected.
Resource Upload | End-to-End | Ensures that users can upload educational resources to their learning paths, maintaining the integrity of content management.
Content Update | End-to-End | Confirms that users can update and manage existing content, ensuring flexibility and dynamic content in the platform.

<!--EndFragment-->
</body>
</html>

# 4. Extras