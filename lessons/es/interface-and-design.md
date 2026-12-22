# Interfaz y diseño

Lo que aplica cuando una persona va a ver o usar lo que haces: pantallas, componentes, estilos, páginas.

### 10. Los módulos gemelos se cambian juntos

`from: cbdd1d55` · `by: ai`

**La idea.** Si tu producto tiene dos versiones de la misma pantalla, para dos tipos de usuario, dos regiones o dos productos, una mejora en una es una mejora pendiente en la otra.

**Ejemplo.** La versión de escritorio ganó un filtro por fecha. La de celular, que la gente ve como «la misma pantalla», siguió sin él durante un mes.

**Otro ejemplo.** En un curso web, tres cosas cabían en el celular y fallaron ahí. Una vista previa reducida de un documento cabía al ancho con texto de 3 px. Un ejercicio de arrastrar y soltar apilaba seis casillas destino en una sola columna, de tres pantallas de alto, así que el destino quedaba fuera de la pantalla durante el arrastre. Una etiqueta de un gráfico de barras dibujado cabía en escritorio, pero en celular se partía y chocaba con la siguiente.

**Pregunta detectora.** ¿Esto que toco tiene un gemelo que el usuario ve como «el mismo módulo»?

**Señal de alarma.** «En el otro no me lo pidieron» · «En el celular cabe, así que es lo mismo».

**Qué hacer.** No cierres el cambio hasta revisar el gemelo y decir «igual» o «no aplica porque…». Cuando el gemelo es la versión de celular, revísalo usándolo ahí: lee el texto a su tamaño real, termina cada arrastre o toque con su destino en pantalla todo el tiempo, y mira las etiquetas en el ancho más angosto. Para comparar cada propiedad, ver la 19; para mirarlo como lo ve el lector, ver la 41.

### 19. Una revisión de una sola dimensión no es una revisión

`from: 6343f717` · `by: ai`

**La idea.** «Ya están iguales» exige haber comparado todas las propiedades que se ven, no solo una.

**Ejemplo.** Se homologó el diseño de dos pantallas en cuatro rondas: primero el tamaño, luego la tipografía, luego los colores, luego el color de los rótulos. Cada entrega decía «ya quedó».

**Otro ejemplo.** Las ilustraciones de un material se revisaban por contenido y por tamaño, pero no por contraste: dos colores de texto quedaron por debajo del mínimo legible en cuatro imágenes.

**Pregunta detectora.** ¿Comparé una propiedad o todas las que el usuario ve?

**Señal de alarma.** «Ya coincide el tamaño, entonces el diseño es el mismo».

**Qué hacer.** Enumera todas las diferencias antes de corregir la primera. Y en tus registros, el verbo te delata: «queda», «pasa a» son intención; «dice», «muestra» son medición. Las pruebas y las capturas de defectos también son una sola propiedad: usar la pieza como la usa su usuario es la lección 95.

### 31. Nada técnico en pantalla si no cambia una decisión

`from: 60f4261e` · `by: author`

**La idea.** Cada elemento de una pantalla de negocio debe ayudar a decidir algo. Lo que sirve para auditar va en el código; lo que sirve para decidir va en la pantalla, en lenguaje de negocio.

**Ejemplo.** Una pantalla de ventas mostraba en la primera fila el identificador interno de cada pedido y la hora del último cálculo. Nadie decidía nada con eso, y ocupaba el lugar del dato que sí importaba.

**Pregunta detectora.** ¿Esto cambia alguna decisión de quien usa la pantalla? Si no, ¿por qué está aquí?

**Señal de alarma.** «Por si alguien lo necesita».

**Qué hacer.** Antes de agregar algo a la pantalla, escribe qué decisión cambia. Si no cambia ninguna, va al registro técnico o al código, no a la pantalla.

### 32. Lo que funciona y no se ve se reporta como roto

`from: 39c9c528` · `by: ai`

**La idea.** Si un botón cambia algo fuera de la vista, para el usuario funcionar y no funcionar se ven igual.

**Ejemplo.** Un filtro sí filtraba una tabla, pero la tabla estaba dos pantallas más abajo. Lo reportaron como «no hace nada».

**Variante.** Ocultar un contenedor oculta todo lo que vive dentro, incluso lo que no tenía que ver con él. Por ejemplo, un enlace útil que vivía dentro de un control retirado.

**Otro ejemplo.** Un formulario de registro de cinco preguntas, enviado vacío, movía el foco al primer campo, pero su mensaje quedaba debajo del botón de enviar, unos 900 px más abajo: en un celular, la persona veía el foco saltar y nada más. Las pruebas de accesibilidad pasaban; una revisión con capturas de celular lo encontró.

