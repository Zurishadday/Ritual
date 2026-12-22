# Cifras y datos

Lo que aplica cuando calculas, mides o muestras un número: tableros, reportes, modelos, métricas.

### 1. «No pude leer» no es «no hay nada»

`from: 854879ca` · `by: ai`

**La idea.** Todo dato tiene tres estados: lo tengo, de verdad no hubo nada, y no sé. Los dos últimos se dibujan igual en una gráfica, como un cero, y significan lo contrario.

**Ejemplo.** Una consulta falla por un permiso vencido y el tablero muestra «0 ventas» en la región. Nadie lo cuestiona: un cero se ve como un dato.

**Otro ejemplo.** Un evaluador de IA de llamadas de venta de práctica dijo que la persona había inventado la historia de un cliente anterior, y puso entre sus hábitos «rellena los huecos con pruebas que no existen». El cliente era real; la historia simplemente no estaba en el manual que leyó el evaluador. Después, otro juez de IA marcó como inventada una cifra que sí estaba en el archivo de perfil de la propia persona, que nunca abrió. En las dos ocasiones la persona tuvo que corregirlo: «no está en mi referencia» se había calificado como «falso».

**Un ejemplo más.** Para redibujar el diálogo de subida de una app en un video tutorial, se revisó un solo cuadro de la grabación de pantalla del usuario. Mostraba una lista de archivos recientes, así que el script decía «no hay botón Examinar». Un segundo después, al hacer clic en una pestaña, apareció el botón. Lo encontró el agente que dibujaba las escenas; si no, el video habría enseñado una ruta que no existe.

**Un cuarto ejemplo.** Un bucle contaba los archivos que cambiaba cada rama con `git diff --name-only <base> $branch`. Una rama tenía el mismo nombre que una carpeta; git se detuvo con «ambiguous argument: both revision and filename», nadie leyó el error, y el conteo decía «0 archivos» para una rama con trabajo reciente. Escrita como `refs/heads/$branch --`, dio 17.

**Un quinto ejemplo.** Una revisión citó un aviso de «próximamente». Solo se buscó en los textos de las lecciones, sin coincidencias, y se le dijo a la persona que quien revisó había visto una versión vieja. La frase la escribe el componente de video cuando falta un archivo: quien revisó había visto exactamente la versión en vivo.

**Pregunta detectora.** El número que voy a mostrar, o el «todo bien» que me voy a creer, ¿podría venir de una consulta que falló, de una tabla vacía, de un permiso denegado o de una salida que no leí completa (ver la 44)? ¿Y lo que voy a llamar falso o ausente solo falta en la fuente o en el momento que leí?

**Señal de alarma.** «Si falla, lo dejo en cero y ya». · «No está en el manual, así que se lo inventó». · «No existe», con base en una sola captura · «0 archivos cambiados» en una rama con commits recientes. · «No está en el contenido, así que vieron una versión vieja».

**Qué hacer.** Si la lectura falla, muestra el error en la propia tarjeta, no un hueco ni un cero. Y un contador que dice «0 problemas» solo se cree si antes encontró un problema que le sembraste a propósito. Las instrucciones de un juez enumeran cada fuente que cuenta y dicen qué hacer con un dato que no aparezca en ninguna: marcarlo como «sin verificar» y preguntar, nunca calificarlo como falso. Un dato que la persona confirma entra de inmediato a la referencia. Marcar lo que no sabes al escribir es la lección 38. Antes de decir que algo no está, mira toda la secuencia alrededor de ese momento (cuadros cada medio segundo, el registro completo, la página después de cargar); si no puedes, escribe «no lo vi en el segundo 30», no «no existe» (ver la 27). En un bucle de comandos, revisa el código de salida de cada llamada, no solo el último, y confirma un 0 de otra forma antes de confiar en él; un nombre que puede significar dos cosas recibe la clave que solo tiene la correcta (lección 2: para git, `refs/heads/<branch>` y `--`). Una frase que alguien cita y que una búsqueda no encuentra se busca en todo lo que construye lo que vio, código y componentes incluidos, o en la página en vivo, antes de decir que vio otra versión (ver la lección 16).

