# Base de datos (PostgreSQL)

PostgreSQL y la aplicación deben ejecutarse en el mismo equipo servidor. Los demás dispositivos se conectan a la aplicación; no necesitan conectarse a PostgreSQL.

## Inicializar una base nueva

En Linux, desde la raíz del proyecto:

```bash
sudo -u postgres createuser --pwprompt restaurante_app
sudo -u postgres createdb -O restaurante_app restaurante
export DATABASE_URL='postgresql://restaurante_app:TU_CONTRASENA@localhost:5432/restaurante'
psql "$DATABASE_URL" -f db/schema.sql -f db/seed.sql
npm start
```

En Windows, abre una terminal con las herramientas de PostgreSQL disponibles:

```powershell
createuser -U postgres --pwprompt restaurante_app
createdb -U postgres -O restaurante_app restaurante
$env:DATABASE_URL = 'postgresql://restaurante_app:TU_CONTRASENA@localhost:5432/restaurante'
psql $env:DATABASE_URL -f db/schema.sql -f db/seed.sql
npm start
```

Elige una contraseña para `restaurante_app` cuando PostgreSQL la solicite. Sustituye `TU_CONTRASENA` por la contraseña elegida y codifica los caracteres reservados de URL si los usas. Ejecuta el esquema como `restaurante_app` para que ese usuario sea dueño de las tablas que usará la aplicación. No es necesario exponer el puerto `5432` a la LAN: el backend se conecta a PostgreSQL localmente.

Si la base ya existe, no vuelvas a ejecutar `schema.sql` ni `seed.sql` sobre ella. Para actualizar una instalación anterior, revisa `db/migracion-menu.sql` y `db/ajuste-papas.sql` y aplica solo la migración que corresponda.