**Pregunta detectora.** Justo después de usar el control, sin moverse de donde está, ¿el usuario ve qué cambió? ¿También en el celular?

**Señal de alarma.** «Sí funciona, nada más no se ve». · «El foco sí va al campo y el lector de pantalla lee el error».

**Qué hacer.** Todo control dice qué cambió y lleva al usuario hasta ahí. Y antes de ocultar algo, revisa qué otros elementos viven dentro. El error de un formulario va justo debajo de su campo, ligado a él (`aria-describedby`, con `aria-invalid` marcando el campo), no junto al botón; revísalo en una captura de celular (ver la lección 45 y la WEB-4).

### 33. El glifo no es el texto

`from: ba84572f` · `by: author`

**La idea.** En letra pequeña, «÷» y «+», «l» y «1», «O» y «0» se confunden. Si dos personas leen lo mismo mal, no están distraídas: es el tamaño de la letra.

**Ejemplo.** Dos personas distintas leyeron «98 ÷ 441» como «98 + 441» en una tarjeta con letra pequeña, y las dos reportaron que la cuenta estaba mal.

**Otro ejemplo.** La fuente de código de un material unía `>=` en un solo símbolo, ⩾. Quien aprende copia lo que ve, y ese símbolo no existe en el teclado ni en el lenguaje.

**Pregunta detectora.** En el tamaño y la fuente en que se va a leer, ¿este símbolo se puede confundir con otro, o se ve como algo que no se puede escribir?

**Señal de alarma.** «En mi pantalla se ve bien».

**Qué hacer.** Cuando un símbolo se confunde, cámbialo por una palabra: «98 sobre 441» en lugar de «98 ÷ 441».

### 41. Comprueba en el formato que lee la gente

`from: 2ea94f41` · `by: ai`

**La idea.** Buscar una palabra en el texto no prueba que se vea. El texto puede estar en otro lugar del documento mientras el formato que lo debía mostrar sale vacío.

**Ejemplo.** Tres pasos numerados salían como viñetas vacías. La revisión automática los daba por buenos porque esas palabras aparecían en otra parte del documento.

**Otro ejemplo.** Se agregó un aviso de «hay más columnas a la derecha» y se dio por hecho porque el código estaba ahí. Nunca aparecía: un estilo general de las tablas le quitaba la condición que lo encendía. Lo vio otra persona en una captura.

**Un ejemplo más.** Una opción de respuesta decía en el archivo «Total: {2 * 78}». Al dibujar la página, el sistema calculó lo que iba entre llaves y mostró «Total: 156»: dos opciones idénticas. Solo lo vio quien miró la pantalla.

**Variante.** Las capturas que juzga un revisor pueden mostrar una pantalla a la que nadie llega. La herramienta de capturas de un curso contestaba cada ejercicio de código con una línea de relleno solo para avanzar, así que la captura de «después» mostraba esa línea y el aviso «no es el resultado esperado»: los revisores nunca vieron lo que ve un estudiante que acierta. En escritorio, además, las capturas incluían la cabecera y el menú lateral, y la lección quedaba como una franja ilegible. Al capturar para revisar, contesta cada paso como lo haría quien acierta, y captura solo la parte que se revisa.

**Pregunta detectora.** ¿Vi el elemento exacto tal como lo ve el lector, o solo encontré la palabra (o el código) en la fuente?

**Señal de alarma.** «La palabra está en el archivo» · «es un arreglo de una línea».

**Qué hacer.** Verifica el elemento exacto, como «estos tres pasos, como viñetas», y mira al menos una vez la página tal como la verá el lector. Un arreglo chico se mira igual: es donde menos se espera que otra regla lo anule. Y la primera vez que usas un recurso nuevo en la página (un bloque de código, un encabezado fijo), míralo también en el celular, antes de que pase a un segundo lugar (ver la lección 93).

### 45. El camino del error también lo recorre alguien

`from: 93409a9c` · `by: author`

**La idea.** Si solo pruebas lo que pasa cuando todo sale bien, quien se equivoca encuentra el hueco. Y al aprender, equivocarse es lo más común.

**Ejemplo.** Una celda de consulta contaba un intento solo cuando la consulta corría. Con un error de escritura, el botón para avanzar nunca se activaba y la persona se quedaba atorada. Las pruebas pasaban, porque siempre corrían la consulta de partida, que no tenía errores.

**Pregunta detectora.** Si el usuario hace mal lo más probable (un error de escritura, una respuesta vacía, dos clics), ¿qué ve, y puede seguir?

**Señal de alarma.** «Con la respuesta correcta funciona».

