# Mantenimiento del fork adbeels/rustdesk-api-web

Fork de [lejianwen/rustdesk-api-web](https://github.com/lejianwen/rustdesk-api-web), la consola de administración
(Vue 3 + Element Plus) de [adbeels/rustdesk-api](https://github.com/adbeels/rustdesk-api). Licencia MIT; el crédito
es de lejianwen. Upstream no tiene commits desde el 2025-08-31 (`3998c2a`).

- La consola no se publica sola. La imagen de la API (`Dockerfile.adbeels` en adbeels/rustdesk-api) la construye
  desde **un commit fijo** de este fork. Para cambiar la consola: se fusiona aquí y se sube el commit allá.
- CI (`.github/workflows/revisar.yml`) corre `npm ci --ignore-scripts`, `npm audit` y `npm run build` en cada push
  y PR, y además cada lunes.
- Sin cliente web (retirado por DMCA): desde la ronda 2 ya no queda código para él en la consola.

## 2026-10-18 · Línea base y primera actualización

Herramientas: npm 11.13, Node 22.14 (laptop) y Node 24.22 (imagen).

### Antes (commit `3998c2a`, el que trae la v2.7 oficial)

`npm audit`: **28 vulnerabilidades** (2 críticas, 19 altas, 6 moderadas y 1 baja). De ellas, **12 están en
dependencias de producción**, es decir, en el código que llega al navegador.

- **`protobufjs` crítica**: la columna «prod.» dice «no» porque `npm audit --omit=dev` no la cuenta. Pero el código
  sí la importa (`src/utils/webclient/*`, junto con `long`) sin declararla: llegaba colgada de `ts-proto`, que es
  de desarrollo. Así que **sí iba en el bundle**.
- Las de herramientas de build (vite, rollup, webpack, braces, etc.) no llegan al navegador, pero corren en el CI
  que arma la imagen.

| Paquete | Severidad | Prod. | Directa | Primer aviso (+ otros) |
|---|---|---|---|---|
| @protobufjs/utf8 | moderada | no | no | protobufjs has overlong UTF-8 decoding |
| @vue/server-renderer | alta | sí | no | XSS via missing CR in attribute-name blacklist |
| ajv | moderada | no | no | ReDoS when using `$data` option (+1) |
| axios | alta | sí | sí | DoS through lack of data size check (+31: SSRF por NO_PROXY, bypass de autenticación por prototype pollution…) |
| braces | alta | no | no | stack-exhaustion DoS |
| browserslist | alta | no | no | Unbounded memory growth (+1) |
| chokidar | alta | no | no | vía braces |
| element-plus | moderada | sí | sí | el-link: validación insuficiente de entrada |
| fast-uri | alta | no | no | host confusion via backslash (+8) |
| follow-redirects | moderada | sí | no | filtra encabezados de autenticación en redirecciones a otro dominio |
| form-data | crítica | sí | no | random inseguro para el boundary (+1: inyección CRLF) |
| immutable | alta | no | no | Prototype Pollution (+2) |
| js-cookie | alta | sí | sí | prototype hijack en `assign()` |
| lodash / lodash-es | alta | sí | no | Code Injection via `_.template` (+2: prototype pollution) |
| nanoid | alta | sí | no | bucle infinito con tamaños negativos (+2) |
| picomatch | alta | no | no | Method Injection en clases POSIX (+3) |
| postcss | alta | sí | no | XSS por `</style>` sin escapar (+3) |
| protobufjs | **crítica** | **sí (no declarada)** | no | Arbitrary code execution (+10) |
| qs | moderada | no | sí | DoS por arrayLimit (+3) |
| rollup | alta | no | no | Arbitrary File Write via Path Traversal |
| sass | alta | no | sí | vía chokidar |
| serialize-javascript | alta | no | no | RCE via RegExp.flags (+1) |
| source-map-js | alta | sí | no | DoS con offsets de source-map |
| terser-webpack-plugin | moderada | no | no | vía serialize-javascript |
| vite | alta | no | sí | servidor de desarrollo: path traversal y lectura de archivos (+6) |
| vue | alta | sí | sí | vía @vue/server-renderer |
| webpack | baja | no | no | SSRF en buildHttp (+1) |

**Desactualizadas** (`npm outdated`):

| Paquete | Tenía | Última |
|---|---|---|
| axios | 1.8.2 | 1.20.0 |
| clipboard | 2.0.4 | 2.0.11 |
| element-plus | 2.8.2 | 2.14.7 |
| js-cookie | 3.0.5 | 3.0.8 |
| marked | 15.0.4 | 18.1.1 |
| pinia | 2.2.8 | 4.1.0 |
| vue | 3.5.13 | 3.5.44 |
| vue-router | 4.4.3 | 5.4.0 |
| vite | 6.3.4 | 8.3.4 |
| @vitejs/plugin-vue | 5.2.1 | 6.0.10 |
| sass | 1.78.0 | 1.105.2 |
| dotenv | 10.0.0 | 18.0.8 |
| ts-proto | 1.181.2 | 2.18.0 |
| qs, sass-loader | 6.13.0, 12.6.0 | (se quitaron, ver abajo) |

### Qué se cambió

- **Producción**: axios 1.20.0, clipboard 2.0.11, element-plus 2.14.7, js-cookie 3.0.8, marked 18.1.1, pinia 4.1.0,
  vue 3.5.44 y vue-router 5.4.0.
- **Desarrollo**: vite 8.3.4, @vitejs/plugin-vue 6.0.10, sass 1.105.2, dotenv 18.0.8 y ts-proto 2.18.0.
- **Declaradas explícitamente**: `protobufjs` ^7.6.6 y `long` ^5.3.2, que el código importa.
  - protobufjs queda en **7.x a propósito**: `src/utils/webclient/message.ts` se generó con ts-proto 1 para la API
    de protobufjs 7. La 7.6.6 ya trae todos los arreglos de seguridad.
- **Quitadas**, porque nada las usa: `qs` y `sass-loader`. sass-loader es un loader de webpack y arrastraba webpack,
  terser y serialize-javascript.
- **Código**:
  - `src/store/*.js`: `defineStore({ id: 'x', … })` → `defineStore('x', { … })`. La forma con `id` dentro del
    objeto se quitó en pinia 3.
  - `vite.config.js`: `minify: 'esbuild'` → `'oxc'`. Vite 8 ya no incluye esbuild.

### Después

`npm audit`: **0 vulnerabilidades** (total y producción). `npm outdated` solo lista protobufjs 8 (ver arriba).
`npm run build` ✅ con Vite 8.

### Pendiente

- ~~`@element-plus/icons`~~, ~~`vite.config.mjs`~~ y ~~código del cliente web~~: hechos en la ronda 2.

## 2026-10-18 · Ronda 2 (commit `cb0eb51`, va en la imagen `v2.7-adbeels.3`)

- **Fuera el cliente web.**
  - Se borraron `src/utils/webclient.js`, `src/utils/webclient/` (protobuf generado) y `shareByWebClient.vue`.
  - Se quitaron los botones «Web Client» y «Compartir por cliente web» de dispositivos y libretas, y
    `shareByWebClient` de `src/api`.
  - Ya no se escriben en `localStorage` las claves `wc-*`:
    - `wc-option:local:access_token` guardaba **el token del admin** y no se borraba al cerrar sesión. Ahora
      `removeToken` la limpia, por si quedó de una versión anterior.
    - `wc-key`, `wc-api-server` y `wc-custom-rendezvous-server` guardaban la configuración del servidor.
  - Fuera las dependencias que solo usaba ese código: `protobufjs`, `long` y `ts-proto`.
- Fuera `src/views/my/address_book/indexv2.vue`: no tenía ruta.
- `@element-plus/icons` 0.0.11 (obsoleto) → **`@element-plus/icons-vue` 2.3.2**. Tiene los mismos 280 nombres, así
  que solo cambia el import.
- `vite.config.js` → **`vite.config.mjs`**, ESM nativo: `fileURLToPath(new URL('./src', import.meta.url))` en
  lugar de `__dirname`. Se quitó el aviso de Vite.
- `appConfig.web_client` en 0 por omisión.
- `npm audit`: 0. Build: 1797 módulos (antes 2103). El bundle ya no trae `protobuf` ni `webclient2`.

## 2026-10-18 · Ronda 3: limpieza (commit `117aef2`, va en la imagen `v2.7-adbeels.4`)

- **Fuera los «registros compartidos»**: vistas de admin y de Mi cuenta, `src/api/share_record.js`,
  `src/api/my/share_record.js` y sus rutas (`ShareRecord`, `MyShareRecordList`). Solo guardaban enlaces del
  cliente web, y la API del fork ya no los tiene.
- Fuera `getAppConfig`, `appConfig` y `app()` de `src/api/config.js`: la API ya no tiene `/config/app`.
- Fuera `useAppStore` sin uso en 4 vistas.
- `main.js` registra **solo los iconos que se usan por nombre**: 18 en lugar de 293. Un icono nuevo en `meta.icon`
  o en `<el-icon-…>` hay que agregarlo ahí.
  - Chunk `_@element-plus`: de 240 a 102 kB. Lo que queda son los iconos que Element Plus usa por dentro.
- `chunkSizeWarningLimit: 800`, con comentario: el chunk grande es Element Plus completo (~780 kB, ~230 kB gzip,
  cacheado). Para bajarlo habría que importarlo por componente con plugins nuevos; no vale para una consola
  interna.
- i18n: fuera 19 claves que solo usaba el cliente web (tiempos de expiración, tipos de contraseña y errores de
  rendezvous) en los 7 idiomas.
- `npm audit`: 0. Build sin avisos.

## 2026-11-11 · Ronda 4: seguridad (va en la imagen `v2.7-adbeels.5`)

Sale de una revisión de seguridad de todo el proyecto (2026-11-10). El detalle del lado del servidor está en el
`MANTENIMIENTO.md` de adbeels/rustdesk-api.

- **Cerrar sesión ahora invalida el token en el servidor.** Antes la consola solo borraba el token del navegador
  y nunca llamaba a la API, así que el token seguía sirviendo hasta caducar (7 días, renovables con el uso).
  - `userStore.logout()` llama a `POST /api/admin/logout` (con 5 s de espera como máximo) y después limpia el
    navegador, responda o no el servidor.
  - `userStore.clearSession()` es el cierre solo local. Se usa cuando el servidor ya rechazó o invalidó el token:
    en el guardián de rutas y después de cambiar la contraseña.
- **La pantalla de autorización web muestra la IP** de quien pidió el acceso, además del nombre y el ID del
  equipo. Los tres datos los manda quien inicia el flujo; la IP es el único que el servidor ve por su cuenta.
- `follow-redirects` 1.16.1 → 1.16.3 (GHSA-mrwp-f3q8-3g9p, alta). Llega por axios y solo se usa en Node: se
  verificó que no está en el bundle del navegador. Se editó solo esa entrada del lockfile.
- CI: además de cada push y PR, `revisar.yml` corre **cada lunes** y a mano. Si `npm audit` encuentra algo,
  la corrida falla y GitHub avisa por correo. Node 24.22.2, igual que la imagen.
- `npm audit`: 0. Build sin avisos.

**Corrección a lo anotado en octubre:** se dijo que Dependabot abriría PR cada semana. No ocurre: GitHub no activa
Dependabot en forks. `.github/dependabot.yml` queda listo por si se activa en los ajustes del repo; mientras
tanto, quien vigila es la corrida semanal.

## 2026-12-01 · Ronda 5: mantenimiento (va en la imagen `v2.7-adbeels.6`)

- CI con **Node 24.22.3** (versión de seguridad del 2026-11-10), igual que la imagen. Node solo compila la consola:
  no llega al navegador ni corre en el servidor.
- **La revisión semanal ya no se pausa sola.** GitHub apaga las corridas programadas de un repo público tras 60 días
  sin actividad, y no vuelven solas. El job `mantener-activa` (solo en la corrida programada y a mano) vuelve a
  habilitar el workflow con la API de GitHub, lo que reinicia ese plazo. Es la técnica habitual, pero GitHub no la
  documenta: si un día el workflow aparece `disabled_inactivity`, reactivarlo con `gh workflow enable revisar.yml`.
- Sin cambios en el código de la consola. `npm audit`: 0.
