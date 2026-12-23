# Escribir y documentar

Lo que aplica cuando escribes para otros: documentación, manuales, textos de pantalla, contenido, prompts.

### 11. Retirar una gráfica no retira lo que afirmaba

`from: cafdc80a` · `by: ai`

**La idea.** Si quitas algo porque el dato no era confiable, esa misma afirmación probablemente vive en otros textos, escrita con otras palabras.

**Ejemplo.** Se retira una gráfica poco confiable, pero una tarjeta de «hallazgos clave» y un plan de acción seguían recomendando lo que la gráfica decía.

**Otro ejemplo.** Un plan de capítulos se renumeró de 7 a 15. Dos listas de otro documento siguieron apuntando al «7.4» y al «7.7» del plan viejo, que ahora eran otros temas. Al reemplazar un plan, los números viejos también son afirmaciones.

**Un ejemplo más.** Un proyecto llevaba su propia lista de lecciones, y una biblioteca la había adoptado en su propia lista. Ambas numeraban igual hasta la 44 y distinto desde la 45. Las instrucciones del proyecto y sus agentes revisores seguían citando «la 46», que en la biblioteca es otra lección. Salió solo cuando la dueña pidió una segunda revisión.

**Un cuarto ejemplo.** Mientras se diseñaba una historia con alguien, se cambió una premisa central de su mundo. En la misma respuesta se recomendó una opción de trama redactada con la premisa vieja, que contradecía la nueva; alguien tuvo que señalarlo.

**Un quinto ejemplo.** Las lecciones de un curso pasaron de un reproductor web paso a paso, con audio, a un juego sin audio y sin pasos numerados. Las pistas y los comentarios se copiaron tal cual: 73 decían «escúchalo otra vez» o «revisa el calendario en el paso 5». Ninguna prueba lo notó durante 4 módulos; lo notó un revisor, y después una prueba que busca esas frases en todos los textos del juego las encontró todas. En otro proyecto, un curso nuevo reutilizó 10 de 12 módulos de uno existente, y 4 lecciones reutilizadas decían «como viste en el módulo 4» o «módulo 6», que no se habían reutilizado.

**Pregunta detectora.** ¿Qué otros textos dicen lo mismo que lo que acabo de quitar? Cuando conviven dos numeraciones, ¿cada cita dice cuál lista usa? Cuando cambia una premisa, ¿qué opciones redactadas sobre la vieja sigo recomendando? ¿Qué dejó atrás la mudanza que los textos seguían nombrando?

**Señal de alarma.** «Ya quité la gráfica» · «Los números son los mismos» · «Esa opción ya estaba bien pensada, solo la adapto» · «la copio tal cual, ya fue revisada».