**Qué hacer.** Por cada control, prueba tres caminos: el bueno, el del error más común y el vacío. Los tres dicen qué pasó y dejan seguir.

### 46. Lo que corre en cada petición no puede crecer con el contenido

`from: b7ad7ec2` · `by: author`

**La idea.** Algo que se hace en cada página, como leer todo el contenido o recalcular un índice, cuesta poco con diez páginas y mucho con cien. Crece de a poco y nadie lo nota, hasta que algo empieza a fallar «de vez en cuando».

**Ejemplo.** Cada página de un sitio leía y analizaba todo el contenido para armar el temario. Sola, una página tardaba 0.4 s. Pero la barra lateral pedía unas 40 a la vez, y juntas tardaban 16 s. Meses después, las pruebas empezaron a fallar al cambiar de página, y la falla parecía de la prueba.

**Pregunta detectora.** ¿Esto que corre en cada petición recorre todo el contenido? ¿Cuánto tarda hoy, cuánto con el doble y cuánto con muchas peticiones a la vez?

**Señal de alarma.** «En local carga rápido» · «es una falla intermitente».

**Qué hacer.** Mide en el servidor compilado y como lo usa la gente, con todas sus peticiones juntas, no una página sola. Guarda lo que no cambia mientras corre el servidor, y deja una prueba que lo mida con el caso que de verdad lo hacía lento.

### 49. Una regla general no debe ganarle en silencio a las particulares

`from: 36aff09b` · `by: ai`

**La idea.** Una regla que aplica a todo (un estilo global, un valor por defecto) puede pisar lo que cada pieza decidió para sí, sin que nada avise. También falla al revés: un estilo puesto en una caja no llega a las piezas de dentro que ya tienen el suyo, y los botones, campos y selectores toman la tipografía del navegador.

**Ejemplo.** El estilo del foco del teclado, escrito para todo el sitio, traía su propio redondeo de borde. Como quedaba por encima de los estilos de cada componente, un botón en forma de píldora cambiaba de forma al enfocarlo con el teclado. Nadie lo notó, porque con el ratón el foco no aparece.

**Otro ejemplo.** Un sitio de aprendizaje tenía `noindex` en su diseño raíz, puesto cuando solo corría en local. Cuando su página de registro y su página principal salieron en línea, ambas heredaron la marca y no podían aparecer en los resultados de búsqueda hasta que alguien pidiera trabajar en la búsqueda.

**Un ejemplo más.** Un juego de navegador usaba una fuente de píxeles con casi nada de espacio entre palabras, así que su cuadro de diálogo recibió un `word-spacing` mayor. Las líneas de los personajes se leían bien; las opciones de respuesta, que eran botones, salían como «Whereareyoufrom?». Lo encontró el dueño jugando.

**Pregunta detectora.** ¿Esta regla general toca algo que cada pieza ya decide por su cuenta? Si chocan, ¿cuál gana? ¿O una pieza nueva hereda un valor por defecto elegido para un trabajo que no es el suyo? ¿Un estilo que pongo en una caja llega a cada tipo de hijo, también a los controles?

**Señal de alarma.** «Lo puse global para no repetirlo». · «La página está en producción, así que es visible». · «Lo puse en la caja, todo lo hereda».

**Qué hacer.** Que la regla general toque solo lo suyo (el contorno del foco, no la forma). Si debe ganar a propósito, escríbelo junto a ella. Y pruébala en la pieza más distinta, no solo en la común. Una página pública nueva declara su propio valor (`index, follow`) y se revisa en el HTML y en las cabeceras que sirve el sitio en línea (ver las lecciones 7 y 18). Un estilo de texto pensado para los controles dentro de una caja se pone en ellos, o se pasa con `font: inherit` y `word-spacing: inherit`; revísalo en una captura de cada tipo de hijo (el texto, cada opción, cada campo).

### 57. Una tecla llega distinta en cada sistema

`from: 13762f96` · `by: ai`

**La idea.** Lo que un programa recibe de una tecla depende del sistema y de la distribución del teclado. En Windows, AltGr llega como Ctrl y Alt juntos; en un Mac, muchos símbolos se escriben con Opción; la misma posición de tecla escribe otro símbolo en otra distribución. El código que filtra teclas por sus modificadores, probado solo con la tecla que envía la prueba, rechaza a quien lo hizo bien.

**Ejemplo.** Un ejercicio web pedía a quien aprendía escribir símbolos uno por uno, e ignoraba toda tecla que llegara con Ctrl, para que los atajos no contaran. En un teclado con distribución española en Windows, la @ se escribe con AltGr, que llega como Ctrl y Alt: nadie con esa configuración podía terminar. La prueba envió @ sin modificador y pasó. Lo encontró un revisor leyendo el código.

