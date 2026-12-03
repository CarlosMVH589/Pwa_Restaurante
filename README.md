# MiPwa — prototipo de operación para restaurante

Aplicación Angular 22 con renderizado en servidor, paneles por rol y sincronización en tiempo real entre cocina y meseros mediante WebSocket.

## Requisitos

- Node.js compatible con Angular 22.
- npm 10 o superior.

## Iniciar el prototipo

```bash
npm install
npm start
```

El servidor HTTP y el WebSocket `/ws/ordenes` comparten el puerto `4000`. El servidor escucha en todas las interfaces de red por defecto y muestra en la consola las direcciones LAN detectadas. Desde los otros dispositivos, abre `http://IP-DEL-SERVIDOR:4000`; no uses `localhost`, que apuntaría al propio dispositivo. El puerto se puede cambiar con `PORT` y la interfaz de escucha con `HOST`. Las IP locales detectadas se autorizan para SSR; si accedes mediante un nombre DNS personalizado, agrega ese hostname a `NG_ALLOWED_HOSTS` (separando varios nombres con comas, sin puerto).

### Ejecutar en una red local

1. Elige un equipo como servidor. Instala Node.js, npm y PostgreSQL ahí; ese equipo debe permanecer encendido mientras los demás usen el sistema.
2. Inicializa PostgreSQL una sola vez desde la raíz del proyecto siguiendo [db/README.md](</home/carlosm/Practicas/nuevo_pwa/Pwa_Restaurante/db/README.md>). Configura `DATABASE_URL` en la misma terminal donde arrancarás el servidor; esa conexión es necesaria para que WebSocket obtenga y difunda el estado compartido.
3. En el equipo servidor, ejecuta `npm install` una vez y luego `npm start`. La terminal mostrará una o más direcciones `Acceso LAN`; usa la dirección correspondiente a la red Wi-Fi/Ethernet del restaurante.
4. Conecta los teléfonos, tablets y computadoras a la misma red que el servidor. Si no pueden abrir la página, permite conexiones TCP entrantes al puerto `4000` en el firewall del servidor y verifica que el router no tenga aislamiento de clientes o red de invitados. No es necesario exponer PostgreSQL (`5432`) a los dispositivos.
5. Inicia sesión en dos dispositivos con roles distintos, por ejemplo `mesero` y `cocina`. En el panel de mesero agrega un platillo a una mesa; debe aparecer en cocina. Cambia su estado en cocina y confirma que el cambio aparece en el dispositivo del mesero. El indicador de conexión debe mostrar `conectado`.

Para verificar primero desde el propio servidor, abre `http://localhost:4000`. `ng serve` por sí solo no inicia el servidor SSR ni el WebSocket y no sirve para esta prueba.

### Cuentas de demostración

| Usuario | Contraseña |
| --- | --- |
| `cocina` | `cocina123` |
| `mesero` | `mesero123` |
| `cajero` | `cajero123` |
| `gerente` | `gerente123` |
| `host` | `host123` |

### Flujo de cocina y meseros

- Cocina puede mover los platillos de pendiente a preparación y de preparación a listo, o retroceder un estado.
- El mesero puede agregar órdenes; cocina y mesero ven los cambios de órdenes y mesas en tiempo real. El mesero puede confirmar la entrega de los platillos listos de la mesa seleccionada y solicitar la cuenta.
- La cocina puede cambiar la disponibilidad de los platillos del menú.
- Los controles que modifican estados se desactivan mientras no hay conexión WebSocket.
- El servidor valida el rol y las transiciones permitidas antes de propagar cada cambio.

## Datos de demostración

Los datos operativos —menú, mesas, órdenes, inventario y cobros— se leen y guardan en PostgreSQL. Las actualizaciones de base de datos se difunden a las sesiones WebSocket conectadas, de modo que los dispositivos comparten el mismo estado. `db/schema.sql` crea el esquema y `db/seed.sql` carga datos de ejemplo; ejecuta el seed solo al inicializar una base vacía. `public/data/restaurante-mx.json` es un archivo de datos de ejemplo y no es el almacenamiento usado por el servidor actual.

## Protección de rutas y autenticación

`src/app/core/auth/role.guard.ts` restringe las rutas por rol y redirige las sesiones no autorizadas. `src/app/core/auth/auth.interceptor.ts` agrega el token a las solicitudes de `/api/`. Las credenciales y los tokens son simulados en el cliente y el WebSocket usa tokens de demostración: estas medidas sirven únicamente para pruebas controladas en una red local y **no constituyen autenticación ni autorización de producción**. No expongas este sistema a Internet ni a redes no confiables.

## Comandos

```bash
npm run build       # Compila cliente y servidor
npm test            # Ejecuta pruebas unitarias
npm run watch       # Recompila en modo desarrollo
```

Para operar con sincronización en tiempo real, inicia el servidor mediante `npm start` o compila y ejecuta el servidor SSR generado; el comando `ng serve` no ofrece el endpoint WebSocket.