### 2. Dos cosas con el mismo nombre no son la misma cosa

`from: 4113e719` · `by: ai`

**La idea.** «Cliente activo», «fecha», «el jefe», «el umbral»: la misma palabra suele esconder dos definiciones. Cuando dos reportes no cuadran, casi siempre es esto.

**Ejemplo.** «Fecha» puede ser la fecha del evento, la de carga o la de partición. O «el jefe»: el jefe actual de la persona, o el que tenía cuando pasó lo que se está midiendo.

**Otro ejemplo.** Una tabla de campañas tenía la inversión de toda la empresa, pero los ingresos venían de una muestra de una compra por cada cien. Las dos columnas se llamaban «pesos», y el retorno salió negativo en todas las campañas.

**Un ejemplo más.** El costo de algunos subagentes se tomó del conteo de tokens del resumen de cada uno, y salió muy bajo: ese conteo dejaba fuera parte del uso. Sumar el uso de cada respuesta en sus transcripciones dio el costo real. Y un registro decía que un guardia había dejado «23 líneas» cuando había dejado 19 bloques.

**Un cuarto ejemplo.** Un script que publica una nota primero buscaba una ya publicada con el mismo título, y si la encontraba, la marcaba como enviada y borraba su borrador. Dos personas pueden escribir el mismo título: la nota de otra habría ocupado el lugar de esta, y el borrador se habría perdido. De quién es la nota lo dice el autor, no el título.

**Un quinto ejemplo.** Seis scripts de lecciones decían «el portal mezcla el orden de las opciones». Era cierto para el cuestionario, no para el ejercicio de ordenar, que muestra sus tarjetas en el orden en que se escribieron, agrupadas por respuesta, así que se podían adivinar por su posición. Y el ejercicio de ordenar toma el orden escrito como respuesta: los bloques copiados desordenados del script dejaban sin poder terminar a quien armaba bien la oración. Un revisor que leyó el código de cada componente encontró los dos problemas.

**Un sexto ejemplo.** Una cohorte se dividió en dos sesiones semanales, miércoles y sábado. La página de inicio, las tarjetas de opción y el formulario de inscripción decían «Empieza el lunes 14», el día en que se desbloquea el primer módulo, más el horario de cada sesión, pero en ningún lado decían «primera sesión: miércoles 16 / sábado 19». Tuvo que señalarlo el dueño.

**Pregunta detectora.** ¿Hay una regla que es verdad para una de las dos cosas y falsa para la otra? Y si combino dos cifras, ¿vienen del mismo universo, de la misma escala y del mismo periodo? Cuando «el sistema» hace algo: ¿en qué componente, y en sus hermanos? ¿Es la fecha que se muestra la que la persona planea?

**Señal de alarma.** «Es la misma fecha» · «la vista ya lo filtra» · «las dos están en pesos» · «El portal lo mezcla» · «La fecha de inicio ya está en la página».

**Qué hacer.** Dale a cada variante un nombre distinto en el código y en la pantalla, aunque quede feo. Y antes de dividir o restar dos cifras de fuentes distintas, anota de dónde sale cada una: si un resultado sale igual en todos los casos (todas pierden, todas ganan), sospecha de la escala antes que del negocio. Cuando una cifra sale de un campo o de un conteo, lee cómo se calcula (su documentación o su código) y escribe la unidad junto al número: «19 bloques», no «23 líneas». Cuando un nombre es lo que hace coincidir dos registros (un título, una etiqueta), agrega una clave que solo pueda tener el correcto, como su autor o su id, antes de actuar sobre la coincidencia. Para obtener la cifra por otro camino, ver la lección 12. Una frase sobre lo que hace «el sistema» nombra el componente, comprobado en su código («el cuestionario mezcla; el ordenar no»; ver la lección 38). Donde una persona elige entre opciones, cada opción muestra la fecha con la que la persona planea (su primera sesión, no el inicio del curso), tomada del calendario en que corre el sistema, en cada lugar que la ofrece (ver la lección 8). Cuando alguien pregunta por qué ve una fecha, lee su registro antes de cambiarla (ver la lección 38).

