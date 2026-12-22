# Prácticas y pruebas

Lo que aplica cuando compruebas algo: pruebas automáticas, validadores, revisiones, calibración.

### 13. Un verificador que nunca vio el error no verifica nada

`from: e893b8c3` · `by: ai`

**La idea.** Una prueba que siempre pasa puede estar rota. La única forma de saberlo es verla fallar contra el error real.

**Ejemplo.** Una prueba que prohibía una palabra solo buscaba la versión en minúsculas; con mayúsculas o con un acento, pasaba.

**Otro ejemplo.** Se sembraron 37 registros duplicados para un ejercicio, y el conteo salió 92: los datos ya traían coincidencias naturales. Lo atrapó una comprobación que, antes de guardar, comparaba el conteo con lo sembrado.

**Un ejemplo más.** Una regla que detectaba código sangrado marcó una línea que empezaba con un texto: el caso que debía pasar no tenía esa forma. Y una prueba de que la comparación de texto funcionaba pasaba aunque la comparación estuviera rota, porque otra revisión rechazaba el error antes.

**Un cuarto ejemplo.** Un clasificador que marca objeciones de venta dio 0 falsas alarmas en 30 frases corrientes de clientes, y ese número se reportó. Al agregar 25 frases de los mismos temas que decían lo contrario (señales de compra como «¿puedo pagar con tarjeta?»), se disparó 7 veces. En otro proyecto, un detector que bajaba las respiraciones de una pista de voz también bajaba la «s» final de algunas palabras: nada en su prueba sonaba a respiración sin serlo.

**Un quinto ejemplo.** Una canalización de narración transcribía cada frase generada y la volvía a generar mientras su similitud con el guion se mantuviera por debajo del 90 %. En un video, 10 de 13 frases se generaron de nuevo cuatro rondas seguidas, minutos cada una en una máquina compartida (la corrida no se cronometró). Quien escuchó comprobó que estaban bien dichas: el transcriptor escribía los nombres y las teclas con letras y números («C2», «Ctrl-D») donde el guion los escribía con palabras, así que toda toma correcta fallaba. La lección 71 es la misma verificación fallando al revés.

**Un sexto ejemplo.** Otra lección de narración entró al mismo tipo de lote, hasta seis tomas por frase, sin probar antes unas pocas. La verificación rechazó 15 de 29 frases en la primera ronda: 12 por un silencio corto al final, no por las palabras, y 3 por números escritos con cifras. Un primer diagnóstico propuso dos tomas, pues casi ninguna toma tardía pasaba; una segunda revisión encontró que esas tomas estaban condenadas por el formato del verificador: con la comparación corregida, reintentar un rechazo de texto pasó en 15 de 18 casos.

**Pregunta detectora.** ¿Probé mi verificación contra el error en las formas en que de verdad aparecería? ¿Y contra los casos correctos que más se parecen al error: el mismo tema, las mismas palabras, el significado contrario? Si reintenta por su cuenta: ¿corrieron antes unos pocos casos difíciles, y los reintentos cambian algo una vez quitadas las falsas alarmas?

**Señal de alarma.** «Ya pasa, así que está bien puesta». · «Cero falsas alarmas, listo». · «Que reintente hasta que pase». · «Tiene seis intentos, algo va a salir».

**Qué hacer.** Calibra con dos casos: uno donde debe encontrar algo y otro donde no debe, y córrela de verdad el día que nace. El caso bueno importa tanto como el malo: un verificador que rechaza lo correcto también está roto, y cuesta más notarlo porque parece estricto. El caso bueno incluye las formas reales de lo correcto, también las que no escribiste tú: otro orden, otro nombre. Construye los más difíciles a propósito: por cada cosa que la comprobación debe atrapar, su gemelo que debe dejar pasar, y reporta las falsas alarmas de esos casos aparte de las fáciles; un cero que sale solo de los casos fáciles no dice nada. Cada comprobación se calibra sola: si otra atrapa el error primero, la tuya nunca se probó. Y una revisión que repite lo que ya leyó no puede fallar (una «segunda corrida» que vuelve a leer el mismo archivo): cámbiala por una conciliación que sí falle si algo está mal. Un verificador que rechaza y reintenta por su cuenta muestra el detalle de su primer rechazo antes de que el ciclo siga: si la diferencia es de forma y no de contenido, normaliza las dos formas en el verificador, agrega ese par como caso que debe pasar, y detén el ciclo después de dos rechazos que muestren la misma diferencia, entregando el caso a una persona (ver la lección 27). Antes de un lote largo con una voz, motor o entrada nuevos, corre tres a cinco de los casos más difíciles y lee sus rechazos; elige el tope de reintentos solo con resultados recalculados después de corregir el verificador (ver la lección 50).

### 14. La sonda no viaja por el canal que investiga

`from: 5c6ecad0` · `by: author`

**La idea.** Si tu verificación pasa por la misma tubería que pudo causar el daño, el daño también la afecta a ella, y responde lo mismo esté bien o mal.

