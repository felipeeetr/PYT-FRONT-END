# Periódico Digital

Aplicación web desarrollada con Angular y TypeScript que simula un periódico digital. Organiza noticias de educación, tecnología, turismo y comercio mediante una interfaz con navegación por rutas, filtros, favoritos y gestión de publicaciones.

## Tecnologías

- **Angular 22:** framework de desarrollo frontend.
- **TypeScript:** lógica, modelos y tipado de la aplicación.
- **HTML:** estructura de las vistas.
- **CSS:** estilos y presentación.
- **localStorage:** persistencia local de noticias y favoritos.
- **GitHub Actions:** automatización del despliegue en GitHub Pages.

## Funcionalidades

- Portada con noticias principales, destacadas y recientes.
- Listado de noticias con búsqueda y filtros por categoría.
- Vista de detalle de cada publicación.
- Gestión de noticias favoritas.
- Creación y eliminación de noticias.
- Formulario de contacto con validaciones.
- Persistencia local de publicaciones y favoritos.
- Búsqueda que ignora mayúsculas y tildes.

## Arquitectura y organización

La aplicación está organizada mediante componentes reutilizables, páginas, modelos, servicios y utilidades.

```text
PYT-FRONT-END/
├── public/
│   └── favicon.ico
├── src/
│   ├── app/
│   │   ├── components/
│   │   │   ├── category-filter/
│   │   │   ├── footer/
│   │   │   ├── header/
│   │   │   └── news-card/
│   │   ├── models/
│   │   │   ├── noticia.ts
│   │   │   └── site-info.ts
│   │   ├── pages/
│   │   │   ├── contacto/
│   │   │   ├── detalle-noticia/
│   │   │   ├── favoritos/
│   │   │   ├── gestionar-noticias/
│   │   │   ├── home/
│   │   │   └── noticias/
│   │   ├── services/
│   │   │   └── noticias.service.ts
│   │   ├── utils/
│   │   │   └── texto.ts
│   │   ├── app.config.ts
│   │   ├── app.routes.ts
│   │   ├── app.ts
│   │   ├── app.html
│   │   └── app.css
│   ├── index.html
│   ├── main.ts
│   └── styles.css
├── .github/
│   └── workflows/
├── angular.json
├── package.json
└── tsconfig.json
```

### Responsabilidades principales

| Elemento | Función |
|---|---|
| `components/` | Componentes reutilizables de interfaz. |
| `pages/` | Páginas asociadas a las rutas de la aplicación. |
| `models/` | Interfaces y estructuras de datos. |
| `services/` | Centralización de la lógica de noticias y persistencia. |
| `utils/` | Funciones auxiliares para el procesamiento de texto. |
| `app.routes.ts` | Configuración de navegación. |
| `app.config.ts` | Configuración global de la aplicación. |

## Conceptos de Angular aplicados

- Componentes standalone.
- Angular Router con rutas y parámetros.
- Signals para gestión reactiva de estado.
- Interpolación y property binding.
- Event binding y two-way binding.
- Comunicación entre componentes mediante `@Input` y `@Output`.
- Formularios reactivos con `FormBuilder` y `Validators`.
- Control flow mediante `@if`, `@for`, `@empty` y `@else`.
- Pipes para presentación de fechas.
- Servicios e inyección de dependencias mediante `inject()`.

## Navegación

| Ruta | Funcionalidad |
|---|---|
| `/` | Portada del periódico. |
| `/noticias` | Listado, búsqueda y filtros por categoría. |
| `/detalle-noticia/:id` | Detalle de una publicación. |
| `/favoritos` | Noticias guardadas. |
| `/contacto` | Formulario de contacto. |
| `/gestionar-noticias` | Creación y eliminación de publicaciones. |
| `/inicio` | Redirección a la portada. |

## Servicios y persistencia

`NoticiasService` centraliza las operaciones relacionadas con las publicaciones:

- Carga de noticias iniciales.
- Consulta de publicaciones por identificador.
- Creación y eliminación de noticias.
- Gestión de favoritos.
- Obtención de noticias destacadas.
- Almacenamiento de información en `localStorage`.

Los datos se conservan en el navegador incluso después de recargar la página.

## Instalación y ejecución

**Requisitos:**
- Node.js compatible con la versión de Angular del proyecto.
- npm.

Clonar el repositorio:

```bash
git clone https://github.com/felipeeetr/PYT-FRONT-END.git
cd PYT-FRONT-END
```

Instalar dependencias:

```bash
npm install
```

Iniciar el servidor de desarrollo:

```bash
npm start
```

Abrir en el navegador:

```text
http://localhost:4200/
```

## Compilación

Generar la compilación de producción:

```bash
npm run build
```

Otros scripts disponibles:

```bash
npm run watch
npm run format
```

## Despliegue

La aplicación se publica mediante **GitHub Actions** en GitHub Pages.

**Demo:** https://felipeeetr.github.io/PYT-FRONT-END/

El flujo automatizado se ejecuta al realizar cambios en la rama `main`, instala las dependencias, compila la aplicación y publica los archivos generados.

## Contexto

Proyecto académico de desarrollo frontend enfocado en Angular, TypeScript, componentes reutilizables, navegación, gestión de estado y persistencia de información en el navegador.