### 3. El periodo en curso siempre está incompleto

`from: 23269694` · `by: author`

**La idea.** Un mes que no ha terminado siempre parece peor que uno cerrado. No es una tendencia: es el calendario.

**Ejemplo.** La curva de ventas «cae» en el último punto, que es el mes que va a la mitad.

**Pregunta detectora.** ¿Este cálculo incluye un periodo que todavía no termina?

**Señal de alarma.** «Ya se alcanza a ver la tendencia».

**Qué hacer.** Corta los indicadores al último periodo cerrado, o marca el periodo parcial en pantalla. Y separa los dos relojes: los números del grupo van a mes cerrado, las personas con nombre van al día.

### 4. Un campo que la fuente sobrescribe no es historia

`from: 89a9e01d` · `by: author`

**La idea.** Muchos sistemas guardan solo el valor de hoy. Si construyes una variable «histórica» sobre ese campo, estás midiendo el presente con cara de pasado.

**Ejemplo.** El sistema guarda solo el último jefe de cada persona. Para quien ya se fue, ese jefe quedó congelado, así que «la rotación del equipo de cada jefe» termina midiendo «este equipo ya no existe».

**Pregunta detectora.** ¿Este campo conserva su valor anterior cuando cambia, o lo reemplaza?

**Señal de alarma.** «Ahí está la columna, la uso».

**Qué hacer.** Pregunta a la fuente si el dato es foto o historial antes de usarlo para mirar hacia atrás.

### 5. Un resultado perfecto es una alerta, no un triunfo

`from: 44986978` · `by: author`

**La idea.** Si una variable sola separa casi sin error a los que se fueron de los que se quedaron, lo más probable es que traiga escondido el propio desenlace.

**Ejemplo.** Un modelo mejora de golpe muchísimo. Resulta que una variable vale 1 para todos los que se fueron y 0 para los que siguen, porque la fuente la llena distinto para cada grupo. Otra variante: el modelo aprende en qué año pasó algo, no a quién le pasó.

**Pregunta detectora.** ¿Mi medida de calidad podría subir porque el modelo adivina cuándo pasó algo en vez de a quién?

**Señal de alarma.** «¡Salió casi perfecto!» · «nivelemos por año y listo».

**Qué hacer.** Prueba hacia adelante: entrena con el pasado y evalúa en un periodo posterior. Y antes de normalizar por algo, pregunta si ese algo lo decide el resultado que quieres predecir.

### 12. Que la consulta corra no prueba que el número esté bien

`from: 69c26b3f` · `by: ai`

**La idea.** «No dio error» no es «está bien». Compara contra algo independiente de tu propio cálculo.

**Ejemplo.** Una pregunta de opción múltiple afirmaba que comparar un número con un texto entre comillas da error. En otros motores sí; en el que de verdad usaba la gente, la consulta corría y devolvía filas.

**Otro ejemplo.** Un texto explicaba bien que un bloque con nombre vive solo dentro de su consulta, pero su propio ejemplo daba por hecho que tres consultas separadas lo compartían. Al correrlo, la segunda consulta daba error: la tabla no existía.

**Un ejemplo más.** Se corrieron todos los ejemplos de una página, y aun así tres frases salieron falsas: la explicación de una opción, escrita al final, describía lo que hace una línea que nadie corrió; una regla para leer errores («si dice esto, entonces falta aquello») la contradecía otro paso de la misma página; y la introducción decía que una función «devuelve un resultado» cuando no lo hace.

