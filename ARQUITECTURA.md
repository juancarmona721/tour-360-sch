# Arquitectura del tour 360 inmersivo

Schaller Design Lab · Versión 1.1, para revisión · 16 de diciembre de 2026 · Cambio: los renders se hacen con Lumion, no con D5 Render

Parte de las decisiones de [README.md](README.md). Si solo vas a leer una parte, lee el resumen y las [preguntas del final](#13-preguntas-para-juan).

## Resumen en lenguaje sencillo

**Qué se construye.** Una página web con dos caras:

- **El tour**, público. Muestra una galería de proyectos. Al abrir uno, la persona ve la primera zona y puede entrar en modo inmersivo con el Vision Pro, o arrastrar para girar en celular y computador.
- **La administración**, con clave. El equipo sube panoramas, ordena zonas y marca productos.

Ambas las atiende un solo programa en el VPS, separado de n8n. La información se guarda en archivos dentro de una carpeta, sin base de datos, así que copiar esa carpeta es copiar todo el tour.

**Lo que se decidió es viable.** Ninguna decisión del README hay que echarla atrás. Cuatro necesitan un ajuste o un cuidado:

| Decisión | Qué pasa | Propuesta |
|---|---|---|
| Menú siempre visible | Apple desaconseja fijar cosas rígidamente a la cabeza, porque incomoda. Además, un menú así huiría hacia abajo cuando la persona baja la vista para usarlo. | El menú acompaña con suavidad: se queda quieto con movimientos pequeños y se reubica cuando la persona gira de verdad. |
| Menú solo con nombres de zona | El idioma necesita un lugar y en modo inmersivo no hay otra barra. | La lista sigue teniendo solo zonas. El botón de idioma va aparte, en una pastilla pequeña a la derecha. |
| Mono o estéreo | El estéreo gasta el doble de memoria, y un punto a la distancia equivocada se ve doble. | Cada zona admite las dos versiones para compararlas. El sistema calcula la distancia de cada punto y tú la corriges si hace falta. |
| Una sola clave para el equipo | No se sabe quién hizo cada cambio, y si la clave se filtra, se filtra para todos. | Se mantiene, con límite de intentos, papelera para recuperar lo borrado y cambio de clave que cierra todas las sesiones. |

**Nitidez.** Un panorama 8K se verá bien, pero algo más suave que la pantalla del Vision Pro. Es el máximo que esperamos de Lumion, y falta confirmarlo en tu versión. Con ray tracing activado, Lumion solo llega a 4096 × 2048 y no hace estéreo, así que los panoramas del tour conviene renderizarlos sin ray tracing.

**Estéreo en Lumion.** La opción "Stereoscopic" genera dos panoramas, uno para el ojo izquierdo y otro para el derecho.

**Cómo se construye.** En seis fases, cada una con algo que puedas probar. La primera es una zona de ejemplo en tu Vision Pro.

**Qué necesito de ti para empezar.** Una dirección con HTTPS para la prueba (pregunta 1). Lo demás puede esperar a su fase.

---

## 1. Componentes y cómo se conectan

```text
 Vision Pro · celular · computador            Computador del equipo
              |                                        |
              |  HTTPS                                 |  HTTPS + clave
              v                                        v
 +------------------------------ VPS ------------------------------+
 |   Proxy existente (Caddy, Traefik u otro)                       |
 |      |                                  |                       |
 |      | tour.schallerdesignlab.io        | dirección de n8n      |
 |      v                                  v                       |
 |   Contenedor del tour                 n8n (no se toca)          |
 |     - entrega el visor y la administración                      |
 |     - lee y guarda datos                                        |
 |     - prepara las imágenes                                      |
 |      |                                                          |
 |      v                                                          |
 |   Carpeta de datos: textos, originales, imágenes para la web    |
 +------|----------------------------------------------------------+
        v
   Copia de seguridad diaria, fuera del VPS
```

| Componente | Qué hace | Qué no hace |
|---|---|---|
| **Visor** | Muestra la galería, los panoramas, el menú, los puntos y las tarjetas. Corre en el dispositivo del visitante. | No modifica nada. |
| **Administración** | Formularios y un panorama donde se marcan productos. Usa el mismo motor de panoramas que el visor, para que el punto quede donde se vio. | No está pensada para usarse con el Vision Pro puesto. |
| **Servidor** | Revisa la clave, valida y guarda datos, recibe archivos y genera los tamaños para la web. | No dibuja panoramas. |
| **Almacenamiento** | Una carpeta con tres partes: datos, originales e imágenes para la web. | No necesita base de datos. |

**Recorrido de una imagen:** exportas de Lumion → la subes → el servidor guarda el original y crea versiones para cada dispositivo → revisas → publicas → el visor descarga solo la versión que le conviene.

Las imágenes para la web siempre se pueden volver a generar desde los originales. Los datos y los originales son lo que hay que proteger.

## 2. Tecnologías elegidas

| Pieza | Elección | Por qué |
|---|---|---|
| Visor | three.js con WebXR | Ya decidido. Trae el soporte para mostrar una imagen distinta a cada ojo. |
| Páginas | TypeScript con Vite, sin React ni similares | Son pocas pantallas, y un framework agregaría mantenimiento. |
| Servidor | Node.js 24 o 26 (versiones con soporte largo) con Fastify | El mismo lenguaje en todo el proyecto, con piezas oficiales para subir archivos y limitar intentos. |
| Imágenes | sharp | Redimensiona panoramas grandes con poca memoria. |
| Datos | Un archivo JSON por proyecto y uno de productos | Sigue el README, se puede leer a simple vista y se respalda copiando. |
| Empaque | Un contenedor Docker | Aísla el tour de n8n y permite volver a la versión anterior. |
| HTTPS | El proxy que ya exista en el VPS | Evita que dos programas compitan por los mismos puertos. |
| Copias | restic | Copias cifradas e incrementales hacia muchos destinos. |

La versión de three.js se deja fija y se actualiza a propósito, con prueba en el Vision Pro, porque cambia a menudo.

**Cuándo haría falta una base de datos.** Con cuentas por persona, muchos editores a la vez o miles de productos. Hoy no aplica. Si llega el momento, el visor no cambia, porque recibe los datos del servidor y no de los archivos.

## 3. Modelo de datos

```text
Proyecto ──< Zona ──< Punto >── Producto (catálogo único)
               |
               +── Imagen mono      (opcional)
               +── Imagen estéreo   (opcional)
```

El producto guarda **qué es**. El punto guarda **dónde está**. Si un parlante KEF aparece en cinco zonas, hay un producto y cinco puntos, y al corregir su referencia cambia en las cinco.

**Proyecto**

| Campo | Detalle |
|---|---|
| Identificador | Fijo, no cambia aunque cambie el nombre |
| Dirección web | Por ejemplo, `casa-del-lago` |
| Nombre y descripción corta | Español e inglés |
| Portada | Imagen para la galería |
| Estado y orden | Borrador o publicado, y posición en la galería |
| Zonas | Lista ordenada. La primera es la de entrada |
| Revisión | Número que aumenta con cada cambio. Evita que dos personas se pisen |

**Zona**

| Campo | Detalle |
|---|---|
| Nombre | Español e inglés |
| Imagen mono e imagen estéreo | Cualquiera de las dos, o ambas |
| Versión activa | Cuál ve el público |
| Vista inicial | Hacia dónde mira la persona al entrar |
| Visible | Permite preparar una zona sin mostrarla |
| Puntos | Lista de puntos de producto |

**Imagen**

| Campo | Detalle |
|---|---|
| Tipo | Mono o estéreo |
| Archivos | Dos, uno por ojo (solo estéreo) |
| Separación entre ojos | El "Eye to Eye distance" usado en Lumion (solo estéreo) |
| Ajuste horizontal | Corrección fina entre los dos ojos. Normalmente cero (solo estéreo) |
| Originales y versiones | Archivos subidos, tamaño y lista de versiones generadas |

**Producto** (catálogo compartido por todos los proyectos)

| Campo | Detalle |
|---|---|
| Nombre | Español e inglés. Si son iguales, se escribe una vez |
| Referencia | Una sola, sin traducción |
| Marca | Opcional |
| Descripción corta | Opcional, español e inglés |
| Foto | Una |

**Punto**

| Campo | Detalle |
|---|---|
| Producto | Enlace al catálogo |
| Dirección | Dos ángulos: horizontal y vertical |
| Distancia | En metros. Solo se usa en estéreo |
| Origen de la distancia | Automática o corregida a mano |

**Reglas**

- La posición se guarda en **ángulos, no en píxeles**. Así sirve igual en 4K, 8K o 12K.
- Un producto en uso no se puede borrar. El sistema muestra en qué zonas está.
- Si falta un texto en inglés se muestra el español, y la administración lo señala.
- Al reemplazar un panorama los puntos se conservan, con un aviso para revisarlos, porque la cámara pudo moverse.

Los textos fijos (botones, avisos) van con el visor en ambos idiomas y no se editan desde la administración.

## 4. Visor

### Comportamiento por dispositivo

| | Vision Pro | Celular | Computador |
|---|---|---|---|
| Girar | Mover la cabeza | Arrastrar | Arrastrar |
| Elegir | Mirar y pellizcar | Tocar | Clic |
| Imagen | Mono o estéreo | Un solo ojo | Un solo ojo |
| Menú | Flotante en el espacio | Barra inferior | Barra inferior |

En el Vision Pro, la página se abre primero como una ventana normal de Safari, donde también se puede arrastrar. El botón **"Entrar al recorrido"** inicia el modo inmersivo, y Safari pide permiso. Ese paso lo exige el navegador y no se puede saltar.

Cambiar de zona o de idioma ocurre sin salir del modo inmersivo. Para cambiar de **proyecto** se vuelve a la galería. La Digital Crown sale del recorrido en cualquier momento.

### Qué pasa con la posición de la cabeza

La esfera con el panorama se mantiene centrada en la cabeza. Si la persona se inclina o da un paso, la imagen no se deforma, pero tampoco hay sensación de avanzar. Es la consecuencia normal de "solo girar" y se nota un poco más en estéreo. Conviene hacer el recorrido sentado.

### Menú flotante

- **Lugar:** a unos 1,5 m y unos 25° por debajo de la mirada.
- **Movimiento:** se queda quieto mientras la persona mira dentro de un margen cercano, incluido el propio menú. Si gira más allá, el menú la alcanza con suavidad.
- **Contenido:** hasta cinco zonas a la vez, con flechas para pasar de página. Una mansión con 25 zonas en una sola fila sería ilegible.
- **Estado:** la zona actual aparece resaltada.

Las medidas son puntos de partida y se ajustan en la fase 1 con el visor puesto.

### Selector de idioma (propuesta)

Una pastilla **ES | EN** a la derecha del menú, separada de las zonas. Está en el mismo sitio en los tres dispositivos, y también arriba a la derecha en la galería.

```text
   [ ‹ ]  Entrada   Sala   [Cocina]   Terraza   Estudio  [ › ]     ( ES | EN )
```

Al entrar se usa el idioma del dispositivo: español si está en español, inglés en cualquier otro caso. Después se recuerda lo que la persona elija. Un enlace también puede fijar el idioma, útil para enviárselo a un cliente.

### Puntos y tarjetas

- El punto es un círculo claro con borde oscuro, visible sobre fondos claros y oscuros.
- El área que responde al pellizco es más grande que el dibujo, de unos 3° a 4°, para tolerar imprecisión de la mirada.
- Si dos áreas se cruzan, gana el punto más cercano a donde miraba la persona.
- La tarjeta muestra foto, nombre y referencia. Aparece junto al punto, orientada hacia la persona y sin tapar el menú.
- Solo hay una tarjeta abierta a la vez. Se cierra con su botón, pellizcando fuera o abriendo otra.

**Como no hay efecto al mirar,** la respuesta llega al pellizcar: el elemento se ilumina de inmediato y la acción ocurre al soltar. Por eso los botones deben parecer botones sin ayuda. En computador sí puede haber efecto al pasar el cursor, pero nada importante depende de él.

### Cambio de zona

1. La imagen se oscurece en un instante.
2. Entra la zona nueva, primero en baja resolución si la completa no está lista.
3. La vista inicial queda frente a donde la persona está mirando.
4. La imagen nítida reemplaza a la otra sin interrumpir.

El oscurecido evita el destello y oculta el pequeño tirón de cargar una imagen grande.

### Si algo falla

| Situación | Respuesta |
|---|---|
| No hay modo inmersivo | Se usa el modo de arrastrar, sin mostrar un botón que no sirve |
| La zona no carga | Se queda en la actual, con aviso y opción de reintentar |
| Falta memoria | Baja a una versión más pequeña |
| La persona niega el permiso | Vuelve a la ventana normal con una explicación corta |

### Detalle técnico

- **Sesión:** `immersive-vr` con espacio de referencia `local`. No se pide seguimiento de manos, porque no hace falta y mostraría un segundo permiso.
- **Entrada:** `transient-pointer`. El rayo del pellizco indica a dónde miraba la persona al empezar. Se captura en `selectstart` y se confirma en `select`.
- **Estéreo:** una esfera por ojo, usando las capas 1 (izquierdo) y 2 (derecho) de three.js.
- **Menú y tarjetas:** en modo inmersivo el HTML no se ve, así que se dibujan como texturas. En celular y computador son HTML normal. Ambos usan los mismos textos y datos.
- **WebXR Layers** podría dar más nitidez y menos consumo, pero no hay confirmación de que esté activo en el Vision Pro (ver [sección 11](#11-confirmado-y-supuesto)). El diseño no depende de ello.

## 5. Administración

Está en `/admin` y se usa desde un computador.

**Entrada.** Una clave para todo el equipo. La sesión dura 12 horas.

**Proyectos.** Crear, editar, ordenar, publicar y despublicar. Un proyecto nuevo empieza como borrador, visible solo con la clave. En uno ya publicado, cada cambio guardado se ve de inmediato. Para preparar una zona nueva sin mostrarla se usa "visible: no".

**Zonas**

1. Arrastras uno o varios archivos. Cada panorama mono, o cada pareja izquierdo y derecho, crea una zona con el nombre del archivo.
2. El sistema propone las parejas según los nombres, y tú confirmas cuál es el ojo izquierdo.
3. Ves el avance de la subida y de la preparación. Si se corta internet, la subida continúa donde iba.
4. Escribes el nombre en ambos idiomas, ordenas arrastrando y eliges la vista inicial.
5. Si hay versión mono y estéreo, eliges cuál ve el público.

**Botón "Agregar producto"**

1. Lo pulsas. La pantalla indica "Haz clic sobre el producto" y cambia el cursor. Puedes seguir arrastrando para girar.
2. Haces clic sobre el producto. Aparece un punto provisional.
3. En el formulario eliges un producto del catálogo o creas uno nuevo.
4. Si la zona es estéreo, revisas la distancia (sección 7).
5. **Guardar** crea el punto. **Cancelar**, o la tecla Escape, no deja nada.

Sin pulsar el botón, un clic nunca crea puntos. Al hacer clic sobre un punto existente salen tres opciones:

| Opción | Qué hace |
|---|---|
| **Editar** | Cambia los datos. Si el producto se usa en otras zonas, avisa que el cambio se verá en todas. También permite cambiar el punto a otro producto. |
| **Mover** | El siguiente clic fija la nueva posición, con guardar o cancelar. La distancia se vuelve a calcular. |
| **Eliminar** | Quita el punto tras confirmar. El producto sigue en el catálogo. |

**Catálogo de productos.** Lista con buscador, para editar y ver dónde se usa cada uno.

**Papelera.** Proyectos, zonas, puntos y productos borrados se pueden recuperar durante 30 días.

**Dos personas a la vez.** Si alguien guardó antes que tú, el sistema te avisa y te pide recargar, en vez de borrar su trabajo en silencio.

## 6. Tratamiento de imágenes

### Qué subir

- JPG de calidad alta o PNG, en proyección equirectangular.
- Proporción 2:1. En estéreo, los dos archivos tal como salen de Lumion.
- Resolución recomendada: la mayor que ofrezca Lumion, idealmente 8192 × 4096.
- Cámara a la misma altura en todas las zonas, unos 1,6 m, y nivelada.

### Nitidez

iFixit estima que la pantalla del Vision Pro muestra en promedio 34 píxeles por grado. Un panorama reparte su ancho en 360 grados:

| Ancho | Píxeles por grado | Comparado con la pantalla |
|---|---|---|
| 4096 (4K) | 11 | Claramente borroso |
| 8192 (8K) | 23 | Bueno, algo suave |
| 12288 (12K) | 34 | Casi igual |
| 16384 (16K) | 46 | Sobra detalle |

### Memoria

El peso del archivo importa para la descarga. Una vez abierta, la imagen ocupa mucho más:

| Ancho | Memoria mono | Memoria estéreo |
|---|---|---|
| 2048 | 11 MB | 21 MB |
| 4096 | 43 MB | 85 MB |
| 8192 | 171 MB | 341 MB |
| 12288 | 384 MB | 768 MB |
| 16384 | 683 MB | 1.365 MB |

Son cálculos, con 4 bytes por píxel más las copias reducidas que evitan el parpadeo.

**Límite por imagen.** El código actual de WebKit, el motor de Safari, fija 16384 píxeles por lado en los chips de Apple recientes y 8192 en el **simulador**. Por eso el simulador no sirve para validar resoluciones. El límite práctico será la memoria, que Apple no documenta para una página en el Vision Pro. Se mide en la fase 1.

### Versiones que genera el servidor

| Versión | Uso | Peso estimado por ojo |
|---|---|---|
| 2048 × 1024 | Vista previa inmediata | 0,3 a 0,6 MB |
| 4096 × 2048 | Celulares, y reserva si falta memoria | 1,5 a 3 MB |
| 8192 × 4096 | Vision Pro y computador. **Opción inicial** | 6 a 12 MB |

- Nunca se agranda una imagen. Si subes 4K, no se crea la de 8K.
- El estéreo ya llega separado en un archivo por ojo.
- **Formato: JPG de calidad alta.** Abre rápido y funciona en todas partes. La calidad se elige mirando paredes lisas con luz degradada, donde primero aparecen franjas. Para un estudio de iluminación eso importa más que ahorrar unos megas.
- **Reserva:** si la memoria resulta ser el problema, el formato KTX2 la reduce a cerca de la cuarta parte, con archivos más pesados y una preparación más lenta. No se incluye de entrada.

### Tiempos de carga estimados

Solo descarga. No incluyen abrir la imagen, que se mide en la fase 1.

| Conexión real | 8K mono (10 MB) | 8K estéreo (20 MB) |
|---|---|---|
| 20 Mbps | 4 s | 8 s |
| 50 Mbps | 1,6 s | 3,2 s |
| 100 Mbps | 0,8 s | 1,6 s |

**Metas:** vista previa en menos de 1 segundo y zona ya precargada en menos de 1 segundo, con buena conexión.

### Precarga

1. Primero la zona actual, de la vista previa a la versión completa.
2. Luego las vistas previas de las demás zonas, que pesan poco.
3. Luego la versión completa de la zona siguiente y la anterior, **descargadas pero sin abrir**, para no gastar memoria.
4. Al cambiar de zona se libera la memoria de la que se deja.

En celulares, o con ahorro de datos activo, solo se hacen los pasos 1 y 2. Cada archivo tiene un nombre único por versión, así que el navegador lo guarda y no lo vuelve a bajar.

## 7. Estéreo

### Cómo se acomodan las dos imágenes

Lumion entrega dos archivos, uno por ojo, así que no hay que recortar una imagen apilada. Al subir se indica cuál es cuál, y un botón los intercambia si la profundidad se siente al revés.

Si en la prueba todo se ve más cerca y pequeño de lo real, se corrige con el **ajuste horizontal** del modelo de datos.


### Por qué cada punto necesita una distancia

En estéreo, cada ojo ve el producto en una dirección ligeramente distinta, y esa diferencia comunica la distancia. Si el producto parece estar a 2 m y el punto se dibuja a 10 m, los ojos no pueden enfocar ambos y el punto se ve doble o "atraviesa" la pared.

### Cómo se obtiene

1. **Automática.** Al hacer clic, el sistema busca el mismo detalle en la imagen del otro ojo y mide el desplazamiento. De ahí sale la distancia.
2. **Revisión.** Dos lupas muestran el punto sobre cada ojo. Si cae sobre el mismo detalle en ambas, está bien.
3. **Corrección.** Un control deslizante acerca o aleja el punto mientras miras las lupas.

Si el sistema no está seguro, por ejemplo en una pared lisa, un reflejo o un vidrio, propone 3 m y pide revisarlo a mano.

**Precisión esperada** con 8K y separación de 63 mm:

| Distancia | Diferencia entre ojos | Cada píxel de error equivale a |
|---|---|---|
| 1,5 m | 55 px | 3 cm |
| 3 m | 27 px | 11 cm |
| 5 m | 16 px | 32 cm |
| 10 m | 8 px | 1,4 m |

A 10 m el error en metros crece, pero casi no se nota: sigue siendo un solo píxel.

### Detalle técnico

- **Fórmula:** distancia = (separación de ojos ÷ 2) ÷ seno(diferencia angular ÷ 2). Se calcula con 63 mm como referencia y representa la distancia **aparente**, la que percibe el visitante. Puede no coincidir con la del modelo 3D, y está bien que así sea.
- **Dirección:** se guarda la intermedia entre ambos ojos. Al mostrar un solo ojo en celular o computador, el punto se corrige con la distancia para seguir sobre el producto.
- **Esfera:** muy grande y centrada en la cabeza, para no añadir profundidad falsa.
- **Tamaño del punto:** constante a la vista, sin importar la distancia.
- **Tarjeta y menú:** la tarjeta se ubica un poco delante del producto y como máximo a 1,5 m. Ambos se dibujan siempre por encima de la imagen. Si hay un mueble más cerca que el menú puede sentirse un conflicto de profundidad, y la solución es alejar la cámara del mueble.
- **Mono:** los puntos se dibujan a la misma distancia lejana del panorama y se ignora la guardada. A 2 m se verían dobles.

### Límites del panorama estéreo

La profundidad es correcta mirando cerca del horizonte, pierde calidad hacia el techo y el piso, y se degrada al ladear la cabeza. Es propio de esta técnica y no de Lumion. Afecta a las luminarias de techo, así que hay que mirarlas con atención en la prueba.

Lumion tiene además el ajuste "Horizontal Slices" para la calidad, que aumenta bastante el tiempo de render.

### Cómo decidir entre mono y estéreo

La misma zona, la misma cámara y el mismo tamaño, alternando entre ambas versiones con un botón de prueba. Evalúa sensación de escala, comodidad tras cinco minutos, nitidez, luminarias de techo, tiempo de carga y tiempo de render en Lumion.

## 8. Despliegue en el VPS

### Primero, mirar sin tocar

Antes de instalar se hace un inventario de solo lectura: qué proxy atiende HTTPS, cómo corre n8n, versión de Docker, memoria, procesador, disco libre y copias existentes. Según el resultado:

| Si el VPS tiene | Se hace |
|---|---|
| **Traefik en Docker** | El contenedor del tour se conecta a su red y se anuncia con etiquetas. Normalmente no hay que reiniciar nada. |
| **Caddy** | Se agrega un bloque para el subdominio y se recarga la configuración, sin corte. |
| **Nginx u otro proxy** | Se agrega un sitio nuevo, con la misma idea. |
| **Ningún proxy, n8n expuesto directamente** | Hay que instalar uno, y eso sí toca n8n. Se planea aparte, con copia previa y horario acordado. |

El subdominio es un registro DNS que apunta al VPS. El certificado HTTPS lo obtiene y renueva el proxy.

### Cómo se protege n8n

- Contenedor, red y carpeta propios. No se comparte nada con n8n, salvo la conexión con el proxy.
- Tope de memoria y procesador para el tour.
- Las imágenes se preparan **de a una**.
- Si el espacio libre baja de 10 GB o del 15 %, se rechazan subidas nuevas con un aviso claro.
- Antes de instalar: instantánea del VPS. Después: comprobar que n8n abre y ejecuta un flujo.
- Para deshacer basta con detener el contenedor del tour y quitar su regla del proxy.

### Memoria y disco

| Recurso | Cómodo | Mínimo | Si no alcanza |
|---|---|---|---|
| Memoria libre | 2 GB | 1 GB | Las versiones se preparan en el computador de quien sube |
| Disco libre | 40 GB | 20 GB | Los originales quedan fuera del VPS |

Como referencia, una zona estéreo 8K puede ocupar entre 60 y 170 MB con sus originales, así que 30 zonas serían de 2 a 5 GB. Son estimaciones por confirmar con tus archivos.

### Un detalle que suele fallar

- **Subidas largas.** Traefik corta por defecto las peticiones que tardan más de 60 segundos. A 10 Mbps, eso son unos 75 MB. El tour sube en partes de 5 MB, sin cambiar un ajuste que también afectaría a n8n.

### Copias de seguridad

| Qué | Cuándo | Cuánto se guarda |
|---|---|---|
| Datos, fotos y originales | Cada noche, cifrados y **fuera del VPS** | 7 diarias, 4 semanales y 6 mensuales |
| Datos (archivos JSON) | Antes de cada cambio, en el mismo VPS | Últimas 50 versiones |
| VPS completo | Antes de cada instalación importante | La última |

- Si una copia falla, llega un aviso. Puede enviarlo n8n.
- Se prueba una restauración antes de publicar y luego cada tres meses. Una copia que nunca se restauró no cuenta.
- La clave de cifrado se guarda fuera del VPS. Sin ella, las copias no sirven.
- Esto cubre el tour, **no n8n**. Conviene confirmar que n8n tenga la suya.

## 9. Seguridad

**Qué se protege.** Que nadie ajeno cambie o borre contenido, y que un fallo del tour no alcance a n8n.

**Qué no se puede proteger.** Todo panorama publicado se puede descargar, porque el navegador necesita recibirlo. Bloquear el clic derecho no lo evita. No publiques nada que el cliente no haya autorizado, y cuida nombres, direcciones y obras de arte visibles.

| Riesgo | Medida |
|---|---|
| Adivinar la clave | Mínimo 16 caracteres, máximo 5 intentos cada 15 minutos por conexión, y un tope general |
| Clave filtrada | Se puede cambiar en cualquier momento, y al hacerlo se cierran todas las sesiones. Hay que cambiarla cuando alguien sale del equipo |
| Robo del archivo de la clave | Se guarda solo su huella (scrypt), nunca la clave |
| Robo de la sesión | Cookie `HttpOnly`, `Secure` y `SameSite=Strict`, solo por HTTPS |
| Otra web actuando en tu nombre | Se comprueba el origen de cada cambio |
| Archivo malicioso | Solo JPG y PNG, verificados por contenido. Se vuelven a generar, sin metadatos y con nombre nuevo. Máximo 600 MB |
| Texto con código oculto | Los textos se muestran siempre como texto, y una política de contenido (CSP) bloquea programas externos |
| Borradores | El servidor no entrega ni sus datos ni sus imágenes sin la clave |
| Fallo dentro del tour | Contenedor sin permisos de administrador, sin acceso a Docker ni a los archivos de n8n |
| Borrado accidental o malintencionado | Papelera, versiones anteriores y copia externa |
| Componentes desactualizados | Revisión mensual. Las actualizaciones se prueban antes |

Queda un registro con fecha, conexión y acción. Con una sola clave **no puede decir qué persona fue**. Si algún día importa, el paso natural son cuentas individuales.

El visor no usa cookies de seguimiento ni analítica. Solo recuerda el idioma en el dispositivo.

## 10. Plan por fases

Cada fase termina cuando tú la pruebas y la apruebas.

### Preparación (en paralelo, no frena la fase 1)

- Inventario del VPS y subdominio.
- Exportar de Lumion una misma zona en mono y en estéreo.

### Fase 1. Una zona en el Vision Pro

**Incluye:** un panorama libre de Poly Haven (licencia CC0), entrada y salida del modo inmersivo, menú flotante con la zona y el selector de idioma, arrastre en celular y computador, y una pantalla de diagnóstico.

**Tú pruebas:**
- [ ] Entras, miras alrededor y la imagen acompaña tu cabeza sin saltos.
- [ ] El menú se siente cómodo, no estorba y se deja usar al bajar la vista.
- [ ] El pellizco acierta siempre en el botón que miras.
- [ ] Comparas 4K y 8K y dices si notas la diferencia.
- [ ] Los colores se ven iguales dentro y fuera del modo inmersivo.
- [ ] Usas el recorrido diez minutos sin cierres ni molestias.

**Se decide:** resolución, posición del menú y tamaño de letra.

### Fase 2. Recorrido completo

**Incluye:** varias zonas de ejemplo, cambio de zona con precarga, menú con páginas, puntos, tarjetas y ambos idiomas. Los datos se escriben a mano, todavía sin administración.

**Tú pruebas:** recorres todas las zonas, abres productos y cambias de idioma dentro del modo inmersivo. Repites en celular y computador.

### Fase 3. Mono contra estéreo

**Incluye:** tu zona de Lumion en ambas versiones, un botón para alternar y puntos con distancia.

**Tú pruebas:** comparas con la lista de la sección 7 y miras si los puntos quedan pegados al producto.

**Se decide:** mono, estéreo o elección por zona. **Necesita** tus exportaciones de Lumion.

### Fase 4. VPS y administración de zonas

**Incluye:** instalación junto a n8n, clave, proyectos, subida y preparación de panoramas, orden de zonas y **copias de seguridad desde el primer día**.

**Tú pruebas:** creas un proyecto, subes tres zonas, las ordenas y las ves en el Vision Pro. Compruebas que n8n sigue igual.

**Necesita** acceso al VPS.

### Fase 5. Productos

**Incluye:** catálogo, botón "Agregar producto", editar, mover, eliminar, distancia en estéreo y papelera.

**Tú pruebas:** pones el mismo producto en dos zonas, cambias su referencia una vez y la ves corregida en ambas. Cancelas un punto y no queda rastro.

### Fase 6. Publicación

**Incluye:** galería pública, revisión de seguridad, prueba de restauración y una guía de uso corta para el equipo.

**Tú pruebas:** publicas el primer proyecto real, y alguien que no conoce el tour lo recorre sin ayuda.

## 11. Confirmado y supuesto

Consultado el 16 de diciembre de 2026. La versión más reciente de Safari es la 27.3, publicada el 14 de diciembre.

### Confirmado en la fuente original

| Dato | Fuente |
|---|---|
| WebXR inmersivo está disponible en visionOS desde Safari 18 (visionOS 2) | [Notas de Safari 18](https://developer.apple.com/documentation/safari-release-notes/safari-18-release-notes) |
| La web solo sabe a dónde mira la persona cuando pellizca, y el HTML no se ve dentro de la sesión | [WebKit, entrada natural](https://webkit.org/blog/15162/introducing-natural-input-for-webxr-in-apple-vision-pro/) |
| El código actual de WebKit limita las texturas a 16384 en chips de Apple recientes y a 8192 en el simulador | [Código de WebKit](https://github.com/WebKit/WebKit/blob/main/Source/ThirdParty/ANGLE/src/libANGLE/renderer/metal/DisplayMtl.mm) |
| El modo de aislamiento (Lockdown Mode) desactiva WebXR | [Preferencias de WebKit](https://github.com/WebKit/WebKit/blob/main/Source/WTF/Scripts/Preferences/UnifiedWebPreferences.yaml) |
| Apple recomienda no fijar contenido a la cabeza | [Guía de Apple](https://developer.apple.com/design/human-interface-guidelines/spatial-layout) |
| three.js separa ojo izquierdo y derecho con las capas 1 y 2 | [Código de three.js](https://github.com/mrdoob/three.js/blob/dev/src/renderers/webxr/WebXRManager.js) |
| Lumion exporta panoramas equirectangulares en JPG, y en estéreo genera un archivo por ojo | [Manual de Lumion](https://support.lumion.com/hc/en-us/articles/360003456434) |
| Desde Lumion 2026.1, con ray tracing no hay estéreo y el máximo es 4096 × 2048 | [Lumion, ray tracing](https://support.lumion.com/hc/en-us/articles/9441974043932) |
| Traefik corta por defecto las peticiones de más de 60 segundos | [Manual de Traefik](https://doc.traefik.io/traefik/reference/install-configuration/entrypoints/) |

### Con indicios, pero sin confirmar

| Dato | Qué se sabe | Cómo se confirma |
|---|---|---|
| Lumion llega a 8192 × 4096 sin ray tracing | El artículo oficial de ray tracing menciona ese tamaño como no disponible con él, pero no encontré la lista oficial sin ray tracing | En tu Lumion, al exportar |
| WebXR Layers en el Vision Pro | Las notas de Safari 27 lo mencionan, pero en el código público está apagado por defecto fuera de OpenXR, y [caniuse](https://caniuse.com/mdn-api_xrequirectlayer) indica que no hay soporte | Diagnóstico de la fase 1 |
| Colores lavados en panoramas WebXR | [Un desarrollador lo reportó](https://developer.apple.com/forums/thread/747588). Solo vi el extracto del buscador y no sé si sigue ocurriendo | Comparación en la fase 1 |
| 34 píxeles por grado del Vision Pro | Es una [estimación de iFixit](https://www.ifixit.com/News/90409/vision-pro-teardown-part-2-whats-the-display-resolution), no un dato de Apple. Un Vision Pro más reciente puede variar | Comparar 4K y 8K |

### Supuesto, hay que medirlo

- Cuánta memoria permite Safari a una página en el Vision Pro.
- La fluidez y el tiempo para abrir imágenes de 8K.
- Las medidas del menú, los puntos y las tarjetas.
- El peso de las imágenes con tus renders.
- La resolución máxima de panorama de tu versión de Lumion.
- Todo lo relativo al VPS: proxy, memoria, disco, Docker y copias.

## 12. Riesgos principales

| Riesgo | Señal | Plan |
|---|---|---|
| Memoria insuficiente en estéreo | Safari recarga la página o se cierra | Bajar resolución, luego KTX2, luego mono |
| El estéreo cansa o deforma la escala | Molestia en la prueba, muebles que parecen de juguete | Ajustar IPD y ajuste horizontal, o quedarse en mono |
| Luminarias de techo mal en estéreo | Se ven dobles al mirar arriba | Usar mono en esas zonas |
| Una versión nueva de visionOS cambia algo | Falla tras actualizar | Probar antes de una presentación y no actualizar el visor el mismo día |
| El VPS queda corto | Subidas lentas, n8n más lento | Preparar imágenes en el computador del equipo |
| Internet lento donde el cliente | Zonas en baja resolución | Abrir el tour antes y recorrerlo una vez para que quede descargado |

## 13. Preguntas para Juan

### Para empezar la fase 1

1. **¿Dónde publicamos la primera prueba, si el VPS aún no está listo?** El modo inmersivo exige HTTPS.
   *Recomendación:* un alojamiento gratuito temporal, como Cloudflare Pages, solo con el panorama libre. Así no dependes del VPS. Necesitaría que crees la cuenta.

2. **¿Qué versión de visionOS tiene tu Vision Pro, y qué modelo es?**
   *Recomendación:* actualizarlo a la 27.3 antes de probar. El mínimo es la 2.

3. **¿Apruebas el selector ES | EN como pastilla a la derecha del menú?**
   *Recomendación:* sí. Mantiene la lista solo con zonas y queda siempre a mano.

### Para la fase 3

4. **¿Qué versión de Lumion usan, y qué resoluciones les ofrece al exportar un panorama?**
   *Recomendación:* envíame una captura de la pantalla de exportación.

5. **¿Puedes exportar la misma zona en mono y estéreo, sin mover la cámara?**
   *Recomendación:* una sala con productos cerca y lejos y una luminaria de techo. Sin ray tracing, proyección equirectangular, JPG, la mayor resolución, cámara a 1,6 m y ningún objeto a menos de 1 m. Anota cuánto tarda cada una y envíame los archivos originales, sin editar.

### Para la fase 4

6. **¿Quién administra el VPS y cómo obtenemos acceso?**
   *Recomendación:* un usuario propio para este trabajo, con llave y no con contraseña, que se pueda retirar después. No envíes claves por chat.

7. **¿Qué hay en el VPS?** Proxy, memoria, disco libre, si n8n corre en Docker y si tiene copias.
   *Recomendación:* no lo averigües a mano. Con el acceso hago el inventario sin modificar nada y te muestro el resultado antes de instalar.

8. **¿El subdominio definitivo es `tour.schallerdesignlab.io`, y quién maneja el DNS?**
   *Recomendación:* sí, es corto y claro. Solo hace falta crear un registro.

9. **¿Dónde guardamos las copias externas?**
   *Recomendación:* un almacenamiento que ya pague la empresa, como Google Drive, si tiene espacio. Si no, uno dedicado de bajo costo.

10. **¿Cuántos proyectos y zonas esperas este año?**
    *Recomendación:* dame un número aproximado. Diseño para 10 proyectos de 30 zonas, entre 20 y 50 GB en estéreo 8K. Si son más, probablemente haya que ampliar disco.

### Para las fases 5 y 6

11. **¿El catálogo de productos se comparte entre todos los proyectos?**
    *Recomendación:* sí. Cargas cada producto una vez. La consecuencia es que una corrección se refleja en todos los proyectos.

12. **¿La tarjeta lleva algo más que foto, nombre y referencia?**
    *Recomendación:* solo marca y una frase corta, ambas opcionales. Sin precios, porque el sitio es público y cambian.

13. **¿Los clientes autorizan mostrar sus proyectos, y quieres que aparezcan en Google?**
    *Recomendación:* autorización por escrito y nombres que no identifiquen al dueño ni la dirección. Al principio, fuera de Google, y abrirlo cuando haya varios proyectos listos.

14. **¿Quién tendrá la clave y quién la cambia cuando alguien se va?**
    *Recomendación:* una persona responsable, y la clave en un gestor de contraseñas compartido.