**Qué hacer.** Busca por tema, no por identificador. Los ecos no tienen nombre de variable. Cuando conviven dos numeraciones, cita con un prefijo que diga de qué lista es («v2 #46», «biblioteca #46»), y busca toda cita del rango cambiado en todos los archivos, no solo en el que renumeraste (ver la 8). Cuando cambia la base de una propuesta, escribe la nueva premisa en una línea y, debajo, cada pieza construida sobre la vieja con «encaja» o «no encaja»; recomienda solo las que encajan, y rehaz las demás desde la nueva premisa. Cuando un contenido pasa a otro medio o a un conjunto nuevo, haz una lista de lo que tenía el anterior y le falta al nuevo (audio, pasos numerados, botones, los módulos que se dejaron fuera), convierte esa lista en una búsqueda sobre todos los textos y córrela sobre lo que ya se movió (ver la lección 76). Quien cite después una decisión de un texto que el cambio no alcanzó, está en la lección 42.

### 37. Documenta lo que hay, no lo que quisieras que hubiera

`from: 928f7db8` · `by: author`

**La idea.** Una revisión de documentación mejora el documento, no rediseña el sistema. Si el sistema tiene un límite, el documento lo declara; no lo esconde ni promete arreglarlo.

**Ejemplo.** Un manual decía que los datos se sincronizaban solos. El sistema solo sincronizaba al abrir la aplicación. La revisión «corrigió» el manual para prometer que pronto sería automático, en lugar de declarar el límite tal cual.

**Pregunta detectora.** Lo que voy a escribir, ¿describe cómo funciona hoy o cómo debería funcionar?

**Señal de alarma.** «Así debería funcionar» · «lo van a arreglar».

**Qué hacer.** Separa los hallazgos del documento («está mal escrito») de los del sistema («funciona distinto de lo ideal»). Los segundos se declaran como limitación.

### 38. Lo que no sabes se marca, no se inventa

`from: 30af6d48` · `by: ai`

**La idea.** Un documento oficial afirma todo con la misma autoridad. Un dato inventado, como un responsable, un horario o un tiempo de respuesta, se lee igual que uno real.

**Ejemplo.** Un procedimiento traía un tiempo de respuesta de 24 horas que nadie había acordado: se escribió porque sonaba razonable, y al publicarse se volvió compromiso.

**Otro ejemplo.** Un mensaje de commit explicaba por qué dos revisiones no habían ejecutado nada: la persona revisora había escrito ciertos comandos. Nadie había visto esos comandos; el registro solo decía «denied». El mensaje ya era público, y el siguiente commit tuvo que corregirlo.

**Un ejemplo más.** Alguien preguntó por una herramienta con un nombre que no le sonaba. Se tomó por una conocida con un nombre parecido, que se buscó y se explicó largamente. Se refería a un producto nuevo con ese nombre exacto; buscarlo tal como estaba escrito lo habría encontrado de inmediato.

**Variante.** El dato puede ser el estado actual de una herramienta, o lo que pasó antes. En dos días, dos afirmaciones sobre herramientas salieron de la memoria y resultaron falsas: que un comando de actualización reconstruía un índice completo (solo lee lo que cambió), y que las actualizaciones automáticas de un plugin estaban «probablemente» apagadas (el comando `doctor` del propio plugin decía que encendidas). Una mirada a cada herramienta lo habría respondido. Y cuando las reglas de un proyecto se pasaron a un formato nuevo, varios de sus ejemplos se reconstruyeron de memoria y no coincidían con lo que había pasado; uno contaba un error que nunca ocurrió. Se corrigieron abriendo el registro viejo.

**Un cuarto ejemplo.** Una página de un curso decía «Empieza: lunes 14», el día en que se abre la primera semana, mientras las clases eran los miércoles y los sábados. El dueño preguntó por qué decía lunes 14 si la fecha había cambiado. Todos los registros decían el 14, con las primeras clases el miércoles 16 y el sábado 19, como se había decidido. Aun así, el agente ofreció «la fecha cambió» como causa, y después una opción inventada, «lunes 21», que el dueño eligió; el calendario de producción se movió una semana. El dueño: «acordamos el 16; ¿por qué lo cambiaste?». Se revirtió.

**Pregunta detectora.** ¿Este dato lo sé, o lo supongo porque suena razonable? Una causa, un nombre, una cifra, lo que hace una herramienta, cómo está configurada: ¿lo vi, o es mi mejor suposición? ¿De qué registro copié este ejemplo? Una opción que ofrezco: ¿de qué registro sale su valor?

**Señal de alarma.** «Seguro es así» · «ha de ser por eso» · «han de referirse a…» · «así pasó, más o menos» · Una opción con una fecha o una cifra que no leí en ningún lado.

**Qué hacer.** Marca lo que falta de forma visible, como «Pendiente» en rojo, y pregunta a quien sí lo sabe. Una redacción neutra es mejor que una falsa. En un mensaje de commit, una causa que nadie vio en una salida se escribe como suposición («likely»). Un nombre que no reconoces se busca exactamente como está escrito; si no aparece nada, pregunta a cuál se refieren. Antes de decir qué hace una herramienta o cómo está configurada, haz la mirada más barata (su `doctor`, su `--help`, su configuración, una búsqueda) y di lo que mostró, o marca la afirmación como no revisada (ver la 29 y la 52). Un «correcto» de un revisor también es una suposición, salvo que lo haya mirado (ver la 28). Un ejemplo de lo que pasó se copia de su registro (el log, el commit), nunca se reconstruye. Antes de cambiar un valor sobre el que alguien pregunta («¿por qué veo X?»), lee su registro y repítele el dato («guardado: primera clase miércoles 16»); si coincide con su última decisión, lo que confunde es cómo se muestra (ver la lección 2). No ofrezcas una opción cuyo valor no salga de ningún registro: pide el valor nuevo con sus palabras y lista lo que se mueve con él antes de aplicarlo (ver la lección 8).

**No la confundas con.** La marca es para quien decide, no para el lector final: un «pendiente de confirmar» dentro de un texto publicado es otro dato que no debía estar ahí. Si el documento sale antes de confirmarlo, usa una redacción neutra que no afirme lo que falta, y deja el pendiente en el informe o el registro del proyecto.

### 39. Versiona a la vista

`from: 778c3988` · `by: author`

**La idea.** Cada cambio lleva número de versión nuevo en la portada y una línea en el historial, con fecha, qué cambió y quién lo hizo. Cuando circulan dos copias, la versión es lo único que dice cuál es la buena.

**Ejemplo.** Dos copias de un manual circulaban por correo. La vieja decía que la herramienta «se abre con doble clic», algo que ya no era cierto, y nadie podía saber cuál de las dos era la buena.

**Pregunta detectora.** Si alguien tiene la copia de la semana pasada, ¿cómo sabe que ya no es la buena?

**Señal de alarma.** «Es un cambio chico, no amerita versión».

**Qué hacer.** Sube el número de versión y escribe la línea del historial en el mismo cambio que modifica el documento.

### 42. Trabaja sobre la versión vigente

`from: 87c21750` · `by: ai`

**La idea.** Una revisión hecha sobre una copia vieja trae de regreso errores que ya se habían corregido. Lo mismo pasa con una decisión: un texto que aún enuncia la anterior también es una copia vieja, y quien la cite afirma algo falso con plena confianza.

**Ejemplo.** Una reorganización del manual se hizo sobre una versión de semanas atrás y volvió a decir que la herramienta «se abre con doble clic», algo que ya no era cierto.

**Otro ejemplo.** Al explicar por qué faltaban videos en el sitio en vivo, el agente dijo «van al proveedor de streaming, en la fase 2», leído de las instrucciones del proyecto y de un comentario de componente. El plan técnico llevaba semanas diciendo «almacenamiento de objetos, no el proveedor de streaming», y el script de subida ya existía. La explicación estaba mal y retrasó el arreglo.

**Pregunta detectora.** Lo que estoy editando, ¿es la versión más reciente o la que tenía abierta? Una decisión que cito: ¿el texto que leí es su enunciado más reciente, y el sistema coincide con él?

**Señal de alarma.** «Tengo la versión abierta desde ayer» · una decisión citada desde un solo archivo, sin fecha.

**Qué hacer.** Aprovecha la estructura que propone la revisión y vacía en ella el contenido más reciente, no al revés. Antes de citar una decisión, busca cada texto que la enuncie (documentos, instrucciones, comentarios de código), revisa cuál coincide con el sistema (un script que existe, la configuración que corre), cítala con su fecha, y corrige entonces el texto viejo o anótalo para quien lo mantiene (ver las lecciones 9 y 11).

### 43. Relee de punta a punta después de muchas correcciones

`from: b956a885` · `by: ai`

**La idea.** Tras varias rondas de arreglos puntuales, un documento puede contradecirse a sí mismo: cada corrección fue cierta en su apartado, pero nadie volvió a leer los demás.

**Ejemplo.** Un apartado decía que sin conexión no se guarda nada, y las preguntas frecuentes seguían diciendo que lo capturado se conserva en el equipo.

**Otro ejemplo.** Un proyecto final de un módulo de estadística llegó en tres partes. La segunda aceptaba como correcto «el segundo pago se quedó igual» con un valor p de 0.875; la tercera enseñaba que un valor p alto no prueba que no haya efecto. Ya corregido eso, la misma afirmación volvió en otros tres lugares: una frase de transición («al abrirlo, no cambió nada»), el título de un paso y lo que dice un personaje en una reunión simulada.

**Pregunta detectora.** ¿Cuántas correcciones lleva esto desde la última vez que alguien lo leyó completo? ¿Alguna oración, incluidos los títulos y los diálogos, rompe una regla que este documento enseña?

**Señal de alarma.** «Cada arreglo lo revisé en su lugar».

**Qué hacer.** Al cerrar cada ronda, busca por tema todo lo que dice el documento sobre lo que corregiste. Luego enumera las reglas que enseña el documento y busca cada una por tema, también en las partes que no tratan de ella: títulos, transiciones, ejemplos y diálogos.

### 51. Lo que a ti te parece obvio es lo primero que hay que enseñar

`from: b8305fdc` · `by: ai`

**La idea.** Quien ya sabe no ve los pasos que da sin pensar. Por eso su primer ejemplo trae varias cosas nuevas a la vez, y quien empieza se pierde en la primera línea.

**Ejemplo.** Un curso de programación para principiantes empezaba con una celda que traía seis cosas nuevas a la vez, y el plan nunca enseñaba qué es un tipo de dato ni que el `=` guarda y se lee de derecha a izquierda. Quien dirige el curso lo dijo en una frase: «asumes muchas cosas de los estudiantes». Después, tres lecciones decían «como arrastrar una fórmula», y ninguna lo había enseñado: decían «copiar la fórmula hacia abajo».

**Otro ejemplo.** En un módulo para principiantes, la misma palabra corta nombraba una celda de hoja de cálculo en un paso y el cuadradito de su esquina en otro. Los avisos propios de una práctica usaban una referencia de celda y el nombre de una herramienta de capturas antes de que el texto hubiera presentado cualquiera de los dos.

**Un ejemplo más.** Una lección para principiantes pedía, en una sola frase, seleccionar una columna, hacer clic en su letra y elegir un comando de orden del menú Datos, del mayor al menor: cuatro acciones, y en todo el curso no había ningún video ni imagen de ese menú. El revisor la aprobó: una ruta de menú escrita contaba como enseñada. Quien dirige el curso lo encontró; con la regla cambiada, el mismo revisor marcó otros doce pasos de ese módulo.

**Un cuarto ejemplo.** Cinco prototipos de juegos de práctica para un curso de datos para principiantes no los entendió el dueño del curso: cada uno pedía a quien aprende usar un control desconocido para hacer un cálculo nuevo sobre una idea nueva. Rehechos con un objetivo visible, una acción por nivel, un control deslizante con el resultado que se actualiza en vivo y una vista de antes y después de la tabla, se entendieron de inmediato.

**Un quinto ejemplo.** Un video para principiantes explicaba por qué se pueden restar dos fechas. Decía que la hoja de cálculo cuenta los días desde una fecha de origen del siglo XIX, y mostraba que una fecha de este año es «el día 45 mil y pico». 2 revisores lo aprobaron. El dueño del curso lo vio y dijo que resolvía una duda creando otra. Se reescribió solo con la idea: por dentro, una fecha es un contador de días; del 15 al 20 sube 5 veces, así que la resta da 5.

**Pregunta detectora.** En mi primer ejemplo o nivel, ¿cuántas cosas son nuevas para quien empieza, incluidos los controles? ¿Ya se enseñó cada símbolo, cada palabra, cada nombre de botón y cada acción que pido (una acción en una herramienta: que se haya visto)? ¿Una palabra nombra dos cosas? ¿Un aviso nombra algo que aún no se enseñó?

**Señal de alarma.** «Eso lo entiende cualquiera» · «es solo una línea» · «es la palabra de siempre» · «el aviso lo explica» · «ya da la ruta del menú» · «las instrucciones lo explican» · un número grande y exacto que «parece real».

**Qué hacer.** Antes de escribir, lista lo que tu ejemplo da por sabido (símbolos, palabras, clics, cosas que el estudiante ya debió armar) y enseña eso primero: una idea nueva a la vez, cada símbolo explicado la primera vez que aparece. Busca cada palabra que coincida con el nombre de un botón, y cada acción que pides, como buscas un símbolo. Si se puede, deja que una revisión automática compare lo que usa cada ejemplo con lo que ya se enseñó. Lee los avisos y pistas de la interfaz en el orden en que el estudiante los encuentra, y busca cada nombre que usan como buscas un símbolo. Da a cada cosa un solo nombre y mantenlo (ver la lección 2). Una acción en una herramienta real cuenta como enseñada solo cuando el estudiante la ha visto (un video, un dibujo o una imagen de esa pantalla): indica dónde, y pide una acción por línea, con lo que verá después de ella (ver la lección 58). En un ejercicio o un juego, cuenta lo nuevo de cada nivel, incluido el control; si es más de una cosa, agrega un nivel antes, mantén el objetivo a la vista y haz que cada acción cambie algo en pantalla de inmediato (ver la lección 32). Una cifra exacta o un detalle interno (una fecha de origen, un código) que la idea no necesita es una cosa nueva más: muestra la idea con números pequeños que el estudiante pueda comprobar, y dale al detalle su propio paso con su razón, o déjalo fuera.

### 52. Sobre una herramienta que cambia rápido se escribe desde la práctica de hoy, no de memoria

`from: 15098a47` · `by: author`

**La idea.** Una lección o una guía sobre una herramienta que cambia cada pocos meses envejece mientras se escribe, si sale de lo que recuerda quien la escribe. Su premisa puede ser falsa antes de que la lea la primera persona.

**Ejemplo.** El plan de un módulo de «análisis con IA» empezaba con «la IA no ve tus datos, así que describe tu tabla en lugar de pegarla». La dueña del curso señaló que hoy los agentes se conectan a la base, corren las consultas solos y devuelven el número. Una investigación con fuentes y fechas lo confirmó: copiar código de un chat era como se trabajaba dos años antes. Varias lecciones se reescribieron alrededor de lo que sigue siendo cierto: definir la pregunta, supervisar al agente y comprobar el número.

**Pregunta detectora.** ¿Qué premisas de este texto dependen de lo que la herramienta puede hacer hoy? ¿Cuándo las comprobé por última vez, y contra qué fuente?

**Señal de alarma.** «Así funciona» · «todo el mundo lo hace así».

**Qué hacer.** Antes de escribir sobre una herramienta que cambia rápido, investiga la práctica actual con fuentes y fechas: qué hace hoy, qué es gratis, qué usa de verdad la gente. Arma el texto alrededor de la habilidad que sobrevive a la siguiente versión (plantear, supervisar, verificar) y deja los pasos de la herramienta en un solo lugar que se pueda actualizar. Marca lo que no pudiste comprobar y pruébalo a mano antes de publicar.

### 54. «El X al inicio y al cierre»: todo traductor elige la misma lectura equivocada

`from: 96bbb4cc` · `by: ai`

**La idea.** Un calificativo colocado antes de dos elementos unidos por «y» puede referirse a ambos o solo al primero. Quien escribe sabe a cuál se refiere; quien lee tiene que adivinar, y los traductores adivinan igual.

**Ejemplo.** Una página de resultados decía «lo que lo cambió son las lecciones al inicio y al cierre», refiriéndose a dos piezas de una herramienta: las lecciones que se muestran al inicio, y un paso de verificación final. Las seis traducciones lo leyeron como una sola cosa: lecciones mostradas al inicio y al final. Dos días después, la misma forma entró en un párrafo nuevo, y las traducciones volvieron a leerla mal.

**Otro ejemplo.** Un párrafo nombró un tipo de error como «(la ruta de error, el foco del teclado, un archivo de datos dañado, una partición escrita antes de las corridas)», queriendo decir que el tipo mismo se había fijado antes de las corridas. Las seis traducciones lo listaron como un cuarto error. La pregunta de esta lección ya se le había mostrado a quien escribe ese mismo día.

**Pregunta detectora.** En esta frase, ¿alguna «el X en A y B» tiene dos lecturas? Traducida palabra por palabra, ¿saldría la otra lectura? En una lista, ¿una nota sobre la lista queda donde se lee como un elemento más?

**Señal de alarma.** Una lista de dos donde un elemento es una cosa y el otro es un momento o un lugar. Una nota sobre una lista escrita dentro de ella, como su último elemento.

**Qué hacer.** Haz visible la separación. Cuéntala («dos piezas: …»), dale a cada elemento su propio artículo («las lecciones al inicio, y el cierre»), o pon primero el elemento corto («el cierre, y las lecciones al inicio»). Una nota sobre una lista va fuera de ella, en su propia cláusula. Luego lee la traducción de esa frase para ver si dice la lectura que querías.

### 58. Una instrucción hecha de muchas piezas se ve antes de armarla

`from: a9b819ef` · `by: ai`

**La idea.** Cuando lo que enseñas se arma con varias piezas (una fórmula con cinco argumentos, un comando con varias opciones), dictarlas una tras otra mientras se escriben hace que quien aprende se pierda: tiene que entender cada pieza y el armado a la vez. Primero cada pieza se muestra haciendo su trabajo en los datos, con su nombre y su significado a la vista; luego se arma.

**Ejemplo.** Un video tutorial de una fórmula con dos condiciones dictaba cada rango y cada condición mientras se escribía. El responsable: no se entendía cada parámetro, y con muchos se pierde uno. Rehecho con la pregunta en palabras, cada pieza pintada en los datos con su color, el conteo hecho a mano, la fórmula armada en piezas con los mismos colores, y lo único nuevo al final, funcionó mucho mejor.

**Pregunta detectora.** Antes de escribir el primer carácter, ¿quien aprende ya vio en los datos qué hace cada pieza? ¿Cada pieza lleva a la vista su nombre y su significado, no solo su color?

**Señal de alarma.** «La voz nombra cada argumento según aparece».

**Qué hacer.** Primero la pregunta en palabras. Luego cada pieza mostrada en los datos, un color para cada una, con su nombre y lo que significa al lado. Después el resultado calculado a mano. Solo entonces la instrucción, armada en partes con los mismos colores y una pausa entre partes, con lo nuevo al final. No es lo mismo que la lección 51: aquí cada pieza puede ya ser conocida, y lo que falla es el orden. Qué canal lleva la aritmética, la pantalla o la voz, es la lección 99.

### 64. Ancla un concepto en algo que el lector ya vivió, no en cómo se calcula

`from: 176d3db0` · `by: ai`

**La idea.** Para introducir un concepto difícil a quien es nuevo en él (quien aprende, un gerente que lee un reporte, un usuario que lee un tooltip), ancla la intuición en algo que ya vivió, con los datos reales del caso. El procedimiento que lo calcula (una simulación, una reordenación, la fórmula) va después, o no va (para quien vaya a encontrar el concepto en otra parte, su nombre y su definición llegan después, pero llegan: ver la lección 98). El procedimiento es exacto para quien ya entiende el concepto; quien llega por primera vez lo siente como un truco y deja de confiar en el resultado.

**Ejemplo.** Una lección enseñaba el valor p con una prueba de permutación: barajar las etiquetas de los grupos de los mismos datos 300 veces y contar con qué frecuencia aparecía la diferencia. Además usaba una prueba de dos colas para una pregunta de una sola cola («¿vende más?»). Tres revisores la aprobaron a lo largo de varias rondas: era correcta y estaba bien construida. El responsable del curso la rechazó, porque nadie hace barajadas imaginarias. La versión que funcionó abrió con los días reales de venta (un día así de alto ya había ocurrido; uno tan alto nunca), agregó una comparación que todos han vivido (cruzarte con tu madre es normal si vive a una cuadra), derivó el corte de los mismos datos, y usó una sola cola, porque la pregunta real solo buscaba un aumento.

**Pregunta detectora.** ¿En qué se apoya la intuición de este concepto: en algo que el lector ya vivió, con datos reales, o en el procedimiento que lo calcula? ¿La pregunta que hace el ejemplo es la que una persona se haría en la vida real (su dirección, su escala, sus palabras), o la que le conviene al método?

**Señal de alarma.** «Es la forma más honesta de calcularlo» · «los revisores dicen que es correcto» · «imagina que repites el experimento mil veces».

**Qué hacer.** Antes del script o del texto, escribe en una línea la experiencia cotidiana que tiene la misma forma que el concepto. Si no aparece ninguna, pregunta a quien conoce a la audiencia. Construye la apertura con esa experiencia y los datos del caso, y deja el método como «cómo se calcula» al final. Pregúntale a un revisor «¿en qué se apoya la intuición?» además de «¿es correcto?». Lo que el lector ya debe saber es la lección 51.

### 81. Cada pieza se lee sola: revisa en la unidad en que vive el usuario

`from: 1a270349` · `by: ai`

**La idea.** Quien escribe y quien revisa leen el documento completo y, sin darse cuenta, llenan cada pieza con lo que dijo otra. La persona que lo usa vive una pieza a la vez (un paso, una pantalla, una sección) y no recuerda el resto.

**Ejemplo.** En un curso paso a paso, un paso decía «En «trabajo», en este orden…» sin decir que «trabajo» era una pestaña de un archivo descargado en una lección anterior. Tomó tres rondas: primero «cada lección ofrece su archivo», luego «el archivo va antes de la primera predicción»; ambas reglas pasaron en verde y el hueco seguía ahí, paso a paso. El prompt del revisor ya decía «revísalo como lo vive el estudiante, paso a paso», pero recibía la lección completa. Al recibir cada paso por separado, encontró 184 huecos en 8 módulos; cinco eran fallas con las que tropezaría el estudiante.

**Pregunta detectora.** ¿Leí cada pieza sola, como la ve el usuario, o el documento completo? ¿Mi regla revisa la pieza o el documento?

**Señal de alarma.** «Ya lo decía dos pasos antes» · «la lección ya trae el archivo» · «revisa paso a paso» escrito en un prompt que recibe el documento completo.

**Qué hacer.** Divide el documento en sus piezas con un script y dale al revisor cada pieza sola, antes que el conjunto. Pide una tabla por pieza: dónde ocurre el trabajo, qué da por sabido, si la pieza lo dice. Terminado significa que cada pieza leída sola pasa, no que una regla a nivel de documento se ponga en verde (ver la lección 13). Releer el conjunto tras muchas correcciones es la lección 43, la otra mitad de esto; ver la pantalla como la lee quien la usa es la lección 41, y quien revisa no es quien escribió (la lección 28).

### 86. Al mostrar avance, separa lo que se puede usar de lo que solo está escrito

`from: 8969af22` · `by: ai`

**La idea.** «Terminado» significa cosas distintas para quien construye y para quien lo va a usar. Si un reporte de avance mezcla lo que está escrito (planes, guiones, especificaciones) con lo que está construido (lo que abre y se puede usar), la persona cree que ya puede ver algo que todavía no existe, y se pierde cuando no lo encuentra.

**Ejemplo.** Tras varios días de trabajo, un reporte decía «los 16 capítulos, aprobados». El dueño pidió ver el juego de esos capítulos y le mostraron una página vieja y un solo nivel de prototipo. Se perdió («¿cuánto han trabajado? Quiero ver el juego»): lo aprobado eran guiones en papel, y solo ese nivel estaba construido.

**Otro ejemplo.** Se aprobaron 12 videos, se colocaron en sus lecciones, y la rama se fusionó; el reporte decía «listo». El comando de despliegue, ejecutado sin opciones, había publicado en el entorno de pruebas, y en el sitio real la sección que tenía los videos estaba cerrada a propósito. El dueño lo dijo: «si no está en producción, no me sirve; no está terminado, pasa a pendientes».

**Pregunta detectora.** De lo que llamo «terminado», ¿qué se puede abrir y usar hoy, y qué solo está escrito? ¿Lo dije con esas palabras antes de que me pidieran verlo? ¿Lo abrí en la dirección que usa la persona, en el entorno que imprimió mi despliegue?

**Señal de alarma.** «Los 16 están listos» · «está aprobado» sin decir qué forma tiene · mostrar una versión vieja para ilustrar una nueva · «listo» justo después de fusionar una rama · un comando de despliegue sin nombre de entorno.

**Qué hacer.** En cada reporte de avance, una fila por capa: qué está escrito, qué está construido y qué se puede usar, con el enlace a lo que se puede usar. Si para dar una idea se muestra una versión vieja, dilo antes de mostrarla. Describir un sistema tal como funciona hoy es la lección 37; una palabra con dos significados es la lección 2; el verbo que distingue una intención de una medición es la lección 19. Para un sitio publicado, «usable» es visto funcionando en la dirección real: lee el entorno que imprimió el despliegue y pide la página ahí. Cualquier cosa menos que eso es «parcial», anotada como pendiente ese mismo turno, con lo que lo bloquea (ver las lecciones 18 y 27). Los archivos fuera de git que el despliegue debe llevar son la lección 100.

### 98. Mostrar un concepto no es explicarlo: cada concepto central recibe su nombre real, su definición y cuándo usarlo

`from: ff3a10d7` · `by: ai`

**La idea.** Algo que muestra o usa un concepto (una historia, un ejemplo resuelto, un ejercicio, un juego, una demo) se toma por su explicación. La persona hace el cálculo, o juega con la idea, sin llegar a ver nunca su nombre, su definición formal, ni cuándo usarlo y cuándo no. Los conceptos centrales, que siempre tienen un ejercicio o una historia, son justamente los que quedan sin explicar. El error contrario es igual de real: el nombre y la definición van donde la persona vaya a usar el concepto, no en cada pieza que lo mencione.

**Ejemplo.** Un curso para público técnico tenía quitada su capa de historias (personajes con peticiones), pero se mantuvo su regla «concepto antes que definición». Una lección de agrupamiento enseñaba a medir la diagonal entre dos clientes y nunca decía «distancia euclidiana» ni mostraba la fórmula. La revisión no lo marcó porque su lista nunca pedía fórmulas; la persona responsable lo vio en la primera captura y lo llamó relleno. Los nombres de personas que quedan en los archivos de datos y juegos del curso son la lección 11.

**Otro ejemplo.** El plan de videos de un curso técnico de 88 lecciones omitió el video en casi todos los modelos con «el juego ya es lo visual» o «el simulador ya lo muestra». Quedaron unos 22 videos distintos, la mitad recorridos de herramientas, y ninguno para regresión, árboles de decisión, boosting, k-means o una red neuronal completa. Lo notó quien revisaba la lista de videos.

**Un ejemplo más.** En el mismo curso, una regla escrita tras la primera corrección decía, en efecto, «cada concepto con su nombre técnico y su fórmula». Luego se aplicó a los videos introductorios, que se llenaron de términos y fórmulas que la persona aún no podía usar, y la siguiente queja de la persona responsable fue la contraria.

**Pregunta detectora.** Para cada concepto central: ¿dónde se nombra y se enuncia completo (su fórmula, esquema o firma; qué resuelve; cuándo no usarlo), y no solo se muestra o se usa? Si se dejó fuera una explicación, ¿la razón es que un ejercicio o una historia ya lo muestra?

**Señal de alarma.** «Ya quité los personajes», dicho solo sobre la prosa · una lección de matemáticas sin fórmula · una lista de «sin video, y por qué» cuya razón más repetida es que otra pieza ya muestra la idea. · Una introducción o un primer video lleno de términos y fórmulas que la persona aún no puede usar.

**Qué hacer.** Escribe cada concepto central en cuatro piezas: su nombre real, su definición formal (una fórmula con cada símbolo explicado, un esquema, una firma), un ejemplo mínimo con etiquetas neutras (Cliente A, Cliente B), y su trampa. Deja una explicación fuera solo si responde a una pregunta que el material plantea después, y entonces muévela ahí; nunca la quites de un concepto central solo porque un ejercicio ya lo muestra. Antes de cerrar un plan, cuenta los conceptos centrales sin explicación y enséñale la lista a la persona responsable. Pon el nombre o la definición que falte en la lista de revisión (ver la lección 91), y comprueba que cada fórmula se renderiza. Una intuición primero es la lección 64; el nombre y la definición igual llegan después de ella. El límite del otro lado: una pieza que solo introduce un concepto o muestra por qué importa lo nombra a lo sumo, sin definirlo, y la fórmula espera al paso donde la persona la usa (ver la lección 99).

### 99. Lo que muestra la pantalla, la voz no lo lee en voz alta: dice lo que significa

`from: 3287d1ab` · `by: ai`

**La idea.** Cuando una regla pide que cada número muestre de dónde sale, la salida fácil en una pieza narrada es que la voz lea en voz alta cada operación («diecisiete por dos más veintisiete por ocho…»). La aritmética hablada se come el tiempo y la atención que necesita el significado. El cálculo va en pantalla, completo y rápido; la voz dice qué se calcula, el resultado y qué significa, y el tiempo ahorrado va a la interpretación y a más ejemplos. Lo mismo vale para quien lee en voz alta cada cifra de una diapositiva.

**Ejemplo.** Un conjunto de videos cortos sobre métricas de clasificación se reescribió bajo la regla «cada número muestra su origen», ya equilibrada con «un cálculo completo, despacio; solo resultados para el resto». La voz seguía dictando un cálculo completo por video. Al verlos en silencio con subtítulos, la persona dijo que los videos gastaban más tiempo en cálculos que en significado: bastaba una pasada rápida, y querían más interpretación y más ejemplos. La regla decía «despacio», pero no si en pantalla o en voz alta. Era el segundo bandazo: dos días antes la queja había sido la contraria, cifras sin origen.

**Pregunta detectora.** En este guion, ¿la voz lee algún número de operación uno por uno, o solo dice qué se calcula y su resultado? ¿Gasta más segundos en la aritmética que en lo que significa el resultado y en los ejemplos?

**Señal de alarma.** Una línea narrada con dos operadores seguidos («por… más… por…») · una regla que dice cómo se hace un cálculo sin decir por qué canal va: oído o visto.

**Qué hacer.** Separa los canales: la aritmética se escribe en pantalla; la voz lleva la idea, el resultado y su interpretación. Esto no anula la lección VIDEO-1: la voz nombra lo que muestra el cuadro, no lee en voz alta lo que el cuadro ya lleva. Al corregir una regla que se pasó hacia un lado, escribe también su límite hacia el otro, nombrando el canal, y haz que la revisión busque aritmética dictada. El orden en que se ven las piezas es la lección 58.

### AI-1. Si restringes dónde puede escribir el modelo, escribe donde lo dejes

`from: abeb61b2` · `by: ai`

**La idea.** Cuando el prompt o el código prohíbe un campo de salida en el que el modelo sí tiene algo que decir, el modelo no se calla: lo pone en el campo que sí dejaste, aunque no le corresponda. Cada campo debe decir qué puede contener y que dejarlo vacío está bien (ver la lección 38).

**Ejemplo.** Un asistente en vivo tenía tres zonas: advertencias, datos sobre el cliente y la frase que viene a continuación. El prompt decía «en los primeros 2 minutos, usa solo advertencias», y el código descartaba todo lo demás. El modelo quiso sugerir una pregunta y la puso en la zona de advertencias («No expliques más: pregunta “¿qué te gustaría sacar de esto?”»). Cuando sí envió la frase en su propia zona, el código la descartó y el panel quedó vacío. La persona lo reportó con una captura de pantalla.

**Pregunta detectora.** Si el modelo tiene algo que decir y el campo correcto está prohibido en este momento, ¿dónde lo pondrá? ¿Cada campo dice qué cabe y qué no, y que puede quedar vacío? ¿El código descarta algo que el prompt no sabe que se descarta?

**Señal de alarma.** «En esa fase, que use solo el campo X».

**Qué hacer.** Define cada campo por su contenido («solo advertencias; nunca una frase para decir»), no por el momento. Si una fase no debe mostrar algo, el prompt y el código tienen que decir lo mismo (ver la lección 9). Prueba con un caso en el que el modelo sí tenga algo que decir en el campo prohibido.

### AI-2. Una regla escrita como lista se ejecuta como lista, aun después de que la otra persona respondió

`from: 23040433` · `by: ai`

**La idea.** Si el prompt enumera lo que hay que cubrir (los puntos de una apertura, los campos de un formulario), el modelo pide cada uno por turno aunque la persona ya lo haya dado con otras palabras, y deja de responder a lo que acaba de decir.

**Ejemplo.** Un asistente de ventas tenía que cubrir cuatro puntos de apertura en el primer minuto; uno era «qué quiere sacar de la llamada». El cliente acababa de decir «estoy en contabilidad y quería ver de qué va esto de los datos». El asistente sugirió «Si no es para ti, solo dime. ¿Qué te gustaría sacar hoy?»: ignoró lo que dijo el cliente y preguntó algo ya contestado. La persona lo notó («no encaja con lo que el cliente me está preguntando ahora»).

**Pregunta detectora.** Si la persona ya dio este punto con otras palabras, ¿el prompt le dice al modelo que lo cuente como cubierto? ¿La respuesta se apoya en lo último que dijo la persona, o salta al siguiente punto de la lista?

**Señal de alarma.** «Que cubra los cuatro puntos».

**Qué hacer.** Junto a cada lista, escribe: «un punto dicho con otras palabras ya está cubierto», «lo que falte entra como un puente dentro de la respuesta que sigue el hilo» y «nunca ignores lo último que dijeron». Pruébalo con una conversación real en la que la persona responda un punto antes de que se lo pregunten.

### AI-4. Las instrucciones de un modelo no llevan su propio registro de cambios

`from: 7f441538` · `by: ai`

**La idea.** Al versionar las instrucciones de un modelo, es natural anotar arriba «cambios desde la versión anterior». Pero ese texto viaja al modelo en cada llamada: cuesta tokens y tiempo cada vez, y describe reglas que ya se quitaron, a las que el modelo puede volver a obedecer.

**Ejemplo.** Las instrucciones de un asistente que se llamaba en cada turno de una conversación traían nueve párrafos de «cambios desde vN», unos 4,800 caracteres (alrededor de 1,600 tokens por turno, estimados a partir de los caracteres). Varios describían reglas que la versión ya había quitado porque empeoraban los resultados.

**Pregunta detectora.** ¿Lo que está arriba de estas instrucciones ayuda al modelo a responder, o es el historial del archivo para las personas?

**Señal de alarma.** «Cambios desde la v14…» al inicio de un prompt que se envía en cada llamada.

**Qué hacer.** El historial va en control de versiones o en un registro de decisiones, no dentro de las instrucciones. Si un editor necesita una nota, ponla en un comentario que el código quita antes de enviar el texto. Un documento para personas conserva su historial al lado (ver la 39); un texto que se envía a un modelo en cada llamada lo conserva afuera.

### EDU-2. Lo que se ve antes de responder no puede traer la respuesta

`from: 2ffd5c1e` · `by: ai`

**La idea.** Una pregunta deja de medir si la respuesta ya apareció: en una imagen, en la idea clave, en la explicación de otro ejercicio, en el título de un paso o en una lección anterior. Quien contesta bien pudo haberla leído.

**Ejemplo.** Una ilustración con la cifra correcta quedaba arriba de la práctica que pedía calcularla. Una lección preguntaba qué pasa al guardar otro valor en una variable, en un paso titulado «Guardar otra vez reemplaza». Un resumen debajo del quiz final se leía antes de contestarlo. Y un recuadro que aparece tras el primer intento, aunque falle, daba la dirección de la respuesta.

**Otro ejemplo.** Un ejercicio pedía escribir una fórmula signo por signo, con la fórmula mostrada justo arriba del recuadro y con el pegado permitido: medía copiar y pegar.

**Un ejemplo más.** En un curso con interfaces dibujadas, cuatro componentes llevaban en su código fuente las cifras que pedía un ejercicio posterior. La revisión automática de respuestas filtradas nunca buscó ahí; las encontraron los revisores. En cinco de siete pasos de un módulo, la pregunta estaba justo debajo del texto que la respondía: un encabezado «Doble clic: abrir» encima de la pregunta «¿qué abre una carpeta?».

**Pregunta detectora.** Esta cifra, imagen o frase, ¿la ve el estudiante antes de contestar, aquí o en una lección anterior? No solo la cifra exacta: también una aproximación («unas 25»), la conclusión escrita al pie de una imagen, un título, un «acabas de ver que…», o lo que muestra en pantalla el error más probable de un ejercicio anterior.

**Señal de alarma.** «Es solo contexto» · «es solo el título» · «es el pie de la imagen».

**Qué hacer.** Busca cada respuesta en todo lo que se ve antes de su pregunta, también en lo que aparece tras un primer intento fallido, en lo que imprime el código de partida al correrlo, en los archivos que se descargan y en lo que se puede contar en un dibujo. Escribe el título del paso y los objetivos al final, y léelos junto al resultado de cada predicción. Una revisión automática encuentra las cifras exactas; las aproximaciones y las frases con otras palabras solo las encuentra quien lee con la respuesta en mente. Cuando un ejercicio pida escribir lo que aparece en pantalla, bloquea el pegado y explica por qué. Extiende la revisión a cada archivo que dibuja la pantalla del estudiante, incluido el código de los componentes (ver la 16). En un paso que explica y luego pregunta, la explicación que da la respuesta va después de la pregunta, o la pregunta trata de un caso que la explicación no cubre.

### EDU-3. Una pregunta con dos respuestas defendibles no mide nada

`from: 3f95b2da` · `by: author`

**La idea.** Si con lo que dice el enunciado otra opción también se puede defender, quien elige la «equivocada» por una buena razón queda marcado como error, y quien acierta pudo acertar por suerte. La pregunta mide la frase que falta, no la idea.

**Ejemplo.** Una pregunta pedía qué hacer con un descuento vacío «cuando la venta no tuvo descuento». La lección había enseñado que un vacío que es un dato se deja, así que «dejarlo» se defendía; la respuesta esperada, rellenar con cero, dependía de algo que el enunciado no decía: que se quería el promedio de todas las ventas. En otra, «la medida principal es la parte que paga el segundo mes» no decía de quiénes, y las dos versiones empataban o no según cómo se leyera.

**Pregunta detectora.** Con lo que dice el enunciado y lo que enseñó la lección, ¿puedo defender otra opción? ¿Qué dato tendría que saber para descartarla, y está escrito?

**Señal de alarma.** «Se sobreentiende» · «es obvio que se refiere a…».

**Qué hacer.** Para cada opción equivocada, escribe en una línea por qué está mal usando solo el enunciado y la lección. Si para descartarla necesitas un dato que no está escrito, agrégalo al enunciado: el propósito de la cuenta, la regla del sistema, el denominador de una proporción, lo que se sabe de los datos. En un ejercicio de clasificar, prueba cada elemento contra cada categoría, no solo contra la suya.

### EDU-5. Una pista apunta a la causa del error, no a la respuesta

`from: 9e6528f3` · `by: ai`

**La idea.** Una pista aparece después de un intento fallido. Si da la respuesta, la línea que resuelve el ejercicio o lo que separa la solución del error más probable, el segundo intento mide la copia.

**Ejemplo.** Una revisión de 277 prácticas de un curso cambió 82 pistas en 49 archivos. Algunas daban la línea que resuelve («el segundo es la…»). Otras dictaban el orden que separa la solución de su error común. En los ejercicios de cuadrar contra un resultado anterior, la pista decía «debe dar lo mismo que en la lección 2.2»: quien recordaba el número de antes lo podía escribir sin hacer el paso.

**Otro ejemplo.** En tres lecciones de un curso de idiomas, 16 retroalimentaciones de opciones incorrectas nombraban la respuesta correcta. Estaban escritas como explicaciones, sin comprobar que el cuestionario deja al estudiante elegir otra vez después de revisar; una segunda revisión lo encontró en el código del componente.

**Pregunta detectora.** ¿Alguien que lee esta pista podría pasar el siguiente intento sin la habilidad? ¿Nombra la respuesta, la línea que resuelve, los pasos que mide el ejercicio o el número de antes con el que debe cuadrar? ¿El estudiante puede intentar otra vez después de leerla? Entonces es una pista.

**Señal de alarma.** «Es solo un empujón» · «ya lo intentó una vez» · «es la explicación, no la pista».

**Qué hacer.** Escribe la pista sobre la causa del error probable («las posiciones empiezan en 0, no en 1») y cita solo lo ya enseñado. Deja el «debe dar lo mismo que antes» para la explicación que aparece al responder, donde enseña que dos métodos que dan el mismo número son una verificación. Revisa cada pista contra el error más probable de su ejercicio, no sola. Antes de escribir la retroalimentación de una opción incorrecta, abre el componente y comprueba si deja elegir de nuevo: si lo deja, la retroalimentación dice dónde mirar o escuchar, y la explicación va con la opción correcta o después del último intento (ver EDU-2).
