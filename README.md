<div align="center">
  <img src="./assets/banner.svg" alt="INSCRIB System — gestión escolar en una sola aplicación" width="100%" />
</div>

# INSCRIB System

**Inscripciones, representantes y administración escolar en una sola aplicación.**

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.1-000000?style=flat-square&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)](https://www.sqlalchemy.org/)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](./LICENSE)

## Qué resuelve

Gestionar inscripciones escolares suele terminar en tres lugares distintos: una
hoja de cálculo, un formulario y una carpeta de documentos. INSCRIB System une
el sitio público, el portal del representante y el panel administrativo en una
sola aplicación Flask.

Está construido para la **U.E. Dr. José Manuel Cova Maza** y sirve como base
para cualquier institución que necesite digitalizar su proceso de inscripción.

## Capturas

| Sitio público | Acceso administrativo |
|---|---|
| ![Sitio público](./assets/home.png) | ![Iniciar sesión](./assets/login.png) |

## Funciones

### Sitio público

- Página de inicio con noticias, programas y galería.
- Secciones de nosotros, requisitos, contacto y preguntas frecuentes.
- Formulario de contacto con almacenamiento de mensajes.
- Diseño responsive con navegación móvil.

### Portal del representante

- Registro e inicio de sesión.
- Gestión de estudiantes del representante.
- Inscripción en línea por grado y año escolar.
- Actualización de perfil y cambio de contraseña.
- Recuperación de acceso.
- Descarga de constancia de inscripción en PDF.

### Panel administrativo

- Dashboard con indicadores y registro de auditoría.
- Usuarios con roles (`admin`, `secretario`, `docente`).
- CRUD de estudiantes, representantes y matrículas.
- Años escolares, grados y requisitos.
- Configuración del sitio, noticias, programas y galería.
- Bandeja de mensajes de contacto.
- Reportes y constancias.

## Seguridad

| Control | Implementación |
|---|---|
| Contraseñas | Hash con bcrypt |
| Sesiones | JWT HS256 (8 h) con respaldo de sesión |
| Roles | Decoradores por rol en las rutas administrativas |
| Cabeceras | Flask-Talisman |
| Rate limiting | Flask-Limiter (200/día, 50/hora por IP) |
| Auditoría | Tabla `REGISTRO_AUDITORIA` con usuario, acción y detalle |
| Subidas | Extensiones de imagen permitidas y límite de 16 MB |
| Producción | `config_prod.py` exige `SECRET_KEY` y activa cookies seguras |

> Antes de publicar una instancia, cambia las credenciales de demostración y
> define `SECRET_KEY` y `JWT_SECRET_KEY` con valores largos y aleatorios.

## Stack

| Capa | Tecnología |
|---|---|
| Backend | Python, Flask 3.1, Flask-SQLAlchemy |
| Base de datos | SQLite en desarrollo, PostgreSQL en producción |
| Autenticación | PyJWT, bcrypt, sesiones de Flask |
| Seguridad | Flask-Talisman, Flask-Limiter, Flask-CORS |
| Documentos | ReportLab (PDF), python-docx (DOCX) |
| Frontend | Jinja2, HTML, CSS y JavaScript |
| Servidor | Gunicorn |
| Pruebas | Prueba de humo end-to-end con `test_client` de Flask |

## Arquitectura

```mermaid
flowchart TB
    U[Usuario] --> W[Flask]
    W --> P[Sitio público]
    W --> R[Portal del representante]
    W --> A[Panel administrativo]
    P --> DB[(SQLite / PostgreSQL)]
    R --> DB
    A --> DB
    A --> L[Registro de auditoría]
    R --> D[Constancias PDF]
```

- `app_combined.py` une el sitio público y el panel administrativo en una sola
  aplicación para desplegarla en un único dominio.
- `routes_public.py` expone la API pública y del representante.
- `routes_admin.py` expone la API administrativa protegida por JWT o sesión.
- `models.py` define el esquema: geografía, académico, usuarios, estudiantes,
  representantes, matrícula, contenido y auditoría.

## Instalación

```powershell
git clone https://github.com/sghost778/sistema-inscripcion.git
cd sistema-inscripcion
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
$env:SECRET_KEY = "una-clave-larga-y-aleatoria"
$env:JWT_SECRET_KEY = $env:SECRET_KEY
python app_combined.py
```

La aplicación queda disponible en `http://127.0.0.1:5000`.

En Linux o macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export SECRET_KEY="una-clave-larga-y-aleatoria"
export JWT_SECRET_KEY="$SECRET_KEY"
python app_combined.py
```

### Variables de entorno

| Variable | Obligatoria | Descripción |
|---|---|---|
| `SECRET_KEY` | Sí, en producción | Clave de Flask y de los JWT |
| `JWT_SECRET_KEY` | No | Clave específica para JWT; si falta, usa `SECRET_KEY` |
| `DATABASE_URL` | No | URL de PostgreSQL; si falta, usa SQLite (`test.db`) |
| `PORT` | No | Puerto del servidor de desarrollo (5000 por defecto) |

## Pruebas

```powershell
python tests/test_sistema.py
```

La prueba crea una base SQLite temporal, levanta la aplicación y verifica:

- Rutas públicas y API pública.
- Rechazo de acceso administrativo sin token.
- Login de administrador y operaciones protegidas.
- Flujo de inscripción y consulta.

No toca la base de datos real.

## Despliegue

### Gunicorn

```bash
gunicorn app_combined:application --bind 0.0.0.0:$PORT
```

### PythonAnywhere

El archivo WSGI debe apuntar a la aplicación combinada:

```python
import sys
path = '/home/TU_USUARIO/sistema-inscripcion'
if path not in sys.path:
    sys.path.insert(0, path)
from app_combined import app as application
```

### Render / Railway

- **Build command:** `pip install -r requirements.txt`
- **Start command:** `gunicorn app_combined:application --bind 0.0.0.0:$PORT`
- Define `SECRET_KEY`, `JWT_SECRET_KEY` y `DATABASE_URL`.

Consulta [DEPLOY.md](./DEPLOY.md) para la guía detallada y
[MANUAL_USUARIO_INSCRIB_SYSTEM.md](./MANUAL_USUARIO_INSCRIB_SYSTEM.md) para el
manual de uso.

## Estructura

```text
app_combined.py          Punto de entrada público + administración
app.py                   Fábrica de la aplicación administrativa
routes_public.py         API del sitio y del portal del representante
routes_admin.py          API del panel administrativo
models.py                Modelos SQLAlchemy
security.py              bcrypt, JWT, roles y auditoría
config.py                Configuración de desarrollo
config_prod.py           Configuración de producción
backend_inscribe/        Plantillas, estáticos y recursos
tests/                   Prueba de humo end-to-end
```

## Roadmap

- [ ] Integración continua con GitHub Actions.
- [ ] Migraciones con Alembic.
- [ ] Suite de pruebas con pytest y cobertura.
- [ ] Dockerfile y `compose.yaml` para despliegue local.
- [ ] Separar los datos de demostración de la base de producción.

## Licencia

MIT. Consulta [LICENSE](./LICENSE).
