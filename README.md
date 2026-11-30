# minosdigital.com

Web estática: HTML + Tailwind CSS v4 compilado. Sin JavaScript ni dependencias en el servidor.

## Estructura

```
public/            ← esto es lo que se sube al hosting (carpeta /public de Dondominio)
  index.html       ← castellano
  en/index.html    ← inglés
  css/style.css    ← CSS compilado (no editar a mano)
  fonts/           ← Cormorant Garamond + Barlow, autoalojadas (sin Google Fonts)
  img/             ← ilustraciones de Pablo Auladell + logo
src/input.css      ← fuente de Tailwind: paleta, fuentes y clases propias
```

## Editar y recompilar

```
npm install
npm run build      # genera public/css/style.css
npm run watch      # recompila al guardar mientras editas
```

Si añades clases de Tailwind nuevas en el HTML, recompila antes de subir.

## Subir

Por FTP (`ftp.minosdigital.com`) o desde el Administrador de archivos de Dondominio:
copia el **contenido** de `public/` dentro de `/public` en el hosting.

## Pendiente

- Teaser: sustituir el bloque «Próximamente» por el iframe (instrucciones en un comentario en el HTML, en los dos idiomas).
- Guion: añadir en Equipo cuando el contrato esté firmado (bloque comentado).
- Aviso legal (LSSI): una SL necesita en la web su razón social, NIF, domicilio y datos registrales.