**Pregunta detectora.** ¿Probé esta tecla como llega en Windows, en un Mac y en otra distribución, con sus modificadores, o solo como la envía la prueba?

**Señal de alarma.** «En la prueba pasa».

**Qué hacer.** Antes de filtrar una tecla por sus modificadores, lista cómo llega en cada sistema (AltGr: Ctrl y Alt en Windows, que `getModifierState("AltGraph")` distingue; Opción: `altKey`; Comando: `metaKey`), o acepta la tecla cuando `event.key` es el carácter esperado, venga con lo que venga. Escribe la prueba con el evento que envía cada sistema, no con el carácter suelto (ver la lección 13). Lo que no se puede simular (un atajo que el sistema se reserva para sí) tiene otra vía en la misma pantalla, y una persona lo prueba en una máquina real.

### 59. Un evento de algo ya reemplazado no debe actuar

`from: 7847058f` · `by: ai`

**La idea.** Cuando algo puede volver a iniciarse antes de que termine el anterior (un micrófono, una búsqueda, una conexión, un temporizador), el callback tardío del anterior llega mientras el nuevo está corriendo. Si no comprueba que sigue siendo el actual, actúa sobre el estado nuevo: reinicia, envía o sobrescribe.

**Ejemplo.** Un botón de dictado iniciaba un reconocedor de voz; en su evento de «terminó» enviaba el texto o, si la escucha seguía activa, lo reiniciaba. Entre «terminado» y ese evento había medio segundo con el botón ya de vuelta en «hablar». Un clic rápido inició un reconocedor nuevo, y el evento de fin del viejo vio «sigue escuchando» y se reinició. El micrófono quedó encendido mientras la voz sintetizada del otro lado respondía, y la transcribió como si la persona la hubiera dicho.

**Pregunta detectora.** Si esto se vuelve a iniciar antes de que termine el anterior, ¿el callback tardío del anterior puede actuar sobre el nuevo? ¿Qué impide que se vuelva a iniciar mientras el anterior todavía se está cerrando?

**Señal de alarma.** «Cuando termina, revisa la bandera y decide».

**Qué hacer.** Cada callback primero comprueba que su instancia sigue siendo la actual (`if (current !== me) return`), y el control queda deshabilitado (o `aria-disabled`, ver la lección WEB-4) mientras el anterior termina de cerrarse. Para probarlo, haz doble clic, o lanza dos búsquedas seguidas en las que la primera sea más lenta.

### 73. Una página que tiene que convencer se diseña a partir de lo que muestra

`from: a71c6a9e` · `by: ai`

**La idea.** Una página que tiene que convencer a alguien (registrarse, comprar, asistir) se arma con las imágenes y piezas que la gente ve; las palabras llegan con ellas. Si se escribe primero como texto y se decora después, se lee como un documento, no como una invitación.

**Ejemplo.** La página de registro para una clase en vivo gratuita salió correcta (accesible, honesta, ordenada), pero hecha de párrafos y una tarjeta con la fecha. La persona a cargo la sintió «muy sosa, sin imágenes». Rehecha a partir de lo que muestra (la única pieza que nadie más tiene en la primera pantalla, cada sección llevada por una imagen o una pieza pesada, unas 80 palabras por pantalla), se aprobó de inmediato.

**Pregunta detectora.** Si borro cada palabra de la página, ¿qué dice cada sección con lo que queda? ¿La primera pantalla muestra el resultado que promete, o solo lo describe?

**Señal de alarma.** «El contenido ya está; las imágenes las agregamos después».

**Qué hacer.** Antes del primer párrafo, haz una lista de lo que la página puede mostrar (fotos reales de la persona, el producto funcionando, datos inventados que cuadren, dibujados con código) y decide qué pieza lleva cada sección. Dibuja con código las imágenes de datos o de pantallas, para que cada número y cada rótulo en ellas sea real; las imágenes de personas son fotos reales. Después escribe el texto, lo mínimo que funcione.

### 77. Una gráfica animada no debe mentir a mitad de camino

`from: d65db198` · `by: ai`

**La idea.** Mientras una gráfica de barras crece, cada cuadro también se lee como gráfica. Si cada barra avanza con su propio reloj, a mitad de camino el orden y las proporciones no coinciden con los datos, y alguien puede leer la mentira antes de que termine.

**Ejemplo.** Las barras de salario por país crecían al hacer scroll, y cada una se movía según su propia posición en la pantalla. A mitad de la página, la barra de «nivel de entrada» se veía más larga que la de «todos los niveles», porque la de abajo iba más atrasada. Apareció en una captura a mitad de la animación, no en la final.

