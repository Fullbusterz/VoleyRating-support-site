# Página de soporte de Voley Rating

La página pública de ayuda y contacto de la app **Voley Rating**. Es un sitio
estático de tres archivos, escrito a mano: no hay dependencias, ni build, ni
`package.json`. Lo que está en `dist/` es exactamente lo que se publica.

El código de la app vive en otro repositorio:
[Fullbusterz/VoleyRating](https://github.com/Fullbusterz/VoleyRating).

## Qué contiene

```
dist/index.html    la página entera (contacto + preguntas frecuentes)
dist/styles.css    los estilos
dist/icon.png      el icono de la app, usado como favicon y cabecera
.openai/hosting.json  configuración del despliegue
```

La página ofrece el correo de contacto `flixvoley@gmail.com` y cuatro preguntas
frecuentes: el código de acceso que no llega, no poder unirse a un equipo, no ver
el calendario o la votación, y cómo dar de alta un club. Está en español
(`lang="es"`), a diferencia de la app, que está en español, catalán e inglés.

## Despliegue

Se publica en **OpenAI hosting**, no en GitHub Pages: por eso este repositorio
puede ser privado sin que la web deje de estar accesible. La configuración es
`.openai/hosting.json`, que sirve el directorio `dist` del proyecto
`appgprj_6b1539e5bb9c8191882b108bfb45d96b`.

Para editar la página: cambiar el HTML o el CSS de `dist/` y volver a desplegar.
No hay paso de compilación que ejecutar antes.

## Pendiente

- **La URL pública no está anotada aquí.** Conviene añadirla a este README en
  cuanto se confirme, porque las fichas de App Store y Google Play la piden como
  URL de soporte y hoy figura como pendiente en la documentación de publicación.
- **Falta la política de privacidad.** Google Play la exige en una página
  accesible sin iniciar sesión, de lectura pública y que no sea un PDF; esta
  página es el sitio natural para alojarla, y todavía no la incluye.