**Ejemplo.** Se buscaba un problema de acentos mandando consultas con acentos por la misma vía que los dañaba.

**Pregunta detectora.** ¿La transformación que investigo también transforma a mi prueba?

**Señal de alarma.** «Lo compruebo mandando otra consulta igual».

**Qué hacer.** Construye la prueba en una forma que el daño no pueda tocar.

### 15. Una prueba que se apaga sola no avisa que se apagó

`from: 86581aad` · `by: author`

**La idea.** Las ramas de «si no encuentro el dato, me salto la prueba» se activan justo cuando el mundo cambia, y dejan de vigilar sin que nadie lo note.

**Ejemplo.** Una prueba ubicaba una tabla por su título y, si no lo encontraba, se saltaba. El título cambió, y la prueba pasó durante semanas sin mirar nada.

**Variante.** Una verificación que se cae con el primer archivo roto deja sin vigilar todos los que venían después. Un validador que truena, en lugar de reportar «esta página no se puede leer, línea 12», apaga la revisión entera.

**Pregunta detectora.** ¿Mi prueba tiene una salida silenciosa que se activa con un cambio legítimo?

**Señal de alarma.** «Si no encuentro el ancla, me salto la prueba».

**Qué hacer.** Si lo que falta es una herramienta, saltarla es honesto. Si lo que falta es el dato vigilado, la prueba debe fallar. Y un archivo que no se puede leer es un hallazgo con su línea, no el fin de la revisión.

### 16. El filtro de tu verificador suele excluir justo lo que importa

`from: 6b66bbff` · `by: ai`

**La idea.** Toda revisión automática filtra lo «relevante», y ese filtro puede dejarla ciega exactamente donde está el problema.

**Ejemplo.** Un auditor de diseño revisaba solo los elementos sin hijos. Los rótulos que había que revisar tenían dentro un ícono de ayuda, así que nunca los vio.

**Otro ejemplo.** Una prueba recorría cada página marcando siempre la primera opción y corriendo cada consulta tal como venía. Pasaba siempre, y nunca comprobó que la respuesta correcta se aceptara.

**Un ejemplo más.** Para decidir si alguien cambió un texto, se ignoraron los espacios. Eso dejó fuera justo el caso de la página que explicaba cómo acomodar ese texto con espacios y saltos de línea. Normalizar también es filtrar. Y una corrida de pruebas para una página «pasó» sin probar nada: el filtro era una expresión regular sobre los nombres de las pruebas, y el título de la página tenía paréntesis, que son caracteres especiales en una expresión regular; el filtro no coincidió con ninguna prueba y no corrió ninguna.

**Un cuarto ejemplo.** Un escaneo de accesibilidad de un aviso de consentimiento se limitó a un id escrito de memoria, que correspondía al encabezado del aviso. Reportó cero problemas para ese encabezado; los botones y la casilla nunca se revisaron. Lo delató solo que, en el mismo script, buscar los botones dentro de ese selector devolvió una lista vacía. En la misma sesión, un filtro de un registro del servidor buscaba la palabra «cron», pero las líneas de ejecuciones programadas imprimen el horario (`*/5 * * * *`): el resultado volvió vacío y casi se leyó como «el trabajo no corrió» (ver la 1).

**Un quinto ejemplo.** Para encontrar qué lecciones de un curso en línea necesitaban una animación explicativa, se le pidió a un agente «de 12 a 20 entradas, por prioridad». Leyó en detalle 24 de 139 lecciones y el resto solo por sus encabezados, y lo dijo en su informe. La lista se entregó como si fuera el análisis, y el dueño tuvo que preguntar por qué faltaba un hueco evidente. Una segunda ronda, sin tope y con nueve agentes que listaban cada archivo que leían completo, encontró 340 conceptos. En otro proyecto, 6 lecciones se redactaron en una carpeta temporal que el validador nunca lee, y llegaron con 5 fallos que él habría detectado.

**Pregunta detectora.** ¿Qué deja fuera mi filtro? Escríbelo antes de creerle al resultado. ¿Y cuántas seleccionó? Cero no es un pase. ¿Lo que seleccionó es lo que quería, y copié el selector de la página o de memoria? ¿Limité un «encuentra todo» a los N primeros, por prioridad?

**Señal de alarma.** «Encontró 48 diferencias, ya tengo la lista» · «la prueba recorre todas» · «la corrida filtrada pasó» · «0 problemas» de un escaneo cuya selección no conté · «revisé X de Y a fondo», dicho sin el total de Y.