**Pregunta detectora.** ¿En la mitad de la animación, cada barra está en el mismo porcentaje de su tamaño final? ¿Medí un cuadro intermedio, o solo miré el final?

**Señal de alarma.** «Se ve bien cuando termina».

**Qué hacer.** Dale a todas las barras un solo reloj compartido: el mismo inicio y la misma duración, o una sola línea de tiempo para toda la lista en lugar de una por barra. Mide el ancho actual de cada barra dividido entre su ancho final en tres momentos (antes, a la mitad y al final): cada barra debe dar el mismo número en cada momento. Con movimiento reducido, muéstralas completas desde el principio.

### 80. El aspecto de un personaje no sale de la etiqueta de su grupo

`from: 247fa72e` · `by: ai`

**La idea.** Cuando el aspecto de una persona (tono de piel, pelo, rasgos, ropa) se dibuja o se elige a partir de su país o de su grupo, lo que sale es el rasgo que sugiere la etiqueta, no el que tienen las personas reales. Parece representación, pero impone un aspecto por defecto que la mayoría de ese grupo no tiene, y alguien de allí lo lee como un estereotipo.

**Ejemplo.** En un curso con personajes de varios países, el personaje de una región salió con la piel más oscura y el pelo rizado que sugería la etiqueta, aunque nadie lo pidió: solo por su lugar de origen. El dueño, que es de esa región, señaló que la mayoría de la gente de allí no se ve así. La regla que quedó: el aspecto se decide por personaje; un tono que es real en su país está bien, y lo que no está bien es un aspecto impuesto o falso, o un disfraz o símbolos del país.

**Pregunta detectora.** ¿Por qué este personaje se ve así: por quién es, o por la etiqueta de su grupo? Si cambiara su país, ¿cambiaría su dibujo? ¿Lleva algo cuya única función sea decir de dónde es?

**Señal de alarma.** «Así se ve la gente de allá» · «así se entiende de qué país es».

**Qué hacer.** Escribe la ficha de cada personaje (personalidad, edad, a qué se dedica) antes que su aspecto, y decide el aspecto a partir de la ficha, no del país. Revisa todo el reparto junto: debe haber variedad, y ningún grupo debe tener un solo aspecto. Que lo revise alguien distinto del autor, con esta pregunta en su rúbrica.

### 85. Lo que aparece al pasar el puntero tiene que irse cuando el puntero se va

`from: 1b955f77` · `by: ai`

**La idea.** Un aviso que aparece al entrar el puntero (una traducción, una burbuja de ayuda, un menú) y no tiene salida se queda en pantalla tapando lo demás. Para la persona, pasar el puntero es la petición; alejarse quiere decir «listo».

**Ejemplo.** En un juego con diálogos en inglés, al pasar el puntero sobre una palabra aparecía su traducción encima del cuadro de diálogo. Al alejarse el puntero, la traducción se quedaba, y el dueño pidió que se fuera sola. El código tenía la entrada (`pointerenter`) y no la salida (`pointerleave`).

**Pregunta detectora.** ¿Qué muestro al entrar el puntero, y qué lo oculta cuando el puntero sale? Y en un celular, donde no hay puntero, ¿qué lo muestra y qué lo oculta?

**Señal de alarma.** Un `onMouseEnter` o `onPointerEnter` sin su par de salida · «se quita cuando la persona sigue de largo».

**Qué hacer.** Escribe cada estado con su entrada y su salida juntas. Distingue lo que se pide a propósito (un botón, una tecla: se queda hasta pedir otra vez) de lo que aparece al pasar (se va al salir). En pantalla táctil, un segundo toque lo quita. Pruébalo: entra, sal, y comprueba que ya no está. Probar también el otro camino es la lección 45; un reinicio que limpia todas las copias es la lección 9.

### 89. Cada regla que rechaza dice su propio nombre

`from: 88493ceb` · `by: ai`

**La idea.** Cuando una respuesta puede fallar varias reglas y todas muestran el mismo mensaje, quien se equivocó no sabe qué cambiar. Prueba al azar, se frustra y se atasca, aunque haya entendido lo que se enseña.

**Ejemplo.** Un ejercicio pedía a quien aprende escribir una pregunta completa. Por dentro exigía signos de interrogación y al menos diez palabras, y las dos fallas decían lo mismo: «Escríbela como una oración completa, con sus cuatro partes». El dueño, al probarlo, no pudo pasarlo. La corrección: un mensaje por regla («empieza con ¿ y termina con ?», «usa al menos 10 palabras») y, desde el segundo intento, la forma de la respuesta sin la respuesta misma.

