# BBS — Baby Shower 2027

Invitación web responsive para el domingo 31 de enero de 2027. Tema visual: osito beige con moños rosa, arcoíris pastel, nubes y estrellas; base marfil con rosa empolvado, champagne y lavanda.

## Vista local

Abrir `index.html` directamente en un navegador o ejecutar `python3 -m http.server 8000` desde el repositorio y visitar `http://localhost:8000`.

## Publicar en GitHub Pages

1. Abrir Settings > Pages del repositorio.
2. En Build and deployment seleccionar Deploy from a branch.
3. Seleccionar `main` y `/ (root)` y pulsar Save.
4. Comprobar la URL indicada por GitHub una vez completado el despliegue. Para este repositorio se espera `https://teamdirecto.github.io/BBS/` si Pages está habilitado y no existe dominio personalizado.

## Configuración

Editar el objeto `EVENT` al final de `index.html` para definir hora, lugar, anfitriones, URL HTTPS de ubicación y mesa de regalos. La cuenta regresiva utiliza medianoche del 31 de enero en Ciudad de México como referencia provisional; ajustar `date` al horario del evento.

## Alcance inicial

- Sobre animado al entrar y opción para volver a abrirlo.
- Ilustración SVG original, animaciones y diseño adaptable.
- Cuenta regresiva dinámica.
- Secciones de detalles, confirmación, regalos y deseos.
- Formularios de demostración: no transmiten ni almacenan información.

## Pendientes

Backend, base de datos privada, autenticación administrativa, invitaciones únicas y confirmación real. No incluir datos personales de invitados, credenciales, tokens ni fotografías privadas en este repositorio público. La etiqueta noindex no constituye control de acceso. No compartir el sitio como invitación definitiva hasta que el RSVP real esté conectado y probado.
