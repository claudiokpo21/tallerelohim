# Taller Elohim — Capacitación en Mecánica de Motos (Prof. Roña Castro)

Sitio estático (HTML + Tailwind por CDN). No requiere build.

## Páginas

| Ruta         | Archivo               | Descripción                          |
|--------------|-----------------------|--------------------------------------|
| `/`          | `index.html`          | Página principal (versión Paddock)   |
| `/catalogo`  | `catalogo/index.html` | Catálogo de cursos y módulos         |
| `/clasico`   | `clasico/index.html`  | Versión alternativa (diseño clásico) |

## Ver en local

```bash
npx serve .
```

## Subir a GitHub

```bash
git remote add origin https://github.com/USUARIO/taller-elohim.git
git branch -M main
git push -u origin main
```

## Deploy en Vercel

1. En vercel.com → **Add New → Project** → importar el repo.
2. Framework Preset: **Other**. Build Command: vacío. Output Directory: `.` (raíz).
3. Deploy.

O por CLI: `npx vercel --prod` desde esta carpeta.

## Nota sobre imágenes

Las imágenes apuntan a `lh3.googleusercontent.com` (generadas por Google Stitch).
Esos enlaces pueden dejar de funcionar con el tiempo: conviene descargarlas a
una carpeta `img/` y reemplazar las URLs en los HTML.