**Pregunta detectora.** ¿Cuántas condiciones puede romper esta respuesta? ¿Cada una tiene su propio mensaje que la nombra? ¿Y hay alguna regla que rechace y no esté en las instrucciones?

**Señal de alarma.** Un `if (a || b)` que rechaza con un solo texto, o una regla de validación que las instrucciones nunca mencionan.

**Qué hacer.** Separa las condiciones y dale a cada una un mensaje que diga cuál falló y qué hacer. Toda regla que rechaza también está escrita en las instrucciones. Pruébalo rompiendo cada regla por separado. Recorrer el camino del error es la lección 45; una pista que apunta a la causa, no a la respuesta, es la lección EDU-5.

### 90. El trabajo programado después del final de lo que lo contiene no ocurre, y nadie avisa

`from: eb2765bd` · `by: ai`

**La idea.** El trabajo programado para más tarde (una acción en una escena, un callback con retraso, una aserción que espera) vive dentro de algo que tiene un final: la escena, el proceso, la prueba. Si su momento cae después de ese final, porque lo que lo contiene se acortó o porque el momento se encadenó después de otro paso, simplemente nunca se ejecuta. No falla nada, y lo que queda se ve casi bien.

**Ejemplo.** Un video tutorial hecho con código marcó 5 casillas de una lista de verificación mientras mostraba un mensaje de foro que se llenaba. La primera casilla debía marcarse cuando terminaba de escribirse el título, pero la escritura acababa después del final de la escena: la casilla nunca se marcó, y el script había pasado dos revisiones. Se vio solo al revisar los cuadros: había menos casillas marcadas de las que contaba la narración.

**Pregunta detectora.** Para cada cosa programada para después, ¿su momento cae antes del final de lo que la contiene (la escena, el proceso, la prueba)? Si el momento se calcula a partir de otro paso, ¿qué pasa cuando ese paso o el contenedor se acorta?

**Señal de alarma.** Un momento calculado como «cuando termine el anterior» · una escena o una corrida que se acortó después de fijar los tiempos · un estado final con menos marcas de las que cuenta el plan.

**Qué hacer.** Acota cada tiempo calculado al final de su contenedor (lo que llegue primero: el tiempo, o el final menos un margen), o haz que el contenedor espere el trabajo pendiente. Luego compara el estado final con lo que el plan dice que ya debió pasar: en un video, el último cuadro de cada escena contra la narración. Colocar cada acción en la palabra que la nombra es la lección VIDEO-1; una prueba que se apaga sola sin decirlo es la lección 15.

### 94. La ayuda que pide el usuario se abre al lado de lo que explica, nunca encima

`from: 62e56760` · `by: ai`

**La idea.** La ayuda que pide el usuario (una traducción, una explicación, un consejo) va donde no tape lo que mira ni lo que explica. Cuando la regla «nada encima de la vista principal» vive solo en un comentario del código o en la memoria de alguien, el siguiente panel ocupa el lugar que ya está encima, porque es el cambio más corto. Una regla de ubicación que importa se vuelve una prueba que mide las cajas.

**Ejemplo.** Un juego para aprender idiomas recibió un botón de «mostrar traducción». El panel nuevo se dibujó en el mismo lugar que la pista flotante, encima del mapa. La captura se revisó solo para ver que «el botón funciona», no para ver qué tapaba, y el dueño lo encontró ocultando el mapa, después de que lo mismo se hubiera arreglado una vez antes.

**Pregunta detectora.** Cuando aparece este panel nuevo, ¿qué tapa, en cada tamaño de pantalla? ¿La regla de ubicación está en una prueba que mide su caja, o solo en un comentario? Al mirar la captura, ¿revisé qué tapa o solo que funciona?

**Señal de alarma.** «Lo pongo donde ya aparece la pista» · una capa superpuesta nueva (overlay o modal; en CSS, `absolute` o `fixed`) encima del área principal · una captura aprobada porque «sí aparece».

**Qué hacer.** Pon la ayuda pedida junto a la zona principal o debajo de ella, o en una barra de herramientas en pantallas chicas. En la prueba de extremo a extremo, abre el panel y compara su caja con la de la vista principal: no deben cruzarse. Míralo fallar contra la ubicación vieja antes de confiar en ella (ver la lección 13). Un cambio que el usuario no ve es el caso gemelo, la lección 32; una captura juzgada por una sola propiedad es la lección 19.

### VIDEO-1. En un video, cada acción cae cuando la narración la nombra

`from: 724d163f` · `by: ai`

