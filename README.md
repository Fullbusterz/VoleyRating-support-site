# Página de soporte de Voley Rating

La página pública de ayuda y contacto de la app **Voley Rating**. Es un sitio
estático de tres archivos, escrito a mano: no hay dependencias, ni build, ni
`package.json`. Lo que está en `dist/` es exactamente lo que se publica.

El código de la app vive en otro repositorio:
[Fullbusterz/VoleyRating](https://github.com/Fullbusterz/VoleyRating).

## Qué contiene

```
dist/index.html      la página de soporte (contacto + preguntas frecuentes)
dist/privacidad.html la política de privacidad (castellano)
dist/privacitat.html  la política de privacidad (català)
dist/privacy.html     la política de privacidad (English)
dist/borrar-cuenta.html    cómo borrar la cuenta (castellano)
dist/esborrar-compte.html  cómo borrar la cuenta (català)
dist/delete-account.html   cómo borrar la cuenta (English)
dist/styles.css    los estilos
dist/icon.png      el icono de la app, usado como favicon y cabecera
.openai/hosting.json  configuración del despliegue
```

La página ofrece el correo de contacto `flixvoley@gmail.com` y cuatro preguntas
frecuentes: el código de acceso que no llega, no poder unirse a un equipo, no ver
el calendario o la votación, y cómo dar de alta un club. Está en español (`lang="es"`). La política de privacidad sí está en los tres
idiomas de la app: español, catalán e inglés, enlazados entre sí.

## Despliegue

Se publica en **GitHub Pages** con el flujo de trabajo `.github/workflows/pages.yml`,
que sirve el directorio `dist/` en cada push a `main`. La URL publica es:

**https://fullbusterz.github.io/VoleyRating-support-site/**

- Pagina de soporte: `https://fullbusterz.github.io/VoleyRating-support-site/`
- Politica de privacidad: `https://fullbusterz.github.io/VoleyRating-support-site/privacidad.html`
  (tambien `privacitat.html` en catala y `privacy.html` en ingles; les tres s'enllacen entre si)

Son las dos URL que piden Google Play y App Store. Por eso el repositorio es
publico: Pages no sirve repositorios privados en cuentas personales.

El proyecto de OpenAI hosting (`.openai/hosting.json`, `appgprj_6b1539e5bb9c8191882b108bfb45d96b`)
se conserva por si se quiere volver a usar, pero no es el despliegue vigente.

Para editar la pagina: cambiar el HTML o el CSS de `dist/` y hacer push. No hay
paso de compilacion que ejecutar antes.

## Pendiente

- **Queda decidir dos cosas del texto:** si se identifica al responsable del
  tratamiento con nombre y apellidos, que es lo que pide el RGPD y hoy solo
  figura como «un proyecto personal», y si se mantiene la edad mínima de 14 años.
- **Borrado de cuenta resuelto.** La app ya permite borrar la cuenta desde dentro
  (*Mi cuenta → Borrar mi cuenta*) y hay una página pública de solicitud de borrado
  en los tres idiomas (`borrar-cuenta.html`, `esborrar-compte.html`,
  `delete-account.html`), que es la URL que pide Google Play en Seguridad de los datos.
