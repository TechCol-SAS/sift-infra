# SIFT - Infraestructura

Este repositorio contiene la configuración de infraestructura para el proyecto SIFT, incluyendo la base de datos PostgreSQL.

## Requisitos Previos

- [Docker](https://docs.docker.com/get-docker/) (versión 20.10 o superior)
- [Docker Compose](https://docs.docker.com/compose/install/) (versión 2.0 o superior)

## Estructura del Proyecto

```
sift-infra/
├── compose.yml        # Configuración de Docker Compose
├── .env.example       # Plantilla de variables de entorno
├── .env              # Variables de entorno (crear desde .env.example)
└── README.md         # Este archivo
```

## Configuración

### 1. Clonar el Repositorio

```bash
git clone <url-del-repositorio>
cd sift-infra
```

### 2. Configurar Variables de Entorno

Copia el archivo `.env.example` a `.env`:

```bash
cp .env.example .env
```

Edita el archivo `.env` con tus credenciales de base de datos:

```env
# DataBase
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=tu_password_seguro
DB_DATABASE=sift_db
```

**Variables de Entorno:**

| Variable      | Descripción                    | Ejemplo         |
| ------------- | ------------------------------ | --------------- |
| `DB_HOST`     | Host de la base de datos       | `localhost`     |
| `DB_PORT`     | Puerto externo para PostgreSQL | `5432`          |
| `DB_USERNAME` | Usuario de PostgreSQL          | `postgres`      |
| `DB_PASSWORD` | Contraseña del usuario         | `mypassword123` |
| `DB_DATABASE` | Nombre de la base de datos     | `sift_db`       |

## Levantamiento de la Base de Datos

### Iniciar la Base de Datos

Para levantar el contenedor de PostgreSQL en modo detached (segundo plano):

```bash
docker compose up -d
```

### Verificar el Estado del Contenedor

```bash
docker compose ps
```

Deberías ver algo como:

```
NAME                IMAGE                  STATUS              PORTS
sift-db             postgres:17-alpine     Up 2 minutes        0.0.0.0:5432->5432/tcp
```

### Ver los Logs

Para ver los logs del contenedor:

```bash
docker compose logs -f db
```

Presiona `Ctrl+C` para salir del modo de logs.

## Comandos Útiles

### Detener la Base de Datos

```bash
docker compose down
```

### Detener y Eliminar Volúmenes (Borra todos los datos)

```bash
docker compose down -v
```

**⚠️ Advertencia:** Este comando eliminará permanentemente todos los datos almacenados en la base de datos.

### Reiniciar la Base de Datos

```bash
docker compose restart
```

### Acceder a la Base de Datos

Puedes conectarte a la base de datos de varias formas:

#### Usando psql desde el contenedor:

```bash
docker compose exec db psql -U postgres -d sift_db
```

#### Usando psql desde tu máquina local:

```bash
psql -h localhost -p 5432 -U postgres -d sift_db
```

#### Desde tu aplicación:

```
Host: localhost
Port: 5432
Database: sift_db
Username: postgres
Password: <tu_password_del_.env>
```

## Detalles Técnicos

### Servicios

- **db**: Contenedor de PostgreSQL 17 Alpine
  - Imagen: `postgres:17-alpine`
  - Puerto: `5432` (mapeado al puerto especificado en `DB_PORT`)
  - Volumen: `sift-db` (persistencia de datos)
  - Red: `sift-net` (red bridge personalizada)

### Volúmenes

- **sift-db**: Volumen Docker que persiste los datos de PostgreSQL en `/var/lib/postgresql/data`

### Redes

- **sift-net**: Red bridge personalizada para la comunicación entre contenedores

## Solución de Problemas

### El puerto 5432 ya está en uso

Si tienes PostgreSQL instalado localmente, puede que el puerto 5432 esté ocupado. Cambia el valor de `DB_PORT` en tu archivo `.env` a otro puerto (por ejemplo, `5433`):

```env
DB_PORT=5433
```

Luego reinicia el contenedor:

```bash
docker compose down
docker compose up -d
```

### Errores de conexión

1. Verifica que el contenedor esté corriendo:

   ```bash
   docker compose ps
   ```

2. Revisa los logs para ver errores:

   ```bash
   docker compose logs db
   ```

3. Asegúrate de que las variables de entorno en `.env` sean correctas

### Reinicio completo (eliminar datos)

Si necesitas empezar desde cero:

```bash
docker compose down -v
docker compose up -d
```

## Respaldo y Restauración

### Crear un respaldo

```bash
docker compose exec db pg_dump -U postgres sift_db > backup.sql
```

### Restaurar desde un respaldo

```bash
docker compose exec -T db psql -U postgres -d sift_db < backup.sql
```

## Seguridad

- **No** subas el archivo `.env` al repositorio (ya está en `.gitignore`)
- Usa contraseñas seguras en producción
- Considera usar secrets de Docker en entornos de producción
- Limita el acceso al puerto de la base de datos mediante firewalls

## Soporte

Para problemas o preguntas, por favor abre un issue en el repositorio.