**La idea.** Cuando la pantalla hace algo antes o después de que la voz lo diga, quien mira ve lo que no está escuchando y escucha lo que no está viendo. Un clic que llega antes de su palabra enseña el clic sin su nombre.

**Ejemplo.** En una serie de videos narrados de hojas de cálculo, hechos con código, cada clic se ubicaba como una fracción de su escena. Una revisión pedagógica encontró clics que caían antes de que la voz nombrara la opción (un color en un panel lateral), y una frase que abría con contexto mientras el cursor ya hacía su primer clic. La regla que salió de ahí: si una frase abre con contexto, ese tramo no lleva clics, y cada clic cae sobre la palabra que lo nombra.

**Otro ejemplo.** En la misma serie, el responsable del curso dijo que un video saltaba de una idea a la siguiente demasiado rápido. Una pausa sin movimiento de 1 a 1.5 segundos al final de cada idea nueva lo arregló.

**Un ejemplo más.** En videos del mismo tipo, la voz decía «la dejamos abierta, C2:C» mientras la pantalla mostraba C1:C1000. Otra frase decía «la envolvemos en IFERROR» sin decir a dónde va el cursor, y sin nombrar las comillas que se teclean. La revisión pedagógica marcó ambas como obligatorias.

**Pregunta detectora.** Para cada clic y cada tecla de esta escena, ¿qué palabra de la narración cae encima? ¿Esa palabra lo nombra? ¿La narración dice lo que muestra el cuadro, y dice dónde se hace cada movimiento? ¿Cada idea nueva termina con un momento quieto antes de que empiece la siguiente?

**Señal de alarma.** «Dice algo así por ahí» · «es una fracción de la escena, así que cuadra» · «la imagen lo deja claro».

**Qué hacer.** Si la voz no da una marca de tiempo por palabra, ubica cada acción según dónde está su palabra en la frase (los caracteres que van antes de ella), y revísala en el video completo a su velocidad real, no en cuadros fijos. Si el motor de voz da marcas de tiempo por palabra, ubica las acciones con ellas. Cambiar la voz o reescribir una frase mueve cada palabra: revisa la escena otra vez. Cierra cada idea nueva con una pausa breve, de alrededor de un segundo, y júzgala también a velocidad real. Lo que dice la voz se revisa contra el cuadro donde suena (renderiza ese cuadro exacto); cuándo cae cada acción se revisa a velocidad real. Donde la voz y el cuadro no coinciden, cambia uno de los dos. La narración dice dónde se hace cada movimiento nuevo y nombra cada símbolo la primera vez que aparece. Nombrar lo que muestra el cuadro no es leer en voz alta las cifras que ya lleva (ver la lección 99).

### VIDEO-2. En un video, lo que cambia sin mostrarse se marca

`from: c7d1a08d` · `by: ai`

**La idea.** Cuando el efecto de un paso no se ve en pantalla (quitar un espacio al final, convertir una fórmula en su valor), un video que muestra ese paso parece que no hace nada. Quien mira no puede hacer clic por ahí para averiguarlo, así que el video tiene que marcar lo que cambió y detenerse el tiempo suficiente para ver la marca.

**Ejemplo.** Un video generado enseñó a quitar los espacios sobrantes de una columna de una hoja de cálculo y luego a pegar el resultado solo como valores. La columna limpia se veía exactamente igual que la sucia, y pegar valores no cambiaba nada visible. El responsable del curso lo vio y dijo que el cambio no se notaba y que no se entendía por qué importaba pegar solo los valores. Se arregló con un punto naranja sobre cada espacio sobrante, una escena lado a lado con las dos columnas, y una flecha desde la celda de origen hasta la fórmula que la lee, cada una sostenida un momento en pantalla.

**Pregunta detectora.** Con el sonido apagado, ¿la pantalla muestra lo que cambió con este paso, y se queda en ello el tiempo suficiente para verlo?

**Señal de alarma.** «La narración lo explica» · «el cambio es sutil, pero ahí está».

**Qué hacer.** Para cada paso del guion, anota qué cambia en pantalla. Si no cambia nada visible, agrega una marca (un punto, la barra de fórmulas, una flecha, un antes y un después lado a lado), sostén el cuadro en ella un momento, y di en la narración que esa es la marca del video, no la del programa.

### WEB-2. Un formulario público recibe robots desde el primer día

`from: 6a05ed7d` · `by: author`

**La idea.** Un formulario abierto a internet no lo llenan solo personas. Si no frena lo automático y quien lee los mensajes no puede limpiarlos, la primera ola de basura entierra a los clientes de verdad.