**Un cuarto ejemplo.** En un módulo de un curso de idiomas, cinco reglas prácticas dadas a los estudiantes, escritas de memoria, fallaban en casos cercanos: «did you hear an *n* at the end?» distinguía *thirteen* de *thirty*, pero *seventy-one* también termina en *n*; «a syllable is added with *-es*» falla con *nurses*, que se escribe con *-s*. Los revisores las encontraron, no el autor.

**Pregunta detectora.** ¿Contra qué, fuera de mi propio código, voy a comprobar este resultado? Y todo lo que el texto dice que hace el sistema, ya sea en un ejemplo, en una regla o en la explicación de una opción, ¿lo corrí en el motor real? Y una regla práctica que le doy a un estudiante: ¿en qué casos cercanos la probé?

**Señal de alarma.** «En mi máquina corre» · «no dio error» · «así funciona, lo acabo de explicar». · «La señal más segura es…»

**Qué hacer.** Reconcilia contra una cifra conocida, el sistema de origen o el periodo anterior. Prueba en el entorno real: con sus permisos, sus librerías y la copia del código que de verdad se ejecuta. Cada afirmación sobre cómo se comporta el sistema se corre una vez antes de escribirla, también la que aparece de paso en un ejemplo o se escribe al final. Si la afirmación es una regla general («solo», «siempre», «nunca»), busca el caso que la rompería y córrelo también: «convertir a entero solo lee enteros» se comprobó con una cadena de texto que tenía decimales, y resultó falsa con un número con decimales. Al decir una fracción («cinco de cada seis»), nombra el todo del que es parte; y un escenario inventado también se revisa: el tamaño, la diferencia y el valor p tienen que cuadrar entre sí. Una regla práctica que das a un estudiante es una comprobación que hará solo: bajo esa regla, escribe tres casos cercanos que no usaste para diseñarla y aplícala a cada uno (ver la lección 13).

### 36. Mide antes de escribir

`from: 7f939dd3` · `by: ai`

**La idea.** Cada cifra de un documento viene de una medición con fecha y fuente, no de la memoria ni de una versión anterior del documento.

**Ejemplo.** Una explicación decía que un error hacía perder «casi uno de cada cinco» boletos. Al medirlo eran más de uno de cada cinco: la frase venía del cálculo mental, no del dato.

**Otro ejemplo.** Un texto decía que un grupo de cohortes «andaba arriba del 50 %»; cinco de las doce quedaban abajo. En otro, la ilustración traía una cuenta hecha a mano que no cuadraba: el porcentaje por el total no daba el resultado dibujado.

**Un tercer ejemplo: el alcance, no la cifra.** En un curso escrito a partir de un archivo de investigación con fuentes citadas, todos los números estaban bien y las frases alrededor de ellos no: «la documentación de dos sistemas describe tres mecanismos» cuando documentaba uno; «ningún artículo lo prohíbe» después de leer dos; una encuesta que preguntó «¿qué haces para mejorar tus probabilidades cuando aplicas?» se resumió como «adapta su currículum a cada empleo»; «nadie lo ha medido» y «no hay ningún estudio» cuando la investigación simplemente no había encontrado ninguno; «las guías coinciden» sin que ninguna guía estuviera entre las fuentes. Cada una se escribió junto a su fuente; los revisores las atraparon una por una.

**Un cuarto ejemplo: lo que dice la fuente en contra.** Un párrafo de un README daba el resultado favorable de una prueba, con todas las cifras bien, mientras el archivo de resultados al que enlazaba decía que en los totales no había diferencia. El mismo día el párrafo se subió al inicio de la página y sus cifras pasaron a imágenes para una publicación, cada vez sin releer el archivo. Un revisor externo lo abrió y llamó al titular una exageración de su propio resultado nulo.

**Un quinto ejemplo: una cifra de otro lado.** En un curso, «la suma está en los miles» se copió de una lección gemela que usaba otra tabla; en la tabla de esta lección era falso. Un costo de generación de voz se dio como número de créditos por un precio por crédito, cuando cada generación se había cobrado a su propia tarifa. Y en un curso, una alumna inventada contó su proyecto final con cifras que no salían de los datos de ese proyecto: quien hizo el proyecto vería números que no son suyos.