**Qué hacer.** Escribe qué deja fuera el filtro y revisa a mano una muestra de lo excluido. Y cuando aprendas que un filtro te dejó ciego, busca los otros filtros parecidos que ya escribiste: una revisión que quitaba todos los espacios del código pegó dos palabras en una, y rechazó código correcto, poco después de que se aprendiera la misma lección con otra normalización. Antes de leer el veredicto de una corrida filtrada, cuenta lo que el filtro seleccionó (`--list`, o el conteo de pruebas que corrió el ejecutor), y filtra por un identificador en lugar de por un nombre: una corrida que no seleccionó nada no tiene veredicto, y sin veredicto se dice «no sé» (ver la 44). Antes de creerle a una revisión acotada, imprime cuántos elementos o líneas tomó y uno de ellos (su etiqueta o su texto), con el selector o la palabra copiados de la página o de una línea de salida real (ver la 29). Una carpeta también es un filtro: un trabajo redactado fuera de la carpeta que lee un validador nunca se validó, así que córrelo allí antes de entregarlo. Y un límite también lo es: para un barrido, pide todo y prioriza después tú mismo; cada agente informa cuántos elementos leyó completos del total, y la cobertura parcial se dice al presentar el resultado, o el resto se reparte entre más agentes. Una búsqueda que no encontró nada en una carpeta no dice nada de las demás (ver la lección 1).

### 17. Que el código compile no es que corra

`from: 2a71a25d` · `by: author`

**La idea.** Un revisor de sintaxis aprueba código que truena al ejecutarse. Una pantalla en blanco con todo «en verde» es el peor fallo posible.

**Ejemplo.** Una página pasaba la revisión de sintaxis y la de tipos. Al abrirla quedaba en blanco: usaba una variable que solo existe en el servidor.

**Pregunta detectora.** Mi prueba, ¿ejecuta el código o solo lo lee?

**Señal de alarma.** «La revisión de sintaxis pasa, el código está bien».

**Qué hacer.** Ten al menos una prueba que ejecute la página o el programa completo.

### 18. Verificar el origen no es verificar lo entregado

`from: 42cc369a` · `by: ai`

**La idea.** Si compruebas X y al usuario le llega Y, derivado de X, entre los dos hay código que nadie está mirando.

**Ejemplo.** Se verificaba que cada resultado publicado fuera correcto, pero a la pantalla viajaba una versión armada a partir de él, que usaba otra regla para los datos faltantes.

**Otro ejemplo.** Un revisor leía el archivo fuente de cada página y lo aprobaba. Una tabla que en el celular se apilaba en tarjetas, y ya no se podía comparar, solo apareció al mirar la página.

**Pregunta detectora.** ¿Alguien comprueba lo que llega a la pantalla, o solo lo que sale de la fuente?

**Señal de alarma.** «Sale de un dato ya verificado» · «el archivo está bien».

**Qué hacer.** Comprueba en el punto donde llega a la persona: la página como se ve, el archivo que descarga, el mensaje que recibe (ver también la 41). Cuándo mirar una pieza nueva, antes de copiarla, es la lección 93.

### 26. Lo que está en producción también se echa a perder

`from: 7b79664a` · `by: author`

**La idea.** Los filtros de calidad suelen revisar lo nuevo. Lo que ya entró se quedó, y sus supuestos envejecen sin que nadie vuelva a preguntar.

**Ejemplo.** Un reporte publicado hacía un año seguía filtrando por una columna que la fuente había dejado de llenar. Mostraba cero, y como «ya estaba validado», nadie volvió a preguntar.

**Pregunta detectora.** Esto que lleva meses corriendo, ¿alguien volvió a verificar sus supuestos después de publicarlo?

**Señal de alarma.** «Eso ya lo validamos cuando se publicó».

**Qué hacer.** Somete a lo que ya está en uso a las mismas pruebas que al candidato nuevo, en cada revisión.

### 28. Quien ejecuta y quien verifica son personas distintas

`from: 0090f5e0` · `by: ai`

**La idea.** Si la misma persona ejecuta y confirma, un error de ejecución se confirma a sí mismo.

**Ejemplo.** Quien escribía cada página tomaba también las capturas de revisión, y solo de los pasos que creía riesgosos. El revisor leía el archivo fuente. Los pasos sin captura no los vio nadie.

**Pregunta detectora.** ¿Quién, además de quien lo hizo, revisó el resultado tal como lo recibe el usuario?

**Señal de alarma.** «Ya lo revisé yo».

**Qué hacer.** Uno ejecuta y el otro comprueba leyendo el resultado. «Ya lo hice» es el aviso de que ya se puede verificar, no la verificación. Y el que verifica no mira por el mismo canal que quien hizo (ver la 14): si los dos leen solo la fuente, ninguno ve la pantalla. Un revisor que aprueba una afirmación sobre una herramienta (qué hace, qué tiene, cómo está configurada) dice qué miró hoy: su ayuda, su configuración o una corrida de ella. Si no lo miró, lo dice, y el trabajo se detiene hasta que alguien lo haga.

### 34. A un hallazgo de QA créele el síntoma y mide la causa

`from: 0a2fe681` · `by: ai`

**La idea.** Un reporte de calidad suele acertar en el síntoma y proponer una causa que es solo una hipótesis. Tampoco lo es la primera suposición de quien lo arregla.

**Ejemplo.** Un reporte pidió arreglar una gráfica que sumaba mal, pero esa gráfica no existía en la pantalla: el dato viajaba sin que nada lo dibujara.

