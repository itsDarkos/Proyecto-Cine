# CineColombia - Movie Ticket Booking Website

This is a web application for booking movie tickets, built with Flask. It provides a user-friendly interface for browsing movies, viewing details, and managing bookings. It also includes an admin panel for managing movies and users.

## Features

### User Features
- **User Authentication:** Secure user registration and login system.
- **Password Management:** Users can change their passwords.
- **Profile Management:** Users can view and update their profile information.
- **Browse Movies:** View a list of currently showing movies.
- **Movie Details:** See detailed information about each movie.
- **Session Management:** Persistent login sessions.

### Admin Features
- **Admin Dashboard:** A separate dashboard for administrative tasks.
- **User Management:** Admins can add, update, and delete user accounts.
- **Movie Management:** Admins can add, update, and delete movie listings from the database.

## Project Structure

```
.
├── app.py              # Main Flask application file
├── database.db         # SQLite database file
├── db.py               # Database connection handling
├── static/             # Static files (CSS, JavaScript, images)
│   ├── assets/         # Images and logos
│   ├── js/             # JavaScript files
│   └── styles/         # CSS stylesheets
└── templates/          # HTML templates
```

## Database Schema

The application uses an SQLite database with the following tables:

### `usuarios` table
| Column            | Type    | Description                   |
|-------------------|---------|-------------------------------|
| `id`              | INTEGER | Primary Key, Auto-increment   |
| `nombre_usuario`  | TEXT    | User's full name              |
| `email`           | TEXT    | User's email address (unique) |
| `contrasena`      | TEXT    | Hashed password               |
| `telefono`        | TEXT    | User's phone number           |
| `genero`          | TEXT    | User's gender                 |
| `direccion`       | TEXT    | User's address                |
| `fecha_nacimiento`| TEXT    | User's date of birth          |
| `user`            | TEXT    | Flag indicating a regular user|
| `administrador`   | TEXT    | Flag indicating an admin user |

### `admins` table
| Column      | Type    | Description               |
|-------------|---------|---------------------------|
| `id`        | INTEGER | Primary Key, Auto-increment |
| `UserAdmin` | TEXT    | Admin's username          |
| `PassAdmin` | TEXT    | Admin's password          |

### `peliculas` table
| Column            | Type    | Description                   |
|-------------------|---------|-------------------------------|
| `id`              | INTEGER | Primary Key, Auto-increment   |
| `nombre_pelicula` | TEXT    | Movie title                   |
| `funcion_uno`     | TEXT    | Showtime 1                    |
| `funcion_dos`     | TEXT    | Showtime 2                    |
| `funcion_tres`    | TEXT    | Showtime 3                    |
| `costo2d`         | TEXT    | Cost for 2D screening         |
| `costo3d`         | TEXT    | Cost for 3D screening         |
| `caratula`        | TEXT    | URL or path to the movie poster |
| `descripcion`     | TEXT    | Movie synopsis                |

## Getting Started

### Prerequisites

- Python 3
- Flask
- Werkzeug

### Installation and Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   cd your-repo-name
   ```

2. **Install dependencies:**
   It is recommended to use a virtual environment.
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
   pip install Flask Werkzeug
   ```

3. **Run the application:**
   ```bash
   flask run
   ```
   The application will be running at `http://127.0.0.1:5000`.

### Admin Access
- To access the admin dashboard, navigate to `/admin`.
- Default admin credentials can be found or set in the `admins` table in `database.db`.

## Usage

- **Register:** Create a new user account.
- **Login:** Access your account to view movies and manage your profile.
- **Browse:** Go to the "Cartelera" to see the list of available movies.
- **Admin Panel:** Log in as an admin to manage the site's content.
