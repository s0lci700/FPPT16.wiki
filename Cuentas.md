# Cuentas Directory
## Overview
The Cuentas directory is responsible for handling user accounts within the application. It includes functionalities for user authentication, registration, profile management, and more.

## Files and Components
### 1. admin.py
This file contains configurations for the Django admin interface, allowing administrators to manage user accounts.

### 2. apps.py
Defines the application configuration for the Cuentas module.

### 3. backends.py
Implements custom authentication backends if any.

### 4. forms.py
Contains forms related to user accounts, such as registration and profile editing forms.

### 5. Migrations
Handles database schema changes related to user accounts.

### 6. models.py
Defines the data structure related to accounts, such as the User model.

**CustomUser Model**
The CustomUser model extends Django's AbstractUser and represents a user within the application. It includes the following fields:

* role: Specifies the role of the user, with choices including "Alumno" (Student), "Profesor" (Teacher), or "No especificado" (Not specified).
* email: The unique email address of the user.
* first_name: The first name of the user (optional).
* last_name: The last name of the user (optional).
* avatar: An image field for the user's avatar, with a default image provided.
* birth_date: The birth date of the user (optional).
* date_joined: Automatically records the date the user joined.
* last_login: Automatically records the last login date.

The CustomUser model also includes a custom manager CustomUserManager for creating regular users and superusers.

###  StudentProfile Model
The StudentProfile model represents the profile of a student and includes the following fields:

* user: A one-to-one relationship with the CustomUser model, limited to users with the role "Alumno."
* year: Specifies the year of study, with choices including "Tercer Año" (Third Year) or "Cuarto Año" (Fourth Year).

### TeacherProfile Model
The TeacherProfile model represents the profile of a teacher and includes the following fields:

* user: A one-to-one relationship with the CustomUser model, limited to users with the role "Profesor."
These models provide a flexible structure for managing different user roles and profiles within the application. The CustomUser model serves as the base, with additional profile models for students and teachers to store specific information related to those roles.


### 7. signals.py
Handles signals for actions like user creation, allowing for additional logic to be executed when certain events occur.

### 8. Static Files
Includes CSS files for styling the user-related views.

### 9. Templates
Contains HTML templates for various user-related views, such as registration, profile details, user lists, etc.

### 10. urls.py
Configures the URL patterns for account-related views.

### 11. views.py
Handles the logic for account-related views, such as login, logout, profile display, etc.

### 12. templatetags/custom_filters.py
Defines custom template filters that can be used within the templates.

### 13. tests.py
Contains tests for the account-related functionalities.

## Usage Examples
User Registration
To register a new user, navigate to the registration URL and fill out the registration form.

´´´html
`<!-- Example of registration form in templates/register_view.html -->`
`<form action="/register/" method="post">`
  `<!-- Form fields here -->`
`</form>`
´´´
User Profile
User profiles can be viewed and edited through the profile detail view.

`python`
`# Example view in views.py`
`def profile_detail(request, user_id):`
  `# Logic to display and edit user profile`