**Otro ejemplo.** En una aplicación web de tres columnas, alguien dijo que el panel derecho se veía apretado y pidió usar los lados. Se quitaron cajas y relleno dentro del panel: su texto pasó de 190 a 231 px de ancho, y la respuesta fue «se ve igual». Su ventana medía 1707 px; la página se detenía en 1280 px y dejaba unos 210 px vacíos a cada lado, y la columna del medio era más ancha que su contenido. Con una página más ancha en pantallas grandes y la columna del medio ajustada a su contenido, el texto llegó a 511 px sin reducir ningún contenido.

**Pregunta detectora.** ¿Puedo reproducir la causa con mi propia medición, o la acepto porque suena bien? ¿La medí como la ve la persona (su pantalla, la página entera), o solo dentro de la pieza que voy a cambiar?

**Señal de alarma.** «El reporte ya dice cuál es la causa» · «voy a quitar algo de relleno» · «se ve igual» después de un arreglo.

**Qué hacer.** Mide antes y después del arreglo. Un arreglo que mejora el síntoma a medias todavía no está cerrado. La queja de una persona que trae su causa («¿por qué veo X? cambió») es lo mismo: lee el registro antes de actuar sobre la causa (ver la lección 38). Cuando alguien diga que algo se ve apretado o pida más espacio, mide su ventana, los márgenes de la página y cada columna antes de tocar nada; toma el espacio de lo que sobra, y da los números de antes y después (ver la lección 87).

### 55. El verde en tu máquina es el veredicto de una sola máquina

`from: f61d172a` · `by: ai`

**La idea.** Una verificación que pasó donde la corriste dice que el trabajo sirve en esa máquina: su sistema, su velocidad, su reloj, su zona horaria, sus nombres de archivo. Donde el trabajo corre de verdad (otro sistema, un servidor, CI, la computadora del usuario), cualquiera de esas cosas puede ser distinta, y la misma verificación puede fallar allí aunque aquí pase.

**Ejemplo.** Una prueba de un resumen pasó en la máquina Windows del desarrollador y se subió, seis commits seguidos. En los corredores de CI con Linux falló siempre: las máquinas eran tan rápidas que registraban una entrada en el mismo milisegundo que la marca que la prueba acababa de escribir, así que «después de la marca» la dejaba fuera. El veredicto local se leía cada vez; el de las otras máquinas estaba en un correo hasta que lo encontró el usuario.

**Otro ejemplo.** Un sitio se construía bien en la carpeta donde se hacía el trabajo y fallaba en la carpeta desde la que se desplegaba, con un error sobre una fuente web. La primera carpeta tenía una caché del compilador de días antes y nunca volvió a bajar la fuente; la otra se construyó desde cero y topó con un error del compilador. Parecía que «la otra carpeta está mal configurada».

**Pregunta detectora.** ¿Dónde va a correr esto de verdad, y mi verificación corrió allí o solo aquí? Si existe un veredicto de allá (CI, un servidor de pruebas, el dispositivo del usuario), ¿lo leí antes de decir que funciona? ¿Corrió desde cero, sin mi caché, como lo corre el despliegue?

**Señal de alarma.** «En mi máquina sí funciona», o un push seguido de la siguiente tarea mientras CI sigue corriendo o está en rojo. Todo lo que depende del tiempo, el orden, la velocidad, las mayúsculas de los nombres de archivo, los separadores de ruta, los finales de línea, el idioma o la zona horaria. El mismo commit pasa en una carpeta y falla en otra.

**Qué hacer.** Nombra las máquinas donde corre el trabajo y consigue un veredicto de cada una: lee CI hasta el final después de cada push (cada job, no solo el primero en verde), corre en el servidor o en una copia de él, o pide el resultado del usuario. Una falla en una de ellas es real aunque aquí nunca aparezca: reprodúcela aquí forzando la diferencia (una fecha fija, un reloj rápido, una ruta sensible a mayúsculas) antes de arreglarla, y arregla el supuesto, no la máquina. Una compilación desde cero es una de esas máquinas: antes de decir que la compilación funciona, córrela sin la caché (en una copia de la carpeta, aparta la caché; nunca borres la de otra persona).

### 71. Una puntuación promedio deja pasar el único error que importa

`from: 2cddfa4e` · `by: ai`

**La idea.** Una verificación que califica toda la salida con un solo promedio (porcentaje de similitud, proporción de palabras correctas, proporción de filas que coinciden) puede aprobar una salida que está mal justo en el elemento que importaba. Cuando casi todo está bien, el promedio se mantiene alto aunque la parte clave esté mal.

**Ejemplo.** Cada frase de una narración con voz sintética se aceptaba transcribiendo el audio y exigiendo al menos 90 % de similitud con el guion. Una frase de prueba traía en mayúsculas el nombre de una función de hoja de cálculo. La voz lo pronunció mal en las dos tomas, y ambas pasaron con 93 % porque las otras catorce palabras estaban bien. El usuario lo notó escuchando. Con la misma aritmética, una frase a la que le faltara la última palabra también pasaría; ese caso no se probó.

