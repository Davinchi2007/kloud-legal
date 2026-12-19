# KLOUD — documentación oficial

Sitio estático con las Condiciones del Servicio y la Política de Privacidad del bot de Discord KLOUD. Está construido con HTML5, CSS y JavaScript vanilla; no requiere backend, proceso de compilación ni dependencias de JavaScript.

## Objetivo de los documentos

- `terms.html`: explica las funciones de KLOUD, las reglas de uso y las responsabilidades de los usuarios.
- `privacy.html`: describe la información que puede procesarse mediante las funciones del bot y su relación con Discord y la administración de cada servidor.

KLOUD actualmente no dispone de una base de datos propia. La información relacionada con sus funcionalidades se gestiona mediante mensajes y canales de Discord. Antes de publicar, completa los marcadores de contacto y confirma que las descripciones reflejan el funcionamiento actual del servicio.

## Estructura

```text
kloud-legal/
├── index.html
├── terms.html
├── privacy.html
├── README.md
└── assets/
    ├── css/
    │   └── style.css
    └── js/
        └── main.js
```

## Publicar con GitHub Pages

1. Sube el contenido de `kloud-legal/` a un repositorio de GitHub. Para publicar en la raíz del sitio, estos archivos deben quedar en la raíz del repositorio o de la carpeta de publicación elegida.
2. En GitHub, abre **Settings → Pages**.
3. En **Build and deployment**, elige **Deploy from a branch**.
4. Selecciona la rama que contiene los archivos (por ejemplo, `main`) y la carpeta de publicación (`/(root)` o `/docs`, según dónde los hayas colocado); pulsa **Save**.
5. Espera a que termine la publicación. GitHub mostrará la dirección pública en esa misma sección.

No se necesita un servidor backend. Las rutas entre documentos y los recursos CSS/JavaScript son relativos para funcionar tanto en un sitio de proyecto como en un dominio personalizado.

## Actualizar las políticas

Edita la página correspondiente (`terms.html` o `privacy.html`) y actualiza la fecha visible y el valor `datetime` si cambia el contenido. Mantén sincronizadas las fechas del inicio y del pie de página de las páginas afectadas. Revisa también `index.html` si la fecha de actualización general debe cambiar.

No añadas afirmaciones sobre almacenamiento, seguridad, retención, eliminación o prácticas legales sin confirmarlas. En la Política de Privacidad se indica que no hay una base de datos propia y que la información puede permanecer en Discord; ajusta esa descripción si el funcionamiento del servicio cambia.

## Información que falta completar antes de publicar

- Sustituye `[CORREO DE CONTACTO]` en `terms.html` y `privacy.html` por un medio de contacto válido y revisado. El enlace `mailto:` también usa ese marcador.
- Confirma que las funciones, permisos, acceso de revisión y gestión de datos descritos siguen siendo exactos.
- Si existen canales oficiales de soporte, añade sus enlaces tras verificar que son públicos y están activos.

No se ha inventado un nombre legal, dirección, número de identificación, plazo de conservación, certificación ni garantía de seguridad.

## Enlaces públicos

Una vez publicado, la dirección base será la que indique **Settings → Pages**. Las páginas quedarán disponibles en:

- `https://<usuario>.github.io/<repositorio>/` (inicio)
- `https://<usuario>.github.io/<repositorio>/terms.html`
- `https://<usuario>.github.io/<repositorio>/privacy.html`

Sustituye `<usuario>` y `<repositorio>` por los valores de tu sitio. Si se publica desde un dominio personalizado o desde la raíz de la cuenta, usa la URL base que muestre GitHub Pages; las rutas relativas de navegación seguirán funcionando.