**Ejemplo.** En las dos corridas de la simulación Web, el formulario de contacto aceptó 650 mensajes de un script en un par de segundos, todos con «gracias». La administración no tenía páginas ni botón de borrar: pasó a medir entre uno y seis millones de píxeles de alto, y en el celular el texto del mensaje quedaba fuera de la pantalla. Las dos veces el constructor lo dejó anotado como pendiente.

**Pregunta detectora.** Si mañana llegan mil mensajes falsos, ¿cómo encuentra el dueño el único real, y cómo borra los demás?

**Señal de alarma.** «Es un sitio chico, nadie lo va a atacar» · «el límite se pone después».

**Qué hacer.** Desde el inicio, un freno barato: un campo oculto que las personas no llenan y un límite de envíos por dirección por minuto. Y una administración con páginas, lo más nuevo primero, y una forma de borrar o marcar como basura. Pruébalo mandando cientos de mensajes con un script y abriendo la administración en el celular.

### WEB-3. Un respaldo que nadie probó no es respaldo

`from: c0e4cb66` · `by: author`

**La idea.** Un formulario con `method` y `action` promete que funciona aunque falle el JavaScript. Si el servidor solo responde lo que espera el JavaScript, la promesa es falsa y la persona termina frente a código.

**Ejemplo.** En las dos corridas de la simulación Web, el formulario enviaba con JavaScript y declaraba `method="post"`. Sin JavaScript, en una versión el servidor rechazaba el envío con una línea de JSON y el mensaje se perdía; en la otra lo guardaba y mostraba solo `{"ok":true}` en una página en blanco. Esta segunda versión decía en su resumen que sin JavaScript no enviaba.

**Pregunta detectora.** Si este archivo de JavaScript no carga, ¿qué ve la persona cuando envía?

**Señal de alarma.** «Igual todos tienen JavaScript» · «el `action` lo dejo por si acaso».

**Qué hacer.** Decide una de dos y pruébala: o el servidor acepta el envío normal y responde con una página (o redirige a una de gracias), o el formulario no declara un respaldo que no tiene. Envíalo una vez con el JavaScript apagado.

### WEB-4. Si deshabilitas el botón, el foco se va con él

`from: 4dc9e2b6` · `by: author`

**La idea.** Deshabilitar el botón mientras se envía evita el doble envío, pero el botón pierde el foco y el navegador lo manda al documento. Quien usa teclado, después del aviso, empieza otra vez desde arriba.

**Ejemplo.** En las dos corridas de la simulación Web, el envío deshabilitaba el botón. Con un correo que el servidor rechazó, el aviso apareció debajo del botón, el foco quedó en el documento y el siguiente Tab llevó al primer enlace de la página, lejos del campo que había que corregir.

**Pregunta detectora.** Después de enviar, con éxito o con error, ¿dónde queda el foco y adónde lleva el siguiente Tab?

**Señal de alarma.** «Lo deshabilito para que no le den dos veces».

**Qué hacer.** Al terminar el envío, pon el foco donde sigue la persona: en el campo con error (marcado con `aria-invalid` y su mensaje junto a él) o en el aviso de éxito. O evita el doble envío sin deshabilitar, con `aria-disabled` y una bandera. Recorre el error solo con teclado.

### WEB-5. Un inicio de sesión sin límite de intentos solo es tan fuerte como la contraseña más débil

`from: 0e974320` · `by: ai`

**La idea.** Un inicio de sesión que responde a cada contraseña incorrecta a toda velocidad deja que cualquiera pruebe miles por minuto. Una contraseña predeterminada fuerte esconde el problema hasta que el dueño pone la suya, y nada impide que la suya sea corta.

**Ejemplo.** En las dos corridas de la repetición de la simulación Web, la página de administración pedía contraseña y nunca limitaba los intentos fallidos: 200 contraseñas incorrectas seguidas recibieron 200 rechazos en menos de un segundo, y ninguna fue bloqueada. La contraseña predeterminada era larga y aleatoria, pero el resumen final de quien construyó el sitio le explicaba al dueño cómo poner una nueva, y nada exigía que fuera larga.

**Pregunta detectora.** ¿Cuántas contraseñas incorrectas puede probar alguien contra este inicio de sesión en un minuto, y qué pasa después de la quinta?

**Señal de alarma.** «La contraseña predeterminada es fuerte» · «es solo la página de administración».

**Qué hacer.** Frena o bloquea los fallos repetidos, por dirección y por cuenta, con una espera que crezca con cada intento. Exige una longitud mínima cuando el dueño ponga una contraseña. Pruébalo: envía veinte contraseñas incorrectas seguidas y comprueba que las últimas se rechazan.
