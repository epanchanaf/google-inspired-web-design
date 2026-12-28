---
name: google-inspired-web-design
description: Diseña o adapta interfaces web cuando se pida expresamente la estética de Google Developers, Google Cloud, Google I/O, Material Design 3 para web o el estilo del portafolio de Edgardo Panchana. Use for Google-inspired web design, landing pages, dashboards and component styling. Se centra en diseño visual, no en integrar servicios de Google.
license: MIT
metadata:
  author: Edgardo Panchana
---

# Diseño web inspirado en Google

Conserva la finalidad, el idioma, la marca, las rutas y las interacciones del sitio. Aplica la estética al alcance pedido. Si se solicita un componente, limita los cambios a ese componente y a los recursos compartidos que realmente necesite.

## Elige la composición según la tarea

Inspecciona primero la pantalla, los componentes y el sistema de temas existente. Identifica la acción principal y qué necesita ver la persona para realizarla.

- **Portada o página de producto.** Centra el contenido en `min(1136px, 86%)`. Compón dos columnas equilibradas con texto y una imagen o ilustración. Destaca en azul una frase corta del título. Deja 32px antes de las acciones. Separa las secciones con una línea fina y 70–84px de aire vertical.
- **Catálogo o colección.** Usa tres columnas con 24px de separación horizontal y 48px vertical. Redondea la ilustración a 26px y deja el título, la descripción y las etiquetas sobre el fondo de la página. Reserva paneles destacados de hasta 36px de radio para una acción final.
- **Panel, tabla o formulario.** Conserva la densidad útil y los flujos de trabajo. Usa títulos de 28–40px, controles agrupados, etiquetas visibles, filas con divisores tenues y una acción primaria por grupo. En móvil da a las tablas anchas su propio desplazamiento horizontal. Mantén visibles los estados de error, carga y selección.
- **Navegación.** Si ya hay una barra superior, usa una superficie sólida, borde inferior de 1px y enlace activo con subrayado azul de 3px. Para una barra fija de 80px (68px en móvil), ajusta el desplazamiento de los enlaces internos para que el título quede visible.

## Integra el sistema visual

Lee [assets/theme.css](assets/theme.css) para obtener las dos paletas, la escala tipográfica y los tamaños de referencia. Mapea las variables a los nombres del proyecto. Si usas el archivo directamente, importa una copia local y coloca `data-gwd` en el contenedor de la interfaz. Pon `data-theme="dark"` en ese mismo elemento para el tema oscuro. El archivo solo define variables y no descarga fuentes.

- Usa Google Sans variable si está disponible, con una alternativa sans-serif del proyecto. Para una portada de título corto, usa peso 530, interlineado 1.015 y espaciado de letras −0.032em. Reduce el tamaño para títulos largos. Usa peso 500 en encabezados y controles, 400 en el cuerpo y una altura de línea de 1.5–1.6 para párrafos.
- Reserva el azul principal para acciones y enlaces. Combina cada fondo primario con el color de texto correspondiente. Usa el azul de acento en titulares grandes y detalles. Mantén el resto de la superficie neutra, plana y con pocas sombras.
- Da forma de píldora a los botones de acción. Usa 54px de alto y 26px de relleno horizontal en el principal, 46px y 24px en el secundario de fondo azul suave. Usa iconos redondeados de 20–24px en controles circulares con nombre accesible. Distingue las etiquetas informativas de los botones.
- En portadas, recorta la fotografía disponible sobre un círculo azul claro o crea una ilustración SVG relacionada con el contenido. Combina formas planas con dos o tres detalles pequeños, por ejemplo un trazo azul curvo, un asterisco amarillo y una estrella verde. En colecciones alterna fondos pastel. Evita decorar las áreas de lectura y los controles de trabajo. No repliques logotipos, fotos ni datos del portafolio original.
- Respeta el selector de tema existente. Si se solicita un selector nuevo, conserva la elección local y aplícala antes del primer pintado. Comprueba ambos temas, incluidos los textos sobre superficies pastel y los iconos.
- Usa transiciones de color y fondo de 180ms. Puedes elevar 3px la ilustración al pasar el puntero durante 350ms. Mantén el contenido estable, ofrece foco visible de 3px con separación de 4px y respeta `prefers-reduced-motion`.

## Comprueba la adaptación

Usa como referencia 880px para pasar a dos columnas y compactar la navegación, y 730px para apilar la portada y la colección. Ajusta el punto de cambio al contenido real. En móvil usa márgenes laterales cercanos al 5% y unos 42px entre secciones.

Prueba la vista estrecha y la amplia con el texto real. Revisa títulos largos, contraste, recortes, foco de teclado, menú y acción principal. Ejecuta la compilación o las pruebas disponibles del proyecto. Indica qué verificaste y qué quedó sin comprobar.