**Pregunta detectora.** ¿Mi verificación reduce todo a un solo número? ¿Probé con una salida donde solo falle el elemento clave (un término, la última palabra, un número) y vi que se rechazaba?

**Señal de alarma.** «Pasó con 93 %, está bien» · «un umbral de 90 % ya deja margen para errores chicos».

**Qué hacer.** Antes de confiar en el umbral, arma el caso de un solo error en el lugar que importa y mira si se rechaza (ver la 13). Si no se rechaza, verifica por separado lo que no puede fallar: los términos raros, los números, el final. Y si la entrada trae algo que la herramienta no maneja (siglas, fórmulas, símbolos), conviértelo o recházalo antes de generar.

### 72. Un juez que ya vio sus propios veredictos anteriores ya no es independiente

`from: 851656dd` · `by: ai`

**La idea.** Para comparar dos versiones de algo, un evaluador califica la nueva. Si es el mismo evaluador que calificó la anterior y todavía la tiene en mente (una persona con sus notas, un agente retomado con su historial), su veredicto puede anclarse en lo que ya dijo: confirmar sus propias calificaciones, o ver «mejoras» donde esperaba encontrarlas. Retomarlo también carga toda su historia, lo que cuesta.

**Ejemplo.** Para cada versión de un asistente, se retomaba el mismo agente juez con «califica la nueva como a la anterior». Su contexto creció a unos 450 mil tokens, y cada veredicto nuevo se leía contra sus propios veredictos anteriores. Un revisor independiente lo señaló: la rúbrica y los criterios deben ser los mismos, pero no el juez.

**Pregunta detectora.** ¿Quien califica esta versión ya conoce sus propias calificaciones de la anterior? ¿La comparación depende de su memoria, o de una rúbrica escrita que cualquier juez nuevo puede aplicar?

**Señal de alarma.** «Retomo al mismo juez para que siga consistente».

**Qué hacer.** Escribe la rúbrica y los criterios en un archivo, y para cada versión usa un juez nuevo con un encargo corto que apunte a ese archivo. La consistencia viene de la rúbrica, no de la memoria del juez. Cuando una versión importa mucho, que dos jueces nuevos la califiquen y compara en qué difieren. Mantener separado a quien hizo el trabajo de quien lo revisa es la 28.

### 74. Si la puntuación sale de los mismos casos con los que afinaste, mide qué tan bien los memorizaste

`from: 546bb328` · `by: ai`

**La idea.** Cuando afinas algo (un prompt, unas reglas, unos umbrales) mirando los errores de algunos casos y luego lo mides en esos mismos casos, la puntuación sube aunque no se haya aprendido nada general. Si además pegas en las instrucciones líneas de esos casos como ejemplos, el examen ya trae sus respuestas.

**Ejemplo.** Un asistente de IA se afinó en seis versiones mirando solo dos conversaciones de práctica, y llegó a 92.5 %. Sus instrucciones llevaban, como ejemplos, cuatro líneas tomadas de esas mismas conversaciones. En una conversación que nunca había visto, sacó 64 %. Con un conjunto de diez, de los que cuatro se reservaron solo para medir, la versión siguiente subió en los casos de afinación (de 62 % a 67 %) y no subió en los reservados (de 64.8 % a 60.2 %, en cuatro conversaciones).

**Otro ejemplo.** Un agente corrigió las reglas de patrón que califican las respuestas de texto libre de quien aprende en dos lecciones, y luego escribió 40 frases de control «a ciegas»: las 40 pasaron, y admitió que ya conocía las reglas. Un segundo agente leyó solo lo que ve quien aprende, anotó lo que esperaba antes de abrir las reglas, y escribió 48 frases: 3 eran frases incorrectas que las reglas daban por buenas.

**Pregunta detectora.** ¿Esta puntuación sale de casos que también usé para decidir el cambio, o que viven dentro de las instrucciones como ejemplos? ¿Hay casos reservados que nadie miró mientras afinaba, escritos por alguien que no afinó?

**Señal de alarma.** «Llega a 92 %», medido en los casos de siempre · «Agrego este caso como ejemplo para que lo acierte» · «Todo pasó sin ajustes», dicho por quien acaba de ajustar.

**Qué hacer.** Desde el principio, separa casos para afinar y casos solo para medir, con variedad. Los cambios salen solo del primer conjunto y se quedan solo si la puntuación del segundo sube. Ningún ejemplo de las instrucciones sale de un caso del conjunto; los ejemplos se inventan. Cada vez que miras los casos reservados los gastas un poco: después de varias miradas, construye otros nuevos. Elegir un ajuste con sus muestras extremas es la lección 67; un ejercicio que trae su propia respuesta, la lección EDU-2. Los casos reservados los escribe alguien que no afinó, que anota el resultado esperado de cada uno antes de ver el verificador; si no hay nadie más, pon tiempo y otra tarea de por medio, y dilo al reportar (ver la 28).

### 87. Un caso del conjunto no dice nada del conjunto