**Pregunta detectora.** Este número, o esta comparación («más de mil», «arriba de la mitad», «casi todas»), ¿de qué dato y de qué fecha salió? ¿La frase alrededor de una cifra con fuente dice más que la fuente: más amplia («todas», «ninguna», «solo», «la ley»), más segura, o sobre evidencia que no busqué («nadie lo ha medido», «las guías coinciden»)? ¿Deja fuera lo que la fuente dice en contra?

**Señal de alarma.** «Es la cifra que ya teníamos» · «da más o menos eso» · «se ve que todas pasan» · «eso es lo que dice la fuente, más o menos». · Una afirmación movida a un lugar más visible (el inicio de una página, una gráfica, una publicación) sin releerla contra su fuente.

**Qué hacer.** Antes de escribir una cifra, mídela otra vez y anota junto a ella de qué dato y de qué fecha salió. Las palabras de cantidad («casi», «más de», «la mayoría») son cifras con disfraz: se miden igual. Y si una imagen trae cuentas, que las haga el mismo script que la dibuja. Junto a una afirmación con fuente, copia también el alcance de la fuente: quién lo midió, sobre qué población, cuándo y, en una encuesta, la pregunta que se hizo; una palabra absoluta que la fuente no tiene, se quita. Lo que no encontraste se dice como tuyo («no encontramos ningún estudio»), y una recomendación sin fuente va firmada («recomendamos»). Una cifra copiada de un texto gemelo, o contada por un personaje inventado, se vuelve a medir con los datos de este texto; un costo se suma desde el registro propio de cada elemento, no con una sola tarifa para todos. Una búsqueda limitada a «las principales» y presentada como completa es la lección 16.

### 50. Si dos explicaciones predicen lo mismo, tu ejemplo no elige entre ellas

`from: db3075db` · `by: ai`

**La idea.** Un ejemplo confirma tu explicación solo si la explicación rival daba otro resultado. Si las dos predicen lo mismo, el ejemplo te deja creer la que se te ocurrió primero.

**Ejemplo.** Una lección comparaba subir cinco puntos la primera etapa de un embudo contra subirlos en la última. Ganaba la primera, y el texto decía: «valen más donde hay más visitas». Pero la primera etapa también era la que menos convertía, y esa era la causa: en un embudo donde la primera convierte mejor, gana la última aunque tenga menos visitas. En otro proyecto se culpó a una página de tardar 2.7 s; una prueba que pedía las páginas una por una pasaba aun sin el arreglo, porque la causa real eran cuarenta peticiones al mismo tiempo.

**Otro ejemplo.** Un video de demostración generado decía «funcionó porque primero quitaste los espacios», pero ninguna celda de su hoja de muestra tenía espacios sobrantes: sin quitarlos, el reemplazo daba el mismo resultado. Una revisión lo señaló. Una celda con un espacio al final, que solo coincide después de quitarlo, hizo que los datos mostraran la causa, y ahora un assert en el script que construye la demo falla si deja de mostrarla.

**Un ejemplo más.** El turno de un asistente de IA tardó 16 segundos al inicio de una llamada y 55 al final. Se culpó a la conversación, que se envía completa en cada turno y crece; el mensaje se cortó a la mitad y el tiempo no cambió. En la misma llamada también había crecido la carga de la máquina: un benchmark pesado usaba su procesador. Una corrida posterior, con otro modelo y una máquina más tranquila, tardó 21 segundos constantes, pero cambió dos cosas a la vez, así que todavía no dice cuál fue la causa.

**Pregunta detectora.** ¿Qué otra explicación daría este mismo resultado? ¿Mi ejemplo la descarta? Si se omite el paso al que atribuyo el resultado, ¿cambia? Antes de arreglar una causa que crece con el tiempo: ¿qué más crece en ese mismo tiempo?

**Señal de alarma.** «Los números lo confirman».

