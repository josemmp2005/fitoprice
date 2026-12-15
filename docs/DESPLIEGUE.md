# Despliegue de FitoPrice

Todo en planes gratuitos:

| Pieza | Servicio | Repositorio |
|---|---|---|
| Base de datos | **Neon** (PostgreSQL, 0,5 GB) | — |
| Fotos de los productos | **Cloudflare R2** (10 GB) | — |
| API | **Vercel** (función serverless) | [fitoprice-backend](https://github.com/josemmp2005/fitoprice-backend) |
| Frontend | **Netlify** | [fitoprice-frontend](https://github.com/josemmp2005/fitoprice-frontend) |
| Scraping | **GitHub Actions** con n8n | [fitoprice-scraping](https://github.com/josemmp2005/fitoprice-scraping) |

Orden: Neon y R2 primero (la API los necesita), luego la API, el frontend y por último n8n.
Los pasos que copian datos se hacen desde el equipo local, con el backend arrancado en Docker.

> Las claves (cadenas de conexión, claves de R2, `JWT_SECRET`, `SCRAPER_API_KEY`) van solo en `.env`
> y en los paneles de Vercel, Netlify y GitHub. Nunca en el código ni en un commit.

---

## 1. Base de datos en Neon ✅ hecho

Proyecto de Neon en **AWS Europe Central (Frankfurt, `eu-central-1`)**, la región más cercana a la función de Vercel (`fra1`),
rama `production`. Los datos locales (621 productos, histórico de precios y registro oficial) ya están copiados.

Cómo se hizo, por si hay que repetirlo (desde `FitoPrice-backend`, con la CLI de Neon: `npm i -g neon` y `neon login`):

```bash
neon init -y --org-id <org> --project-id <proyecto> --branch production --services postgres   # crea neon.ts y .neon
neon deploy --no-env-pull              # aplica neon.ts
neon env pull --file .env.neon         # DATABASE_URL (pooled) y DATABASE_URL_UNPOOLED (directa)
npm run db:neon -- --check             # la base de Neon tiene que tener 0 tablas
npm run db:neon                        # copia la base local con pg_dump/psql del contenedor fitoprice-db
```

> `neon init` y `neon deploy` escriben por defecto en `.env`. Las variables de Neon se guardan en `.env.neon`
> para que la API local siga usando el PostgreSQL de Docker; si acaban en `.env`, devuelve `DATABASE_URL` a la cadena local.

Para la API en Vercel se usa el `DATABASE_URL` de `.env.neon` (el *pooled*, con `-pooler` en el host).

> **Antes de publicar:** la base de datos copiada incluye el admin de desarrollo (`admin@fitoprice.local` / `admin1234`).
> Cambia su contraseña o crea otro admin y borra ese.

> Para empezar con una base vacía en vez de copiar la local, ejecuta en el *SQL Editor* de Neon
> `db/01_schema.sql` y después `db/02_seed.sql`. El seed crea el admin de desarrollo (`admin@fitoprice.local` / `admin1234`):
> cambia esa contraseña o crea otro admin antes de publicar.

## 2. Fotos en Cloudflare R2 ✅ hecho

Bucket `fitoprice` con la URL pública `r2.dev` activada, token limitado a ese bucket y las fotos de Neon ya copiadas
en **WebP** (máximo 800 px de lado; la API convierte con `sharp` cada foto nueva antes de subirla).
Las variables `R2_*` están en `FitoPrice-backend/.env` (no se suben a git); son las mismas que hay que poner en Vercel.

> Comprobar o activar la URL pública desde la terminal, con la CLI de Cloudflare (`npm i -g cf`, `cf auth login`):
> `cf r2 buckets domains managed get fitoprice` y `cf r2 buckets domains managed update fitoprice --enabled`.
> Si una foto de `pub-….r2.dev` da **401 Unauthorized**, es que esa URL pública está desactivada.

Cómo se hizo, por si hay que repetirlo:

1. En el panel de [Cloudflare](https://dash.cloudflare.com), *R2 Object Storage* (hay que activar R2; pide una tarjeta,
   pero el plan gratuito no cobra hasta 10 GB y 1 millón de escrituras al mes).
2. *Create bucket*: nombre `fitoprice`, ubicación automática o *Europe*.
3. En el bucket, *Settings > Public access > R2.dev subdomain > Allow*. Copia la URL pública (`https://pub-xxxx.r2.dev`).
   (Con un dominio propio en Cloudflare puedes usar *Custom domains* en su lugar.)
4. En la página general de R2 (no la del bucket), *Manage API tokens > Create Account API token*
   (`https://dash.cloudflare.com/<account-id>/r2/api-tokens`): permiso **Object Read & Write**, solo para el bucket `fitoprice`.
   Copia el *Access Key ID* y el *Secret Access Key* (el secreto solo se ve una vez) y el *Account ID*.
5. En `FitoPrice-backend/.env`:
   ```
   R2_ACCOUNT_ID=...
   R2_ACCESS_KEY_ID=...
   R2_SECRET_ACCESS_KEY=...
   R2_BUCKET=fitoprice
   R2_PUBLIC_URL=https://pub-xxxx.r2.dev
   ```
6. Copia a R2 las fotos de los productos que ya hay en Neon (con la conexión de `.env.neon` solo para este comando):
   ```bash
   node --env-file=.env.neon scripts/images.js
   ```
   A partir de aquí, cada producto nuevo copia su foto al importarse. El mismo comando pasa a WebP las fotos
   que estuvieran en R2 en otro formato y borra el original.

## 3. API en Vercel ✅ hecho

API en producción: **https://fitoprice-backend.vercel.app** (proyecto `fitoprice-backend` de Vercel, conectado a GitHub
con rama de producción `main`).

- Las variables de producción están en `FitoPrice-backend/.env.production` (ignorado por git), con `JWT_SECRET` y
  `SCRAPER_API_KEY` nuevos, distintos de los de desarrollo. Las secretas están en Vercel como *Sensitive*: no se pueden
  volver a leer desde Vercel, así que ese archivo es la copia.
- Desplegar desde el equipo (lo que haya en la carpeta, sin pasar por `main`), con la CLI de Vercel (`npm i -g vercel`, `vercel login`):
  ```bash
  vercel link --yes --project fitoprice-backend    # una vez; crea .vercel/ (ignorado)
  vercel deploy --prod
  ```
- Cargar o cambiar una variable sin que se vea en pantalla: `printf '%s' "$VALOR" | vercel env add NOMBRE production --sensitive --force`.
- Quedan en el proyecto `SUPABASE_URL`, `SUPABASE_KEY` y `PORT` de la versión antigua; la API ya no las usa.

Cómo se configura desde cero:

1. En [vercel.com](https://vercel.com), *Add New > Project* e importa `fitoprice-backend`.
   - *Framework Preset*: Other. Sin *Build Command* ni *Output Directory*.
   - *Production Branch* (en *Settings > Git*): `main`.
2. *Settings > Environment Variables* (entorno *Production*):

   | Variable | Valor |
   |---|---|
   | `DATABASE_URL` | el `DATABASE_URL` de `FitoPrice-backend/.env.neon` (cadena **pooled** de Neon) |
   | `JWT_SECRET` | cadena larga y aleatoria (no la de desarrollo) |
   | `SCRAPER_API_KEY` | otra cadena larga y aleatoria; la usará GitHub Actions |
   | `CORS_ORIGINS` | `https://fitoprice.netlify.app` (y `http://localhost:5173` si quieres usar el frontend local contra producción) |
   | `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET`, `R2_PUBLIC_URL` | los del paso 2 |

   Para generar una cadena aleatoria: `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`.
3. *Deploy*. Comprueba `https://<tu-api>.vercel.app/` → `{"status":"ok"}` y `/products/all` → la lista de productos.

Detalles en el README del backend: `vercel.json` (región `fra1`, 60 s por petición), límite de 4,5 MB por petición
y conexiones a Neon (`pg` con `attachDatabasePool`, lo que recomienda Neon para Vercel con Fluid compute, que viene activado
por defecto en los proyectos nuevos).

## 4. Frontend en Netlify ✅ hecho

Web en producción: **https://fitoprice.netlify.app** (sitio `fitoprice`, conectado a GitHub con la rama `main`),
con `VITE_API_URL=https://fitoprice-backend.vercel.app` en sus variables.

Desplegar desde el equipo con la CLI de Netlify (`npm i -g netlify-cli`, `netlify login`), desde `fitoprice-frontend`:

```powershell
netlify link --name fitoprice                       # una vez; crea .netlify/ (ignorado)
$env:VITE_API_URL = "https://fitoprice-backend.vercel.app"; npm run build
netlify deploy --prod --dir dist --no-build
```

Vite mete `VITE_API_URL` en el código al compilar: sin esa variable, la web compilada llamaría a `localhost:3000`.

Cómo se configura desde cero:

1. En [netlify.com](https://app.netlify.com), *Add new site > Import an existing project* con `fitoprice-frontend`
   (o en el sitio que ya existe, *Site configuration > Build & deploy*, rama `main`).
   `netlify.toml` ya indica el comando (`npm run build`) y la carpeta (`dist`).
2. *Site configuration > Environment variables*: `VITE_API_URL=https://<tu-api>.vercel.app` (sin barra final).
3. *Deploy*. Si la URL del sitio no es `fitoprice.netlify.app`, añádela a `CORS_ORIGINS` en Vercel y vuelve a desplegar la API.

## 5. Scraping con GitHub Actions

1. En GitHub, repositorio `fitoprice-scraping`, *Settings > Secrets and variables > Actions*:

   | Secreto | Valor |
   |---|---|
   | `FITOPRICE_API_URL` | `https://<tu-api>.vercel.app` |
   | `FITOPRICE_API_KEY` | el `SCRAPER_API_KEY` de Vercel |

2. *Actions > n8n > Run workflow* con `FitoPriceScraper` para probarlo. Debe terminar en verde con
   "FitoPriceScraper terminado correctamente" y la web enseñará una lectura nueva.
3. A partir de ahí se ejecuta solo: precios el día 1 de cada mes a las 5:17 UTC y registro oficial los sábados.
   Los horarios solo funcionan desde la rama `main`.

## Ramas

Se trabaja en `develop`. Vercel, Netlify y los horarios de GitHub Actions usan `main`: al fusionar `develop` en `main`
(por ejemplo con un pull request), Vercel vuelve a desplegar la API y Netlify compila y publica la web solos, en menos de un minuto.
Netlify también publica `develop` como *branch deploy* (`https://develop--fitoprice.netlify.app`), útil para probar antes de fusionar.

`main` y `develop` están igualados en los cuatro repositorios desde el 27/11/2026. En este repositorio de documentación
`main` tenía un historial propio (creado desde GitHub), así que se fusionó con `--allow-unrelated-histories`.

## Comprobaciones tras desplegar

- [ ] `https://<tu-api>.vercel.app/products/all` devuelve los productos.
- [ ] La web de Netlify carga el catálogo y las fichas (también al abrir un enlace directo a `/product?id=…`).
- [ ] Las fotos salen de `pub-xxxx.r2.dev` (clic derecho en una foto > abrir imagen).
- [ ] El login de administrador (`/login/admin`) funciona y el panel guarda cambios.
- [ ] La ejecución manual de *Actions > n8n* termina en verde.

## Costes y límites de los planes gratuitos

| Servicio | Límite | Uso de FitoPrice |
|---|---|---|
| Neon | 0,5 GB de datos; la base se suspende tras 5 min sin uso y tarda ~1 s en despertar | ~12 MB; crece unos kB por lectura |
| Cloudflare R2 | 10 GB, 1 M escrituras y 10 M lecturas al mes; sin coste de salida | ~600 fotos de decenas de kB |
| Vercel (Hobby) | Peticiones de hasta 4,5 MB y 60 s; uso no comercial | Una lectura mensual de ~200 kB |
| Netlify | 100 GB de tráfico al mes | Web estática pequeña |
| GitHub Actions | Gratis en repositorios públicos (2.000 min/mes en privados) | ~2 min por ejecución |
