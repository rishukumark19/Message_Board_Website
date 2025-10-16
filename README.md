# Django Message Board

A simple message board web application built with Python and the Django framework. This project was created as a step-by-step exercise to learn and practice core Django concepts.

## Key Concepts & Learnings

This project covers several fundamental aspects of Django development:

*   **Project & App Structure**: Setting up a Django project and creating a dedicated app (`posts`) for message board functionality.
*   **Models**: Defining a `Post` model using `django.db.models` with a `CharField` to store data. The `__str__` method is used to provide a human-readable representation of the model in the admin.
*   **Django Admin**: Registering the `Post` model to make it available in Django's powerful built-in admin interface for easy content management (CRUD operations).
*   **Views**: Implementing a `ListView` (a class-based view) to display a list of all post objects from the database.
*   **URL Routing**: Configuring URL patterns at both the project level (`django_project/urls.py`) and the app level (`posts/urls.py`) using `path()` and `include()`.
*   **Templates**: Creating a basic HTML template to render the list of posts. It uses Django's template language to loop through posts and display their titles. The project is configured to look for templates in a project-level `templates` directory.
*   **Testing**: Writing unit tests using `django.test.TestCase` to ensure the model stores data correctly and the homepage view works as expected (returns a 200 status code, uses the correct template, and displays content).

## Features

*   Displays a list of all posts on the homepage.
*   Uses Django's built-in admin to create, view, update, and delete posts.

## Tech Stack

*   Python
*   Django
*   SQLite (for development)

## Local Development Setup

To get a local copy up and running, follow these steps.

### Prerequisites

*   Python 3.x

### Setup

1.  **Clone the repository** (or navigate into your existing project directory).

2.  **Install Django**:
    ```sh
    pip install django
    ```

3.  **Apply database migrations**: This command creates the database schema based on your models.
    ```sh
    python manage.py migrate
    ```

4.  **Create a superuser**: This will allow you to access the admin panel. Follow the prompts to create a username and password.
    ```sh
    python manage.py createsuperuser
    ```

5.  **Run the development server**:
    ```sh
    python manage.py runserver
    ```

6.  **Access the application**:
    *   View the message board at `http://127.0.0.1:8000/posts/`
    *   Access the admin panel at `http://127.0.0.1:8000/admin/`