**Qué hacer.** Antes de enseñar o reportar por qué pasa algo, escribe la explicación rival y arma un caso donde las dos predigan distinto. Compara partes del mismo tamaño, prueba con otro tamaño de ejemplo y mide una afirmación general en datos simulados antes de escribirla. Si no logras separarlas, di que el ejemplo es compatible con las dos. Cuando el código construye el ejemplo (una demo, un conjunto de datos de muestra), deja en él un assert que falle si la explicación rival daría el mismo resultado. Antes de arreglar, mide cambiando solo la variable sospechosa (el mismo mensaje, largo y corto, en la misma máquina y en el mismo estado), anota qué más estaba corriendo, y vuelve a medir después del arreglo (ver la 34).

### 75. Un ahorro medido en una unidad que no es la que pagas puede ser casi cero

`from: cf5a2f7f` · `by: ai`

**La idea.** Cuando calculas cuánto ahorra un cambio, el número llega en la unidad que tienes a la mano: tokens, peticiones, filas, minutos. Pero la factura está en otra unidad, con descuentos, cachés y costos fijos. Medido en la unidad equivocada, un gran ahorro puede ser pequeño, o incluso un costo si contamos lo que cuesta la alternativa.

**Ejemplo.** Un análisis de una sesión larga con un asistente de IA concluyó: «empezar una sesión nueva pasados los 200 mil tokens ahorraría 76 %». Cada token lo contó igual, pero el 98.7 % eran lecturas de caché, que la lista de precios cobra a cerca de una décima parte. Una sesión nueva también tiene que reconstruir el caché y volver a leer archivos. El número se pasó sin verificar; un revisor independiente lo corrigió. El ahorro real, en dinero, no se midió.

**Pregunta detectora.** ¿En qué unidad se paga esto de verdad, y mi número está en esa unidad? ¿Resté lo que cuesta la alternativa?

**Señal de alarma.** «Ahorra 76 % de los tokens» (o de las peticiones, o de las filas) sin decir cuánto en dinero ni en el límite que importa.

**Qué hacer.** Convierte el ahorro a la unidad que se paga (dinero, el límite del plan, el tiempo de la persona), con sus descuentos y cachés, y resta el costo de la alternativa. Si no puedes convertirlo, dilo: «en tokens; costo sin medir». Sumar un costo desde el precio propio de cada elemento es la lección 36; dos cifras en escalas distintas, la lección 2.

### AI-3. Un modelo afinado también aprende los bordes y el fondo de sus ejemplos

`from: 381ee3d8` · `by: ai`

**La idea.** Un modelo entrenado con ejemplos copia todo lo que esos ejemplos tienen en común, no solo lo que quisiste enseñarle. Si cada clip termina de golpe o trae el mismo ruido de fondo, el modelo genera finales abruptos y ese mismo ruido.

**Ejemplo.** Para clonar una voz, los clips de entrenamiento se cortaron 0.1 s después de la última palabra, y las grabaciones de origen tenían ruido de sala cerca de −48 dB. El modelo afinado terminó cada frase en su última sílaba (−23 dB en la última muestra) y puso ese ruido en todas las frases, incluso con una voz de referencia limpia. El usuario lo escuchó («se corta en seco»); la verificación automática de la transcripción dijo que el texto estaba completo, así que no lo detectó (una revisión de una sola dimensión, ver la 19).

**Pregunta detectora.** Además de lo que quiero enseñar, ¿qué comparten casi todos mis ejemplos: cómo empiezan y terminan, su fondo, su formato? ¿Quiero que el modelo produzca eso también?

**Señal de alarma.** «El texto coincide, así que el conjunto de datos está bien» · «el ruido es leve, el modelo aprende la voz, no la sala».

**Qué hacer.** Mide en el conjunto de datos las mismas propiedades que le exigirás a la salida (en audio: el nivel al final de cada clip, el piso de ruido, la longitud de la cola) y hazlas cumplir como filtros antes de entrenar. Si la salida tiene un defecto que no está en el código, busca primero en los datos.