`from: e6539178` · `by: ai`

**La idea.** Cuando lo que ve el usuario depende de un atributo suyo (país, idioma, navegador, moneda), probar un solo valor solo demuestra ese valor. Un proveedor puede cubrir algunos valores y dejar otros fuera sin avisar.

**Ejemplo.** Para saber si los compradores de una región verían el pago en su moneda local, se probó un país y mostró su moneda local. La persona preguntó por qué solo ese. Probar los 18 países mostró que 3 seguían viendo la moneda de casa del vendedor: el proveedor de pagos no la convierte a la del comprador. Tuvieron que cobrarles en dólares estadounidenses.

**Pregunta detectora.** ¿De qué atributo del usuario depende este resultado? ¿Probé cada valor que traen mis usuarios, o uno, y di por hechos los demás? ¿Cuáles podría no cubrir el proveedor?

**Señal de alarma.** «Funciona para X, así que funciona para todos».

**Qué hacer.** Haz una lista de los valores que traen tus usuarios, prueba cada uno (o uno por grupo que el proveedor trate distinto) y muestra el resultado como una tabla, valor por valor. La misma verificación entre máquinas es la lección 55, y entre distribuciones de teclado, la 57; un ajuste elegido con una sola muestra es la 67.

### 91. Corre la lista de revisión del revisor antes de llamar al revisor

`from: eab7af38` · `by: ai`

**La idea.** Cuando un revisor caro aplica siempre la misma lista de comprobaciones y la mitad se puede contar (la opción más larga, una palabra que solo tiene la respuesta correcta, una negrita sin cerrar, un ejemplo que repite otra respuesta), un script corre esa mitad antes de llamar al revisor.

**Ejemplo.** Una ronda de revisión de un módulo de 6 lecciones usó 15 agentes y unos 2.6 millones de tokens. La mayoría de los hallazgos obligatorios ya estaban en la lista fija del revisor: una opción correcta 20 % más larga que las demás, el ejemplo de un turno idéntico a una respuesta posterior, una negrita rota. Un script de 100 líneas calibrado con esas versiones atrapa los 3 errores y deja pasar sus arreglos.

**Pregunta detectora.** De lo que va a buscar el revisor, ¿qué puede encontrar primero un script? ¿Lo corrí sobre lo que entrego, en la carpeta donde va a vivir?

**Señal de alarma.** «La revisión va a encontrar eso» · un borrador que nunca pasó por el validador porque «todavía no está en su lugar».

**Qué hacer.** Convierte cada punto contable de la lista del revisor en un script, calíbralo con versiones reales que tenían el error y con sus arreglos, y haz que quien escribe y quien arregla lo corra hasta 0 hallazgos antes de entregar. Que imprima cuántos puntos revisó y falle si son 0. Calibrar una verificación con el error real es la lección 13; una carpeta que el validador no lee es la 16.

### 93. Una pieza nueva se mira funcionando en su primer uso, antes de copiarla a un segundo lugar

`from: 6c13cec7` · `by: ai`

**La idea.** Una pieza nueva (un control, un widget, una plantilla) que se copia a muchos lugares antes de que alguien la haya visto funcionar convierte cada arreglo en trabajo en cada lugar: cada corrección toca todas las copias y obliga a probarlas otra vez. Verla una vez, en su primer uso, como la recibe su lector y en sus estados de éxito y de fallo, cuesta una revisión; verla al final cuesta una ronda completa.

**Ejemplo.** En una noche se construyeron diecisiete widgets interactivos nuevos y se repartieron por todo un producto. Pasaron el linter y las pruebas, pero nadie los había mirado; la revisión visual con capturas se planeaba para el final, todos juntos. Esa revisión encontró veintiún problemas: tablas que perdían sus encabezados en el celular, un mensaje «Listo» que aparecía después de perder, el verde que marca una respuesta correcta usado para colorear una serie de datos corriente, un gráfico de dispersión que subía mientras su texto decía que bajaba. Arreglarlos tocó ochenta páginas y requirió una corrida completa de pruebas más.

**Pregunta detectora.** Esta pieza nueva que se va a reutilizar: ¿alguien la vio como la recibe su lector (en cada vista, con éxito y con fallo) en su primer uso, antes de que entrara a un segundo lugar?

**Señal de alarma.** Varias piezas nuevas que «pasan las pruebas» y nadie ha visto · la revisión visual planeada «al final, todas juntas» · una captura que solo muestra el estado de éxito.

**Qué hacer.** En el primer lugar donde se usa una pieza nueva, captúrala en cada vista que tiene su lector (tamaños de pantalla, clientes, temas) y en su estado de fallo (ver la lección 45), y haz que la revise alguien distinto a quien la escribió (ver la lección 28). Solo entonces cópiala a un segundo lugar. Lo que se repita en esa revisión se vuelve regla de la pieza o una comprobación calibrada con ella (ver la lección 13). Revisar en el punto donde llega a la persona es la lección 18; revisar en el formato que lee el lector, la lección 41; usarla como la usa su usuario, contra lo que sirve, la lección 95.

