# Portafolio Módulo 6 – Autenticación con Django

Aplicación web desarrollada con Django que implementa un sistema de autenticación de usuarios para un e-commerce básico.

## Requisitos

- Python 3.14
- Django 6.0.6

## Instalación y ejecución

1. Clona el repositorio:
```bash
   git clone https://github.com/tu-usuario/tu-repo.git
   cd tu-repo
```

2. Crea y activa el entorno virtual:
```bash
   python -m venv venv

   # Windows
   venv\Scripts\activate

   # Mac/Linux
   source venv/bin/activate
```

3. Instala las dependencias:
```bash
   pip install -r requirements.txt
```

4. Aplica las migraciones:
```bash
   python manage.py migrate
```

5. Ejecuta el servidor:
```bash
   python manage.py runserver
```

6. Abre el navegador en `http://127.0.0.1:8000/`

## Rutas principales

| Ruta | Descripción |
|---|---|
| `/` | Página de inicio |
| `/login/` | Iniciar sesión |
| `/register/` | Crear cuenta nueva |
| `/dashboard/` | Panel del usuario (requiere autenticación) |
| `/logout/` | Cerrar sesión |

## Usuario de prueba

| Campo | Valor |
|---|---|
| Usuario | admin |
| Contraseña | (la que definiste al crear el superusuario) |

## Evidencia

### Registro de usuario
![Registro](evidencia/registro.png)

### Inicio de sesión
![Login](evidencia/login.png)

### Vista protegida
![Dashboard](evidencia/dashboard.png)