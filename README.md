# Django Notes Application

A Django REST API application with a React frontend. The React production build is served as a Django template, while Nginx provides the public HTTP entry point for the Docker deployment.

## Architecture

- React frontend: `mynotes/src`
- React production build: `mynotes/build`
- Django application: `notesapp`
- REST API: `api`
- Database: MySQL
- Web server: Gunicorn behind Nginx

Docker Compose runs three containers:

| Container | Image | Purpose | Published port |
| --- | --- | --- | --- |
| `nginx_cont` | `nginx` | Public reverse proxy | `8080` |
| `django_cont` | `django_app` | Django API and React page | `8000` |
| `db_cont` | `mysql` | MySQL database | None |

## Prerequisites

- Docker Engine
- Docker Compose
- Node.js and npm
- Git

Node.js and npm are only required to build the React frontend before creating the Docker image.

## Build the React Frontend

From the project root:

```bash
cd mynotes
npm ci
npm run build
cd ..
```

This creates the production frontend in `mynotes/build`. The Dockerfile does not run an npm build, so this step is required before deploying the React changes.

For frontend development with a live reload server:

```bash
cd mynotes
npm start
```

The React development server normally runs at <http://localhost:3000> and forwards API requests to Django at `http://127.0.0.1:8000`.

## Configure the Application

Copy the example environment file:

```bash
cp .env.example .env
```

The default values in `.env.example` are compatible with Docker Compose:

```dotenv
DB_NAME=test_db
DB_USER=root
DB_PASSWORD=root
DB_PORT=3306
DB_HOST=db_cont
```

Change database credentials before exposing the application outside a development environment. Use matching credentials in both `.env` and the `db` service in `docker-compose.yml`.

## Build and Deploy with Docker Compose

Build the React frontend, then start the complete application:

```bash
npm --prefix mynotes ci
npm --prefix mynotes run build
docker compose up --build -d
```

Compose builds the Django image, starts MySQL, runs Django migrations, starts Gunicorn, and starts Nginx.

Check the running containers:

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs -f django_app
```

View all service logs:

```bash
docker compose logs -f
```

Stop the application while keeping database data:

```bash
docker compose down
```

The MySQL data is stored in `data/mysql/db`. Removing that directory will delete the database.

## Access the Application

Open the application through Nginx:

- Application: <http://localhost:8080/>
- Django admin: <http://localhost:8080/admin/>
- API routes: <http://localhost:8080/api/>

Django is also published directly:

- Application: <http://localhost:8000/>
- Django admin: <http://localhost:8000/admin/>
- API routes: <http://localhost:8000/api/>

The API note endpoints are under `/api/notes/`.

For a remote deployment, replace `localhost` with the server's DNS name or public IP address and allow inbound TCP ports `8080` and, if direct Django access is not required, optionally `8000` in the server firewall.

## Django and React Development

### Django backend

Create and activate a Python virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Start MySQL with Docker Compose:

```bash
docker compose up -d db
```

When running Django outside Docker, set `DB_HOST` to `127.0.0.1` instead of `db_cont`. `DB_PORT` must expose the container port, but the current Compose configuration does not publish MySQL externally.

Apply migrations and start Django:

```bash
python manage.py migrate
python manage.py runserver 0.0.0.0:8000
```

This backend development configuration requires MySQL to be reachable and the environment variables to be exported in the Django process.

## Updating the Deployment

After changing React source code:

```bash
npm --prefix mynotes run build
docker compose up --build -d
```

After changing Django code or dependencies:

```bash
docker compose up --build -d django_app
```

After changing Nginx configuration:

```bash
docker compose up --build -d nginx
```

## Troubleshooting

### Database is unavailable

Confirm the database container and health:

```bash
docker compose ps db
docker compose logs db
```

Verify that `.env` contains `DB_HOST=db_cont` for the Compose network.

### React changes are not visible

Rebuild the frontend before rebuilding/restarting Docker:

```bash
npm --prefix mynotes run build
docker compose up --build -d django_app nginx
```

### Port conflicts

Change the published host ports in `docker-compose.yml` if `8080` or `8000` is already in use. For example, change:

```yaml
ports:
  - "8080:80"
```

to:

```yaml
ports:
  - "8081:80"
```