### 95. Una pieza que funciona aún no es una que su usuario entienda: úsala como quien la usa

`from: 1303fc5e` · `by: ai`

**La idea.** Ver una pieza nueva funcionar (pruebas en verde, capturas sin desbordes, sin hallazgos de accesibilidad) no dice si su usuario sabe qué hacer, si la elección que pide tiene sentido o si se puede ganar sin la habilidad. Solo usarla como la usa su usuario, contra criterios escritos antes, lo dice; y lo que encuentres se le lleva al dueño antes de que lo descubra solo.

**Ejemplo.** Unos cuarenta ejercicios interactivos de un curso pasaron sus pruebas, y sus capturas se revisaron por defectos. El dueño los jugó todos: casi todos eran texto sobre texto; uno pedía elegir etiquetas abstractas y el resultado no explicaba nada; y diez se podían ganar sin la habilidad (cualquier texto se aceptaba, la pareja correcta siempre quedaba enfrente, un control deslizante llegaba al límite que nombraban las instrucciones). El dueño preguntó por qué nadie lo había dicho.

**Pregunta detectora.** ¿Usé esta pieza como la usa su usuario, equivocándome a propósito y acertando, contra una lista escrita de para qué sirve, y le dije al dueño lo que encontré? ¿O solo corrieron las pruebas y las capturas?

**Señal de alarma.** «Las pruebas pasan y las capturas se ven bien» como único reporte sobre piezas que el dueño todavía no ha usado.

**Qué hacer.** Antes de entregar una pieza que el usuario opera, escribe con el dueño para qué sirve (qué hacer se entiende de inmediato, muestra dónde mirar, cada acción tiene respuesta, la elección importa, no se puede ganar sin la habilidad) y úsala contra esa lista, como lo haría su usuario. Entrégale al dueño un diagnóstico pieza por pieza, con veredicto y la captura. Lo que en la lista se pueda contar se vuelve una comprobación automática. Cuándo mirar es la lección 93; revisar una sola propiedad, la lección 19; mirarla como la lee el lector, la lección 41; ganarse sin la habilidad, las lecciones EDU-1, EDU-2 y EDU-4.

### EDU-1. Si la respuesta sale igual sin la habilidad, el ejercicio no la mide

`from: 77f9a23e` · `by: ai`

**La idea.** Un ejercicio comprueba una habilidad solo si quien se la salta obtiene otro resultado. Si el punto de partida, un ejemplo o un atajo ya dan la respuesta correcta, el ejercicio aprueba a todos. Es la lección 13 aplicada a ejercicios: una revisión vale algo solo después de verla rechazar el error.

**Ejemplo.** Una práctica pedía la compra más grande del verano, con un filtro de fechas. La más grande de toda la tabla también era del verano: sin el filtro salía el mismo número, y el ejercicio la aceptaba. Otra exigía que el código tuviera un `=`, y pasaba con el resultado tecleado a mano, `total = 1945`. La revisión miraba la letra, no la habilidad.

**Otro ejemplo.** Una práctica hecha en una hoja de cálculo pedía a los estudiantes configurar la región, importar un CSV y escribir cuántas unidades tenía de un producto. La cuenta era un número entero guardado en el archivo: un editor de texto plano lo mostraba sin importar nada ni configurar la región. Se reemplazó por unidades multiplicadas por un precio con punto decimal, que solo da el número esperado si la hoja interpreta bien ese decimal. En el mismo curso, un ejercicio para ordenar archivos por su extensión se podía resolver solo con los nombres de los archivos.

**Un ejemplo más.** En un curso con interfaces dibujadas (un navegador, una bandeja de correo, una hoja de cálculo), los ejercicios revisaban solo el estado final, y otros caminos llegaban a él. Cerrar la lección y quedarse en la otra pestaña pasó «cambiar de pestaña»; reabrir otra pestaña pasó «reabrir la lección»; borrar la celda y arrastrar el controlador de relleno pasó «copiar la fórmula». Y un contador contó dos veces un correo falso cuando se reportó y después se borró.

**Un cuarto ejemplo.** En un minijuego donde quien aprende arma preguntas en inglés a partir de una petición en su propio idioma, las cuatro peticiones de «hábito» usaban la palabra «usually» y las cuatro de «ahora mismo» usaban la palabra «now». La regla «usually → does, now → is» ganaba cada ronda sin distinguir un hábito de una acción que pasa ahora. Lo atrapó un revisor; la prueba de respuestas al azar no, porque medía el orden de las fichas, no esta estrategia.

**Un quinto ejemplo.** En una demostración de un ejercicio de «¿sube, baja o igual?», cada flecha incorrecta se volvía gris y las demás seguían activas. El dueño presionó una, luego otra, y dijo que cualquiera encontraría la correcta presionando todas. Otros cuatro ejercicios ya publicados (un chat de opción múltiple, un rompecabezas de eliminación, clasificar en montones, soltar en cajas) funcionaban igual, y un revisor de la demostración no lo había marcado.

