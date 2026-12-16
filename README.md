# Tour 360 inmersivo para Apple Vision Pro (Schaller Design Lab)

## Objetivo
Una web propia (subdominio del VPS) para mostrar proyectos a clientes. Se abre en Safari del Vision Pro y, en modo inmersivo, la imagen rodea a la persona y la vista sigue el movimiento de la cabeza (lados, arriba, abajo). Referencia de experiencia: Kuula.

## Decisiones tomadas (Juan, 2026-12-16)
- Solo girar la cabeza. No se camina (sin 6DoF).
- Cambio de zona con un MENU FLOTANTE (mirar + pellizco). Puntos de salto en la escena quedan como opcional.
- No se compra equipo nuevo. Se usa el VPS existente (n8n ya corre ahí) con subdominios, Caddy/Traefik y HTTPS.
- Base visual: panoramas 360 reales exportados del software de render, no imágenes generadas por IA (las IA cambian detalles y no coinciden entre zonas). La IA, si se usa, solo para retoque de luz y ambiente, con revisión humana.
- Web PUBLICA: cualquiera entra con el Vision Pro y hace el recorrido. Pagina de administracion con clave solo para el equipo (subir imagenes, nombrar y ordenar zonas).
- Render con Lumion (modo 360 Panorama, proyección equirectangular, JPG). Proyectos tipo mansión, muchas zonas.
- Menu flotante solo con nombres de zona.
- Etiquetas de productos (KEF, luminarias) dentro de la imagen: al mirar y pellizcar muestran nombre, referencia y foto.
- Mini panel de admin (confirmado por Juan) para subir panoramas, nombrar zonas y cargar datos de productos.
- Cada producto lleva un punto visible: se mira, se pellizca y sale una tarjeta pequeña con su información. Solo mirar no basta, porque Safari del Vision Pro no le dice a la web a dónde mira la persona hasta que pellizca.
- Subdominio tipo tour.schallerdesignlab.io.
- El menú flotante queda siempre visible, un poco por debajo de la mirada.
- La portada muestra una galería pública con todos los proyectos.
- La página de administración usa una sola clave para todo el equipo.
- El tour está en español e inglés (menú, botones y tarjetas).
- Funciona en Vision Pro, celular y computador. En celular y computador se arrastra para girar.
- Panoramas mono o estéreo: se prueban los dos con la misma zona y después se decide.
- En la administración, los productos se asignan con un botón específico "Agregar producto": se pulsa, se hace clic sobre el producto en el panorama, se llena el formulario y se guarda o cancela. Sin pulsarlo, hacer clic no crea puntos. Un punto existente se puede editar, mover o eliminar.

## Tecnología
- three.js con WebXR (Safari visionOS 2 o superior).
- Panorama equirectangular por zona (2:1).
- Un archivo de configuración por proyecto (JSON): nombre, zonas, imagen de cada una, orden, etiquetas de productos opcionales.

## Primer paso
Visor de prueba con UNA zona, modo inmersivo y menú flotante, usando un panorama libre de ejemplo, para ver cómo se siente en el Vision Pro.

## Pendiente
- Exportar desde Lumion una zona en mono y en estéreo (opción "Stereoscopic", que genera un archivo por ojo). Confirmar versión de Lumion y resolución máxima.
- Acceso al VPS y subdominio. El modo inmersivo necesita HTTPS.

## Referencias
- Referencias de renders con IA y tours: https://claude.ai/artifact/LzQkNCi8JcPk3MmR74KGkZ
- Tours para probar en Vision Pro: https://claude.ai/artifact/WF5mjNE2DwiPhgoCZa3KBR
- Apple confirma: WebXR activo desde visionOS 2; modelos USDZ y video 360 en Safari desde visionOS 26. Kuula y Matterport no anuncian soporte para Vision Pro.
