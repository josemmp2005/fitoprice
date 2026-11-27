>  Este repositorio actúa como documentación principal del ecosistema **FitoPrice**,
> un proyecto dividido en tres partes: frontend, backend y automatización (n8n).
> Aquí encontrarás información general, enlaces y la visión completa del proyecto.

# FitoPrice
FitoPrice es una plataforma que permite comparar precios de insumos agrícolas entre diferentes proveedores.
Lee cada día los precios de fitosanitarios, abonos y correctores en tiendas online y los enseña juntos,
con su histórico, el precio por litro o kilo y los datos oficiales de cada producto, para que agricultores,
distribuidores y cooperativas compren con más información.

## Finalidad del Proyecto
El objetivo principal de este proyecto fue explorar el potencial de la automatización con n8n, aplicándola a un caso real dentro del sector agrícola.
Durante el proceso, identifiqué una oportunidad: no existía una herramienta específica para comparar precios de productos fitosanitarios, fertilizantes o abonos, un nicho clave en la optimización de costes del campo.

FitoPrice nació como una plataforma experimental, con la misión de aportar transparencia, eficiencia y tecnología a un sector que históricamente ha carecido de herramientas digitales avanzadas


## Características

-  **Comparación de precios** de productos agrícolas entre tiendas (Agricoal, FertiecoAgro y FertiTienda)
-  **Precio por litro o kilo**, sacado del envase que pone el nombre, para comparar envases distintos
-  **Gráficas históricas** de evolución de precios
-  **Registro Oficial de Productos Fitosanitarios**: usos autorizados por cultivo, dosis y plazo de seguridad,
   cargados cada semana desde el Ministerio de Agricultura
-  **Calculadora del coste del tratamiento**: producto necesario, envases y coste por hectárea
-  **Alternativas** con la misma materia activa
-  **Seguir precios** sin cuenta ("Tus productos", guardado en el navegador) y ver qué ha cambiado
-  **Scraping automatizado** con n8n: precios cada día y registro oficial cada semana
-  **Panel de administración** (acceso oculto) con control de empresas, productos y fuentes de datos
-  **Interfaz propia** con React, Tailwind y shadcn/ui, modo oscuro, skeletons y animaciones
-  **API propia con Express y PostgreSQL** (autenticación JWT, productos, precios, registro y configuración del scraping)


## Tecnologías

| Área | Tecnologías |
|------|--------------|
| **Frontend** | React · Vite · TypeScript · TailwindCSS · shadcn/ui · Recharts |
| **Backend** | Express · JWT · bcrypt |
| **Base de datos** | PostgreSQL (Docker en local, **Neon** en producción) |
| **Fotos** | **Cloudflare R2** |
| **Automatización** | n8n (Docker en local, **GitHub Actions** en producción) |
| **Despliegue** | **Vercel** (API) · **Netlify** (frontend) |


## Arquitectura

```
                 ┌──────────────── GitHub Actions (cada día / cada sábado) ───────────────┐
                 │  n8n: lee las tiendas y el registro del Ministerio                     │
                 └───────────────────────────────┬────────────────────────────────────────┘
                                                 │ X-API-Key
  Navegador ──► Netlify (React) ──── HTTPS ────► Vercel (API Express) ──► Neon (PostgreSQL)
      │                                                 │
      └──────────── fotos ◄──── Cloudflare R2 ◄─────────┘ (copia la foto de cada producto nuevo)
```

- n8n no toca la base de datos: lee la configuración y guarda los precios a través de la API.
- La base de datos solo guarda la URL de cada foto; las fotos están en R2.

Cómo desplegarlo todo, paso a paso: **[docs/DESPLIEGUE.md](docs/DESPLIEGUE.md)**.


## Uso
1. Busca un producto por nombre o materia activa desde el inicio o el catálogo.
2. Filtra por tienda o tipo y ordena por precio o por precio por litro o kilo.
3. Abre un producto para ver su precio en cada tienda, su evolución, el registro oficial y alternativas.
4. Calcula el coste del tratamiento con tu dosis y tus hectáreas.
5. Pulsa "Seguir este precio" para verlo en "Tus productos" la próxima vez.
6. (Admin) Entra por la ruta oculta del login para gestionar empresas, productos y páginas a leer.


## Próximos pasos

- [ ] Sistema de alertas personalizadas por email
- [ ] Más tiendas (Planeta Huerto es candidata: hay que adaptar su paginación)
- [ ] Integración de IA para predicción de precios
- [ ] Panel de métricas de scraping
- [ ] API pública para terceros

## Repositorios
- [Frontend](https://github.com/josemmp2005/fitoprice-frontend)
- [Backend](https://github.com/josemmp2005/fitoprice-backend)
- [N8N](https://github.com/josemmp2005/fitoprice-scraping)

## Autor
Desarrollado por **José M. M. P.**
-  [Contacto profesional](mailto:josemayenp@gmail.com)
 - [Portfolio](https://portfolio-jmmp.netlify.app/)