**Pregunta detectora.** ¿Qué resultado obtiene quien omite lo que enseño, quien entrega el ejercicio sin tocarlo, o quien toca cada opción una por una? ¿Es distinto del correcto? ¿Elegí un caso donde los dos cálculos coinciden por casualidad (el primer grupo, el primer paso, el total)? ¿Una sola palabra de la consigna lo delata?

**Señal de alarma.** «Con la respuesta correcta da el número, ya funciona» · «De todos modos van a hacer la configuración» · «La pista de la consigna lo deja claro» · Una opción incorrecta que se vuelve gris y deja las demás activas · un conteo de errores que solo guarda el sistema.

**Qué hacer.** Resuelve cada ejercicio tres veces: sin tocarlo, con el error más probable y bien. Solo la tercera debe pasar. Prueba en todos la misma lista de atajos: el número tecleado, el código de partida con la respuesta agregada al final, el síntoma corregido a mano en lugar de la causa, la palabra exigida usada vacía, y una corrida con la memoria de un intento anterior. Deja la tolerancia más chica que la distancia entre la respuesta y el error probable, y escribe tres formas correctas que usaría un estudiante, para no rechazar lo que está bien. Cuando la práctica ocurre en otra herramienta y solo vuelve un número tecleado, pide uno que aparezca solo después del paso enseñado (un cálculo al que afecta la configuración), no un valor guardado en el archivo, y agrega «la configuración omitida» a los atajos. En un ejercicio de ordenar, mantén igual todo excepto la función que se enseña. En una interfaz dibujada, revisa el camino, no solo el estado final: la acción enseñada tiene que ocurrir, así que cerrar la pestaña de la lección no debe contar como cambiar de pestaña. Y cuenta cada elemento una sola vez, pase lo que pase después. Agrega a los atajos «una regla que lee solo la palabra clave»: cada tipo de respuesta tiene al menos una consigna sin su palabra clave habitual, con el significado dicho de otra forma, y una prueba falla si todas las consignas de un tipo comparten otra vez una palabra clave (contar un patrón en todo el conjunto es la lección EDU-4). Agrega también «cada opción presionada una por una»: donde el ejercicio mide, quien aprende elige, confirma y tiene un intento por cada pregunta; si falla, se muestra qué pasó junto a lo que eligió, con el porqué, y se pasa a la siguiente, terminando con «N de M correctas» (lo que dice esa retroalimentación es la lección EDU-5). Una prueba comprueba que, después de confirmar, las otras opciones ya no se pueden presionar, y se vio fallar con el componente anterior.

### EDU-4. Si adivinas la correcta por su lugar, su largo o su aspecto, el quiz mide la suerte

`from: 538c38d7` · `by: ai`

**La idea.** Cada pregunta puede estar bien sola y el conjunto delatar la respuesta: la correcta es siempre la segunda, siempre la más larga, siempre la de largo medio o la única con un botón. Los estudiantes notan los patrones antes que quien escribe.

**Ejemplo.** En el quiz de cierre de un módulo, la correcta era la segunda opción en seis de siete preguntas. En todo un curso, la correcta era la más larga en el 55 % de las preguntas, cuando al azar, con tres opciones, toca una de cada tres. Después de emparejar los largos a mano, la correcta quedó como la más corta en seis de siete preguntas de una lección, y en medio en todas las de tres lecciones seguidas.

**Otro ejemplo.** En un buzón de correo dibujado, solo los correos falsos tenían un botón de reportar, así que los estudiantes reportaban sin leer el remitente. En una pregunta de «toca la captura correcta», la captura correcta era la única con contenido: las otras dos eran bloques de color.

**Un ejemplo más.** En una lección de idiomas para principiantes, los estudiantes ponían piezas en orden: `Thank you,` · `Name.` · `You're` · `in.`. La única mayúscula iba primero y el único punto al final, así que el orden se armaba sin leer una palabra. La misma frase también había aparecido palabra por palabra antes en la lección (lección EDU-2). Las piezas se pasaron a minúsculas y sin puntuación, alrededor del nombre del propio estudiante.

**Pregunta detectora.** Si leo solo el lugar, el largo y el aspecto de las opciones, sin el texto, ¿adivino la correcta más de una vez de cada tres? En un ejercicio de ordenar, ¿las mayúsculas o la puntuación delatan el orden?

**Señal de alarma.** «Revisé cada pregunta y todas están bien».

**Qué hacer.** Baraja las opciones al mostrarlas, con un orden que no salga de dónde se escribió la correcta. Mide la más larga, la más corta y la de en medio por archivo, y junta por módulo los archivos chicos, para que unas pocas preguntas no escondan el patrón. Lee el conteo contra lo que pediste: emparejar a mano puede mover la pista en lugar de quitarla. Da a cada opción los mismos controles (cada correo tiene un enlace y un botón), y dibuja las opciones incorrectas tan creíbles como la correcta. Las piezas de un ejercicio de ordenar van en minúsculas y sin puntuación, con una combinación que no se haya escrito antes en la lección.
