# LevelUp Store

Frontend integrado de LevelUp Store, una tienda de videojuegos para PS5 y PC. React consume la [API REST de Spring Boot](https://github.com/JonaSlack/levelup-store-backend), que valida las solicitudes y guarda usuarios, productos y pedidos en MySQL/MariaDB. El prototipo HTML/CSS/JS de EP1 ([`version_final`](https://github.com/JonaSlack/version_final)) es una versión anterior y no se usa para ejecutar esta entrega.

## Tecnologías

- React 19, React Router 7
- React-Bootstrap / Bootstrap 5
- Vite
- Vitest, Testing Library, Playwright

## Cómo ejecutar

1. Configura MySQL y levanta el backend con Java 21 y Maven, siguiendo el [README del backend](https://github.com/JonaSlack/levelup-store-backend#ejecutar). De forma predeterminada, la API escucha en `http://localhost:8080`.
2. En la carpeta del frontend, usa Node.js 22.12 o posterior y ejecuta:

   ```bash
   npm ci
   npm run dev
   ```

3. Abre [la tienda](http://localhost:5173), [el catálogo de la API](http://localhost:8080/api/productos) o [Swagger UI](http://localhost:8080/swagger-ui.html). Usa las cuentas de demostración descritas en el [README del backend](https://github.com/JonaSlack/levelup-store-backend#usuarios-de-prueba), no datos reales.

### Conexión al backend

React envía solicitudes a `/api` y Vite las reenvía a Spring Boot. Si el backend corre en otro puerto u host, define `API_PROXY` antes de iniciar Vite. Por ejemplo, en PowerShell:

```powershell
$env:API_PROXY = "http://127.0.0.1:18080"
npm run dev
```

Para conectar el navegador directamente con otro origen, define `VITE_API_URL` con la URL completa, incluido `/api`, y configura el origen del frontend en `CORS_ORIGINS` del backend. Consulta [`.env.example`](.env.example).

## Sesión y roles

Al iniciar sesión, el backend entrega un JWT de acceso (15 minutos por defecto) y un token de renovación (7 días por defecto). React guarda ambos en `sessionStorage`. Al recargar, `AuthContext` valida la sesión con `GET /api/auth/me`.

En una solicitud autenticada, `src/services/api.js` envía el JWT como `Bearer`. Si la API devuelve `401` y hay una sesión guardada, React llama a `POST /api/auth/refresh` y, si funciona, reintenta la solicitud una sola vez. Si el servidor rechaza la renovación, React borra la sesión.

| Rol | Permisos |
| --- | --- |
| `CLIENTE` | Navegar por el catálogo, comprar y consultar únicamente sus propios pedidos. No tiene acceso al panel administrativo. |
| `ADMIN` | Usar la tienda y, además, administrar productos y usuarios, consultar todos los pedidos y cambiar su estado. |

`ProtectedRoute` controla la navegación en React. Spring Security aplica los permisos en la API: `GET /api/pedidos` devuelve `403` para un `CLIENTE` autenticado; `GET /api/pedidos/mios` permite consultar sus propios pedidos.

## Cómo comprobar la integración

- **Persistencia:** crea una cuenta de prueba en React. Comprueba `POST /api/auth/register` con estado `201` en la pestaña Red del navegador y verifica en MySQL/MariaDB que apareció esa cuenta con el rol `CLIENTE`.
- **Renovación:** inicia sesión como Cliente, abre **Mis pedidos** y deja vencer el token de acceso. Al recargar, comprueba `GET /api/auth/me` (`401`) → `POST /api/auth/refresh` (`200`) → `GET /api/auth/me` (`200`). La página debe seguir accesible sin otro inicio de sesión.
- **Permisos:** con una cuenta de prueba de rol `CLIENTE`, abre `/admin` en React y comprueba **Acceso denegado**. En Swagger, autoriza con el token de acceso de ese rol y confirma que `GET /api/pedidos` responde `403`. No compartas tokens ni cuerpos de autenticación en las capturas.

## Estructura

Los componentes están organizados con Atomic Design:

```
src/
├── components/
│   ├── atoms/
│   ├── molecules/
│   ├── organisms/
│   └── templates/
├── pages/
├── routes/
├── context/      # AuthContext, CatalogoContext, TiendaContext (carrito)
├── services/     # api.js: cliente REST con JWT
├── hooks/
├── data/
└── utils/
```

## Pruebas

```bash
npm run test:run            # unitarias (jsdom)
npm run test:node           # lógica del carrito con node:test
npx playwright install chromium
npm run test:browser:run    # pruebas en Chromium
```

## Despliegue

La demostración integrada se sirve desde AWS EC2: React llama a la API Spring Boot y el backend se conecta a MySQL/MariaDB. El workflow `.github/workflows/deploy.yml` ejecuta las pruebas y el build antes de publicar el frontend estático en GitHub Pages. **GitHub Pages no aloja la API**: para ejecutar el flujo integrado, usa el entorno EC2 o configura una URL de API accesible para el frontend.

## Notas

- Si la API no responde, el catálogo muestra los datos base de `src/data/juegos.js`. Ese modo de respaldo no demuestra la integración ni permite completar una compra.
- El carrito se guarda en `localStorage`; las cuentas y los pedidos se guardan en la base de datos del backend.
- No hay pagos reales.
- El asistente IA usa la API de Gemini y necesita una API Key propia.
