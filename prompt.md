# El prompt

Cópialo completo, cambia lo que está entre `[corchetes]` y pégalo en Claude Code, abierto en una carpeta vacía.

**Necesitas:** [Node.js](https://nodejs.org) 20 o superior, Google Chrome, [ffmpeg](https://ffmpeg.org/download.html) y tu logo en PNG con fondo transparente. Si te falta algún programa, el prompt le pide a la IA que te ayude a instalarlo. **Sale:** un storyboard, tres variantes para escoger y, con tu aprobación, un video MP4 vertical.

```text
Haz un video vertical en dos mitades. La primera es un televisor viejo: una ráfaga de fotos muestra cómo todo pasó de lo antiguo a lo moderno, menos la forma en que trabaja mi cliente, que sigue ahogado en los mismos mensajes y la misma hoja. El televisor se apaga. La segunda enciende limpia y muestra mi solución funcionando, paso a paso, con un mismo cliente. Cierra con mi logo en metal y mis cuentas.

MIS DATOS
- Marca: [nombre]. Logo: [logo.png con fondo transparente]. Colores: [los míos, o los de aquí]
- Qué hago, en una frase: [ponemos a la IA a contestar, agendar y dar seguimiento]
- A quién le hablo: [dueños de negocios que atienden por mensajes]
- Cuatro cosas que cambiaron: [La luz, Los mapas, El dinero, La música]
- Lo que mi cliente repite todos los días: [el mismo mensaje] y [la misma hoja]
- El mensaje repetido: [¿Tienen cita esta semana?]. Las notas de la hoja: [Llamar, No responde, Insistir]
- Los tres pasos de mi solución, un verbo cada uno: [Contesta, Agenda, Da seguimiento]
- Cliente de ejemplo, inventado: [Emma Clark]
- Qué hace la persona al final: [seguirme, o comentar una palabra]. Cuenta principal: [@micuenta]. Otras, si hay: [@otra]
- Frase de cierre: [Empieza hoy.]
- Voz: [no / la grabo yo]. Efectos: [no / sí]
- Duración: [25 segundos]. 1080x1920, 30 cuadros por segundo.
La solución tiene que hacer eso de verdad. Si un paso todavía no existe, avísame y lo cambiamos.

ANTES DE EMPEZAR
- Revisa si tengo Node.js 20 o superior, Google Chrome o Chromium, y ffmpeg con libx264. Si falta algo, muéstrame una sola lista: qué es, para qué sirve, cuánto pesa y si cuesta. Instálalo solo cuando te diga que sí (winget en Windows, Homebrew en Mac, el gestor de paquetes en Linux).
- Con mi permiso, instala en esta carpeta puppeteer-core y three y guarda en fuentes/ las letras en woff2, con licencia abierta. El video no debe depender de internet.
- Todo tiene que correr igual en Windows, Mac y Linux: arma las rutas con path.join y busca Chrome donde lo pone cada sistema.
- Si falta un dato de MIS DATOS, pregúntamelo en un solo mensaje. No inventes cifras, clientes, testimonios, funciones ni resultados. Lo que sea de ejemplo, dímelo.

LAS FOTOS
- Unas 25: nueve para la ráfaga y cuatro por cada palabra, en orden de antiguo a moderno. Para la luz: fuego, vela, bombillo, ciudad de noche. Para los mapas: grabado de un navegante, lupa sobre un mapa, globo, navegador del carro. Para el dinero: billetes, tarjeta, moneda digital, pago con el celular. Para la música: pintura de músicos, piano, tocadiscos, concierto.
- Usa las mías o, con mi permiso, bájalas de dominio público o CC0: colecciones abiertas de museos y Wikimedia Commons. Lee la licencia en la página de cada foto y anota en fuentes.txt archivo, autor, página y licencia. Una sin licencia clara no entra.
- De 1080x1920 para arriba después del recorte, con un solo motivo grande que se entienda en un cuarto de segundo. Sin logos, letreros ni caras de gente que no dio permiso. Guarda para cada una el punto que debe quedar al centro.
- Unifícalas: contraste parecido, color un poco apagado y negros que tiren a cálido. Deben parecer de la misma cinta.

LAS ESCENAS
1. 0,0-2,2 · RÁFAGA. «Todo a tu alrededor / cambió.» La frase ya está puesta en el primer cuadro; «cambió.», en amarillo, entra al segundo 1. Las nueve fotos pasan hacia arriba, como en un carrete.
2. 2,2-6,2 · CUATRO PALABRAS, 1 s cada una, enormes y fijas en el centro, con sus cuatro fotos cambiando detrás en corte seco. La palabra se lee entera desde el primer cuadro del corte.
3. 6,2-7,8 · EL OJO. Un ojo muy de cerca, con mis mensajes y mi hoja reflejados en la pupila. «Pero tú sigues / trabajando». En los últimos 0,26 s la cámara se mete en el reflejo.
4. 7,8-10,6 · MENSAJES. «así:» y luego «Los mismos / mensajes». El mismo mensaje llega 19 veces, de gente distinta, y se amontona.
5. 10,6-13,6 · LA HOJA. Tapa los mensajes y se llena sola. «Las mismas / hojas» y luego «Todos / los días». En los últimos 0,3 s se apaga el televisor.
6. 13,6-15,2 · ENCIENDE. Fondo limpio con el montón de mensajes todavía ahí. «Que lo haga / la IA.» Una ficha blanca con mi símbolo se los traga.
7. 15,2-16,8 · PASO 1. «Contesta». El chat de mi cliente de ejemplo recibe respuesta.
8. 16,8-18,2 · PASO 2. «Agenda». La cita cae en el calendario, con el mismo nombre y la misma hora que se habló en el chat.
9. 18,2-19,8 · PASO 3. «Da seguimiento». Un rótulo dice «2 semanas después»; se le escribe a la misma persona y contesta que sí.
10. 19,8-22,0 · LOGO. «Esto hacemos en» y las tres pantallas se funden en mi logo de metal, con el nombre debajo.
11. 22,0-25,5 · CIERRE. Completo antes de los 23,0 s y quieto hasta el final.
El nuestro dura 20,9 s, con palabras que pasan en menos de un segundo porque la voz las dice. Mudo cuesta leerlo; por eso aquí hay más aire. Si hay voz, mandan sus tiempos.

EL TEXTO
- Archivo en su ancho expandido, peso 640, letras apretadas (-0,024 del tamaño). Dos líneas como mucho, centradas. Ninguna pasa de 800 px de ancho: si no cabe, baja el tamaño. Palabra suelta hasta 300 px; frases, de 120 a 230.
- Primera mitad: crema #FFF6DF y, en lo que importa, amarillo #FFC44D. Segunda mitad: blanco. Cierre: tinta #0B1524.
- Entra en 0,16 s: aparece, baja de 1,22 a 1 de tamaño y sube 40 px, frenando. Sale en 0,1 s hacia arriba.
- En las escenas 1 a 3 va al centro, cerca de y = 880 (en el ojo, debajo, en 1130). Desde la 4 va arriba, entre 290 y 540, y las pantallas debajo, desde 590. Nunca se tocan.
- Sobre las fotos, dos ayudas que no se negocian: una mancha oscura ovalada y muy suave detrás de la frase, al 55 %, y sombra negra al 85 % en la letra. Sin ellas, la mitad de las fotos se come el texto.

EL TELEVISOR VIEJO (escenas 1 a 5, nunca después)
- Líneas horizontales finas, unas 620 en el alto, que oscurecen hasta 10 %. Grano del 5 % que cambia en cada cuadro. Negros levantados, un poco violetas. Esquinas oscuras.
- Una franja de luz tenue, de unos 30 px, baja por la pantalla cada 2,5 s. Es lo único que puede pasar sobre el texto.
- Rojo y azul corridos 1 px en calma. En cada corte saltan a 9 px, y a 18 cuando cambia la palabra, y vuelven en 0,1 s.
- Destello crema: 38 % al cambiar de palabra, 12 % en las demás fotos. Nunca a pantalla llena: cansa y puede hacer daño a quien es sensible a la luz.
- APAGADO, 0,3 s: la imagen se aplasta hasta ser una raya brillante a la mitad de ese tiempo; la raya se encoge hacia el centro y desaparece. Sigue un instante negro. Es el golpe más importante del video: no lo adornes.
- ENCENDIDO, 0,24 s: lo mismo al revés, con destello celeste. Desde ahí, ni líneas, ni grano, ni colores corridos. Ese contraste cuenta la historia.

CÓMO SE MUEVE CADA ESCENA
- RÁFAGA. Cada foto dura 0,22 s: quieta el 42 % y el resto subiendo, suave al arrancar y al frenar, con hasta 28 copias promediadas en 0,018 s. La primera abre de golpe, de 1,40 a 1,05 de tamaño en 0,22 s. El video no puede empezar quieto.
- PALABRAS. Cada foto entra 16 % más grande y se asienta en 0,14 s; después sigue creciendo un 4 %.
- OJO. Se acerca despacio, 10 %, y al final se multiplica por 9 en 0,26 s, acelerando, hacia la pupila. Las pantallas del reflejo se curvan con el ojo y van tenues.
- MENSAJES. Tarjetas blancas de 860 x 206 con círculo de iniciales, nombre a 58 px y mensaje a 56. Las cuatro primeras caen ordenadas, una cada 0,2 s, para que se lean. Las otras quince, cada vez más seguidas (de 0,16 a 0,04 s), torcidas hasta 12 grados y unas sobre otras. Cada una llega en 0,17 s desde abajo y desde cerca de la cámara. El fondo es una foto muy borrosa en marrón oscuro.
- HOJA. De 900 x 850, encabezado verde #17703F con «Clientes» y un reloj grande. Sube en 0,26 s. Se escribe sola, letra por letra, con una celda marcada: la primera fila tarda 0,25 s y las últimas 0,075. El reloj corre de las 9 de la mañana a casi la medianoche, la pestaña pasa de lunes a viernes y el fondo se oscurece. Es una hoja inventada, sin parecerse a una marca.
- LA FICHA. De 400 x 400, blanca, esquinas de 96, con canto. Salta con un solo rebote en 0,3 s. Los mensajes se van hacia ella del último al primero, acelerando, girando y encogiendo, en 0,8 s. Da dos latidos y queda sola.
- LOS PASOS. Tres pantallas de 860 x 900 en una columna, separadas 1580 px. La cámara baja de una a otra en 0,28 s. Mientras se ven, giran muy despacio, de -10 a 9 grados, y lo de adentro flota delante. En el chat: pregunta, tres puntos a los 0,16 s, respuesta a los 0,36 con una insignia «IA», y «¡Perfecto!» a los 0,82. En el calendario: la cita cae desde arriba a la derecha en 0,3 s, acelera, golpea su casilla con un rebote mínimo, y a los 0,56 sale «Confirmada» en verde #0C7F45. En el seguimiento: rótulo, mensaje con insignia a los 0,18 y respuesta a los 0,72.
- Textos dentro de las pantallas: de 58 a 78 px. La orilla de una tarjeta puede salirse de la zona segura; su texto, no.
- FONDO LIMPIO: degradado de #0A3FC4 a #0F6BFF con tres luces grandes, celeste, violeta y azul, que se mueven muy despacio. Oscurece el tercio de arriba para que el título blanco contraste.
- LOGO. La cámara retrocede, las tres pantallas se juntan en abanico en 0,3 s y se encogen girando hacia el centro. De ahí mismo salen las piezas de mi logo, de 3 a 6, desde fuera de cuadro y desde cerca, una detrás de otra, y encajan en 0,7 s frenando, sin rebote. Mientras tanto el conjunto gira de -43 a 19 grados. El nombre aparece letra por letra, una cada 0,022 s.
- EL METAL. Saca la silueta del PNG y dale 0,3 de grosor. Infla la cara: calcula la distancia al borde, conviértela en una curva y de ahí saca las normales, para que el canto se redondee. Color #E9EBF2, metal 1, aspereza 0,13. Lo que lo hace metal es lo que refleja: un estudio con una luz blanca enorme arriba, dos tiras blancas a los lados, una franja azul abajo y el resto oscuro. Sin ese entorno sale gris plano.
- CIERRE. Un círculo #F6F6F4 crece desde el centro en 0,2 s. El logo, ya plano en su ficha, sube a y = 440. Debajo: «Síguenos» a 160 px, mi cuenta en blanco a 78 px dentro de una píldora azul de 800 x 156, las otras cuentas a 64 px y la frase de cierre a 110. Uno cada 0,1 s, y todo quieto.

SONIDO (solo si lo pido)
VOZ. La grabo yo, seguida y sin pausa al comienzo, en tono tranquilo y seguro, sin risas ni voz de locutor. Transcríbela con el segundo de cada palabra, dame el texto para corregirlo y mueve las escenas para que cada palabra se vea cuando se oye. No clones ni inventes una voz sin preguntarme.
EFECTOS. Lo que funcionó y lo que no:
- Solo grabaciones reales, CC0 o con licencia que permita uso comercial, anotadas en fuentes.txt. Nada de sonidos fabricados con osciladores. Los primeros que hicimos eran así, con campanas, y sonaban a platillo barato: hubo que botarlos.
- Pocos: unos 25 en todo el video. Una serie (las fotos, los mensajes, las teclas) cuenta como uno. Si dos cosas pasan juntas, suena la que importa.
- Golpes secos y con cuerpo para lo grande: una maleta que se cierra en «cambió.», la puerta de un carro al encender y en la última pieza del logo, una caja sobre alfombra en la frase de cierre.
- Encajes para lo que calza: un pestillo, una palanca, un interruptor. La cita, «Confirmada» y las piezas del logo.
- Aire filtrado para lo que viaja: el acercamiento al ojo y los cambios de pantalla, grave, sin silbido. Goma o globo que se estira, muy bajo, cuando algo cambia de forma.
- Objetos para la primera mitad: naipes barajados en la ráfaga, un encendedor en la luz, una hoja pesada en los mapas, un fajo de billetes en el dinero, la aguja del tocadiscos en la música; libros y revistas que caen en los mensajes, teclado mecánico en la hoja.
- El apagado: un interruptor y un aire que se desploma. Después, una décima de silencio total. Ese hueco hace grande al encendido.
- Prohibido: campanas, platillos, brillos, tintineos, timbres de notificación y subidas de tráiler.
- El contacto del sonido cae en el cuadro exacto del contacto en pantalla: busca el ataque en la grabación y alinéalo; no uses el comienzo del archivo. En una serie, alterna de 3 a 8 tomas y varía un poco velocidad y volumen, para que no suene a máquina.
- Mezcla: corta por debajo de 110 Hz, salvo en los golpes grandes (desde 35 o 50), y por encima de 4 o 5 kHz en casi todo. Los golpes grandes van de 3 a 6 dB por encima del resto. Una misma sala corta y oscura, de un cuarto de segundo, los junta. Con voz encima, baja los efectos 4,5 dB. Total: -14 LUFS y picos por debajo de -2 dB.
- Dame dos mezclas para comparar, y no cambies ni un cuadro de la imagen al ponerlas.

QUE SE LEA, POR ENCIMA DE CUALQUIER EFECTO
- Tamaños mínimos en 1080 de ancho: frase 72 px, palabra suelta 150 px, texto de apoyo 56 px, llamada final 66 px; peso 600 o más.
- Contraste mínimo con el fondo, medido en el peor cuadro: 4,5:1 en frases grandes y 7:1 en texto de apoyo.
- Cada frase queda entera y quieta 0,3 s por palabra, y nunca menos de 1 s. Mídelo con código, desde que termina de entrar hasta que empieza a salir. La escena se puede mover; la frase, no.
- En vertical, todo lo importante va entre los 270 y los 1440 px de alto y entre los 64 y los 940 px de ancho: el resto lo tapan los botones de la aplicación. Nada cruza por encima de un texto mientras se lee, salvo la franja tenue del televisor.
- Deja aire alrededor de cada letra en máscaras y recortes: las tildes, la ñ, la «g» y el «¿» son lo primero que se corta.
- El cierre queda completo y quieto al menos 2,5 s: logo, qué hacer y mi cuenta.

CÓMO SE DIBUJA
- Una página con un solo lienzo <canvas> del tamaño final y una función dibuja(t) que pinta el segundo t completo, sin depender del cuadro anterior. El mismo t da siempre la misma imagen, en cualquier orden.
- Prohibido Math.random, Date, setTimeout y las animaciones de CSS. Para el azar, una función con semilla.
- Tres archivos: datos.js (textos, colores, logo y tiempos), efectos.js (piezas que se repiten) y escenas.js. Cambiar una frase no debe tocar el dibujo.
- Espera a que carguen letras e imágenes antes del primer cuadro. Lo que no cambia se dibuja una vez y se reutiliza.
- Orden de cada cuadro: fondo en 2D, tarjetas y logo en 3D con three.js, texto en 2D y, al final, el televisor como un sombreador que recibe todo junto. Cámara de 30 grados y 100 px por unidad: así una tarjeta de 860 px mide 8,6.
- Las pantallas son losas con canto de verdad (24 a 56 px de grosor), esquinas redondas y sombra suave detrás. Dibuja su cara a 1,5 veces el tamaño para que el texto quede nítido, con material sin luces: el blanco sale blanco.
- Desenfoque de movimiento: dibuja la escena varias veces dentro de medio cuadro y promedia. 5 veces en calma, 14 cuando algo entra, 22 en los giros y en el armado del logo. El texto grande no se desenfoca.
- Si el ojo sale de un video, ffmpeg lo pasa antes a JPG, 30 por segundo. Adelantar un <video> no siempre cae en el cuadro exacto.

CÓMO SE EXPORTA
- Un servidor local de Node en 127.0.0.1 y puppeteer-core abren Chrome sin ventana. No captures la pantalla: es lo más lento.
- La página pide dibuja(i/30) y codifica cada cuadro ahí mismo con VideoEncoder (WebCodecs): avc1.640029, 40 Mb/s variables, por procesador, formato annexb y un cuadro clave al empezar cada parte. Espera cuando haya más de 2 cuadros en cola y manda los trozos a Node en orden, con fetch.
- Trabaja por partes de 60 cuadros, cada una en su archivo. Si Chrome se cierra, ábrelo y sigue en la parte que falta.
- ffmpeg une las partes en orden (con -r 30 antes de la entrada, porque el H.264 suelto no trae tiempos) y deja el MP4: H.264 yuv420p, -crf 18, etiquetas bt709, 30 cuadros por segundo, faststart, sin más audio que el que haya pedido.
- Compara un cuadro del MP4 con el mismo cuadro del lienzo. Si un color plano cambia más de 3 niveles de 255, o si Chrome no trae H.264, manda cada cuadro como PNG a ffmpeg con scale=out_color_matrix=bt709:out_range=tv.

TRES PASOS, SIN SALTAR NINGUNO
Primero escribe en una frase el propósito: quién mira, qué se lleva y qué hace después. Una escena que no le sirva a esa frase, sobra.
1. STORYBOARD. Dibuja con el mismo código del video un cuadro final por escena, a tamaño real, y júntalos en una hoja con el segundo, el texto y qué pasa. Muéstramela y detente hasta que la apruebe.
2. VARIANTES. Con el storyboard aprobado, dibuja las escenas 2, 5, 8 y 11 en tres versiones que se distingan de verdad: A, el televisor viejo con crema y amarillo y la solución en azul, como aquí; B y C, con otra época para la primera mitad (cine mudo, cinta de video, papel impreso), otra letra y mis colores en la segunda. Ponlas lado a lado, con letra (A, B, C…). Puedes recomendar una; elijo yo, o te pido combinar.
3. VIDEO. Solo con el storyboard y la variante aprobados. Antes del final, saca un borrador a la mitad del tamaño para revisar el movimiento. Cada versión lleva número nuevo (video_v1.mp4, video_v2.mp4); nunca reemplaces una anterior.
El video va mudo. Pon sonido solo si te lo pido. Si pido voz o efectos, sigue la sección SONIDO. Si pido que aparezca una persona, déjala como avatar en una capa aparte, con sus tiempos, para cambiarla después por mi grabación.

ANTES DE MOSTRARME ALGO
Mira tus propias imágenes; no respondas de memoria. Con un solo «no», corrige y vuelve a mirar.
1. A 200 px de ancho, ¿leo todas las frases sin esfuerzo? ¿Ninguna está tapada, cortada o montada sobre otra?
2. ¿Cada frase cumple tamaño, contraste, tiempo y zona segura, medidos?
3. ¿Hay un color que manda y puedo señalar de dónde viene la luz? ¿Las sombras le hacen caso?
4. ¿Alguien que no conoce la marca entiende sin sonido qué es y qué hacer?
5. ¿Ningún cuadro parece plantilla, diapositiva o calcomanía?
Con el video hecho, además:
6. Saca 6 cuadros por segundo y míralos todos. Mira de a uno los 6 anteriores y los 6 posteriores a cada corte: busca saltos, bordes sin pintar y destellos que no pusiste.
7. Dibuja el mismo segundo dos veces, con otros en medio: deben salir idénticos.
8. Comprueba con ffprobe tamaño, duración, 30 cuadros por segundo y que no haya más audio que el que pedí.
9. ¿El primer cuadro ya se mueve y ya dice algo? ¿Alguien que nunca oyó de mi negocio puede decir qué hago después de ver los tres pasos? Si no, está mal contado, aunque se vea bonito.
10. ¿El nombre, el día y la hora coinciden entre el chat, el calendario y el seguimiento? ¿Cada foto tiene su línea en fuentes.txt?
Al entregar, dime qué revisaste y qué quedó sin resolver.

LÍMITES
Usa solo mis imágenes, las fotos con licencia anotada y lo que dibujes con código. Nada de generadores de video, plantillas, logos ni pantallas de otras empresas, ni cuadros de videos ajenos.
```
