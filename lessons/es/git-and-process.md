# Git y proceso

Lo que aplica cuando guardas, cierras, entregas o coordinas: commits, estados, pendientes, trabajo en paralelo.

### 8. Enumera a los consumidores, no los recuerdes

`from: 9aa0b62b` · `by: ai`

**La idea.** Cuando cambias un dato que otros leen por su nombre, la lista de quién lo lee tiene que estar escrita. La memoria siempre deja uno fuera.

**Ejemplo.** Se actualizaron las etiquetas de tres pantallas tras cambiar un modelo. La cuarta, que nadie recordaba, siguió ofreciendo opciones del modelo anterior.

**Otro ejemplo.** Al escribir un capítulo se afirmó de memoria que el lector ya conocía tres funciones de un capítulo anterior. Una búsqueda mostró que ese capítulo enseñaba solo una, y que otro ya había explicado el tema que se presentaba como nuevo.

**Un ejemplo más.** Un cambio se guardó con la lista de archivos escrita de memoria, y quedó fuera uno: el que hacía funcionar lo nuevo. Lo mostró la lista de cambios pendientes, revisada después. Otra vez, un commit decía que una copia de algunos archivos estaba «al día» mientras faltaban tres de ellos; lo encontró otra persona revisora.

**Un cuarto ejemplo.** Una conversación entera trataba de la página de inicio de un sitio. Llegó una captura de una lista de bloques del programa con «mejora esto». Buscar el texto de la lista solo encontró el archivo de la página de un evento pasado: la página de inicio no contenía el texto, lo importaba desde ese archivo. La página del evento se cambió y publicó, y la de inicio quedó como estaba. La persona: «esto era para la página de inicio; ese evento ya pasó hace mucho». Buscar quién importaba la lista habría mostrado la página de inicio de inmediato.

**Pregunta detectora.** ¿De dónde saqué la lista de quién usa esto: de una búsqueda o de acordarme? Un texto que la persona señala: ¿qué pantallas lo muestran, y de cuál estamos hablando?

**Señal de alarma.** «Ya cubrí los tres lugares donde se usa» · «eso ya lo vieron» · «ya agregué todo» · Una búsqueda que encuentra el texto en un archivo, y no es la pantalla de la conversación.

**Qué hacer.** Mantén un mapa escrito de impactos por tipo de cambio. Recórrelo completo diciendo «cambia» o «no aplica porque…», y si el cambio crea un consumidor nuevo, agrégalo en el mismo cambio. Antes de citar, copia de la fuente citada la frase que afirmas: lo que se dice que otro hizo o vio también se comprueba. Antes de escribir que una copia está «completa» o «al día», compara la lista de lo que debería tener con la lista de lo que tiene. Cuando la persona señala algo («esto», una captura), las pantallas que importan su texto son sus lectores: busca quién usa el texto, no solo dónde está escrito; abre la pantalla de la que trata la conversación y mira ahí el elemento antes de cambiarlo, y pregunta si encajan dos (ver las lecciones 41 y 38).

### 9. Un estado vive en varios registros: muévelos juntos

`from: 24d370c2` · `by: ai`

**La idea.** Cerrar un pendiente suele implicar tres lugares: el registro de pendientes, la prueba que lo vigila y el documento que lo describe. Si mueves uno, los otros contradicen.

**Ejemplo.** Un pendiente se marcó como cerrado en la lista, pero la prueba que lo vigilaba seguía marcada como «se espera que falle» y el documento lo describía como abierto. Tres lugares, tres versiones.

**Otro ejemplo.** Un cuadro de texto se llenó con dictado por voz, que guardaba el texto en una variable aparte, y el botón de enviar mandaba esa variable. La persona borró a mano la primera mitad mientras seguía dictando, y se envió todo el texto, con la parte borrada incluida. Después, al enviar se vaciaba el cuadro pero no la variable, así que el siguiente dictado empezaba con el mensaje anterior.

**Un ejemplo más.** Un cuadro de confirmación preguntaba si se publicaba un texto, y mostraba el borrador guardado como vista previa. El script que publicaba armaba su propio cuerpo a partir de ese borrador: un prefijo en el título, campos que el borrador no tenía. La persona habría dicho que sí a un texto que no era el que salía; un revisor lo atrapó antes del primer uso, y ahora la vista previa sale de la misma función que publica.

**Un cuarto ejemplo.** Para guardar tres claves de API, a una persona le dieron solo el comando del entorno de pruebas. Las claves quedaron solo ahí, y tuvo que volver a la página del proveedor para copiarlas otra vez para producción.

**Pregunta detectora.** ¿Qué otros lugares afirman este estado? Nómbralos antes de guardar. ¿Y lo que envío o guardo: sale de la copia que ve la persona, o de una que se guarda aparte? Un valor que me da la persona: ¿a cuántos lugares llega?

**Señal de alarma.** «Luego actualizo el otro lado» · «La variable ya tiene el texto, enviaré eso» · «Primero staging, producción después».

**Qué hacer.** La unidad de trabajo es el conjunto completo, en el mismo cambio. Lo que se envía o se guarda sale de lo que la persona ve, y cada envío o reinicio limpia todas las copias a la vez, en una sola línea de código. Un valor que va a varios entornos recibe todos sus comandos juntos, mientras la persona tiene el valor a la vista.

### 30. Explica antes de hacer y espera el sí

`from: a2c8ffe9` · `by: ai`

**La idea.** Avanzar rápido en la dirección equivocada no es avanzar.

**Ejemplo.** Se reorganizó la estructura de carpetas de un proyecto entero sin avisar. El cambio era correcto en sí mismo y se deshizo completo, porque otra persona ya había decidido esa estructura por razones que no estaban en el código.

**Otro ejemplo.** Se le pidió a una persona que eligiera entre apagar por defecto una revisión automática o dejarla encendida. La pregunta solo daba las ventajas, y llamaba a la revisión por su nombre en el código. Dijo que sí; se hizo y se publicó. Luego preguntó qué podía perjudicar, y pasaron cuatro explicaciones más antes de que pudiera decir qué se había apagado.

**Pregunta detectora.** ¿Este bloque es grande, difícil de deshacer o cambia algo que otra persona ya decidió? Si sí, explica y espera. Si no, di qué harás y sigue: pedir permiso para cada paso también cuesta. Cuando pido un sí: ¿dije, con sus palabras, qué podría salir mal?

**Señal de alarma.** «Ya sé lo que quiere» · «Opción 1 (recomendada)» cuando solo se listan sus ventajas.

**Qué hacer.** Antes de cada bloque de trabajo grande, explica en lenguaje sencillo qué harás y por qué, y espera la confirmación. Cuando ofrezcas opciones, da a cada una una línea sobre lo que podría salir mal y qué tan fácil es deshacerla, y nombra las cosas por lo que hacen, no por su nombre en el código. Si la respuesta es una pregunta, la decisión todavía no está tomada.

### 35. Una lista de pendientes escrita de paso envejece

`from: 6deec922` · `by: author`

**La idea.** Lo que anotaste «para después» mientras hacías otra cosa puede ya no existir, o haber sido una decisión deliberada.

**Ejemplo.** Una nota decía «quitar el filtro de fechas». Cuando por fin se trabajó, el filtro ya era una decisión escrita del equipo, y quitarlo rompió un reporte.

**Pregunta detectora.** ¿Medí hoy este pendiente, o lo voy a trabajar solo porque está escrito?

**Señal de alarma.** «Estaba en la lista».

**Qué hacer.** Antes de trabajar un pendiente, mídelo hoy y busca si alguna decisión escrita dice que se quedó así a propósito.

### 40. El registro dice qué quedó y por qué, no la crónica de tropiezos

`from: 8309d6b7` · `by: author`

**La idea.** Un historial de cambios sirve para entender el producto, no para narrar los errores ya resueltos de quien lo hizo.

**Ejemplo.** Un historial decía «se intentó A y falló; se intentó B y falló; quedó C». Quien lo leía meses después solo necesitaba C y su razón, y tuvo que leer tres párrafos para encontrarla.

**Pregunta detectora.** Esta línea, ¿le sirve a alguien para entender el producto o para no repetir un error, o solo cuenta lo que me pasó?

**Señal de alarma.** «Que quede constancia de todo lo que pasó».

**Qué hacer.** Escribe el estado final y su razón. Lo que se intentó y falló solo entra si enseña algo que alguien necesita para no repetirlo.

### 47. Lo que se trabaja en paralelo se cruza en lo compartido

`from: ab294366` · `by: ai`

**La idea.** Cuando varias personas trabajan a la vez, cada una ve bien su pieza. Lo que comparten (las pruebas, los datos, los documentos de todo el proyecto) junta sus cambios: nombres que chocan, copias que se quedan atrás, pruebas que leen el trabajo a medias de otra persona. Integrar es un trabajo, no un pegado.

**Ejemplo.** Cuatro personas escribían cada una una pieza al mismo tiempo y dejaban lo compartido como entrega. Al integrar, dos entregas usaban un nombre que ya existía en la prueba común, y la prueba dejó de correr. Otra prueba guardaba una copia de lo que revisaba: la pieza cambió y la copia no. Una corrida de pruebas falló por una imagen que otra persona todavía estaba dibujando. Y al final no se podía guardar cada pieza por separado: los archivos compartidos ya traían cambios de todos.

**Otro ejemplo.** Dos conversaciones trabajaban en la misma carpeta, que comparte más que archivos: una rama activa, una salida de compilación y un puerto del servidor de pruebas. Una conversación cambió la carpeta a otra rama; el siguiente commit de la otra cayó en esa rama, y su push a main dijo «everything up to date» sin subir nada. Al volver la carpeta a main, arrastró los cambios sin confirmar de la primera conversación.

**Un ejemplo más.** Las pruebas de una rama daban «404» en una página nueva que sí existía. El puerto de pruebas, fijado en la configuración, lo tenía el servidor de la carpeta principal, que corría sus propias pruebas; esperar no lo liberaba. La solución fue un puerto que cada carpeta puede elegir con una variable de entorno, con el habitual como valor por defecto.

**Un cuarto ejemplo.** Seis lecciones de una misma historia se escribieron a la vez, y cada autor decidió de memoria qué tenía o hacía un personaje. Una dijo que un personaje «no tiene martillo» después de que la lección anterior la hacía buscarlo en su caja de herramientas; otra tenía a un personaje demasiado cansado para remar, y un cuestionario cuya respuesta correcta era que él remó. Los revisores encontraron ambas como preguntas de cuestionario con dos respuestas defendibles. En el mismo tipo de trabajo, 6 agentes dibujaron a la vez las ilustraciones de un módulo, cada uno inventando sus propias convenciones: el contorno de un personaje salió punteado, mientras la leyenda de una lección decía que lo punteado significa flecha. Y un curso nuevo que reutilizó módulos de otro le puso a su mentor el nombre de un personaje que ya tenía uno de los módulos reutilizados.

**Pregunta detectora.** ¿Qué tocan dos piezas a la vez (un archivo, datos compartidos), y quién lo integra? ¿Mi prueba lee el trabajo a medias de otra persona? ¿Qué rama tiene esta carpeta antes del commit, y quién más la usa? ¿Qué recurso fijo (un puerto, una base de datos) siguen compartiendo las copias separadas?

**Señal de alarma.** «Cada quien probó lo suyo» · «la falla es de otra pieza» · «cada uno toca archivos distintos, no chocan» · «da 404, pero en mi navegador carga» · «cada uno tiene su propia lección, luego unificamos».

**Qué hacer.** Que lo compartido lo integre una sola persona, con un paso que se detenga si un nombre choca. Que las pruebas lean el original, no una copia. Corre las pruebas completas cuando todos terminen, o sin las piezas que siguen cambiando, y di cuáles quedaron fuera. Y guarda juntas las piezas que comparten archivos, para que cada versión guardada funcione completa. Dale a cada sesión su propia carpeta (`git worktree`), lee `git status -sb` antes de cada commit, y después de un push revisa que la rama remota tenga el commit. Las carpetas separadas siguen compartiendo lo que fija la configuración: haz que cada recurso fijo se pueda elegir con una variable, con el valor habitual por defecto, y cuando una prueba falle con «not found», averigua quién ocupa el puerto antes de tocar el código (ver la lección 27). Lo que las piezas comparten sin ser un archivo (los datos de una historia, una leyenda, los nombres ya tomados) va en una hoja escrita antes de dividir el trabajo: cada autor la lee primero y agrega lo que crea, y antes de usar un nombre lo busca ahí y en cada parte prestada (ver la lección 6).

### 65. Una regla sobre cómo trabajar no tiene excepción para los pasos chicos

`from: 1f76d0cd` · `by: ai`

**La idea.** Una instrucción permanente sobre cómo trabajar (quién hace qué, dónde corre, con qué herramienta) no tiene excepción por tamaño. «Es solo una revisión rápida» es justo el caso que la regla quería cubrir.

**Ejemplo.** El usuario había pedido, y estaba guardado en la memoria, que todo el trabajo mecánico (instalar, correr scripts, transcribir) fuera a un subagente de modelo más barato, y que el modelo principal solo razonara. Ante tres archivos de audio largos, el modelo principal escribió y corrió él mismo una transcripción de muestra «para ver qué contenían»; falló por una biblioteca que faltaba, lo reintentó, y el usuario lo detuvo para recordarle la regla.

**Pregunta detectora.** Antes del primer comando de una petición: ¿hay una regla permanente (memoria, instrucciones del proyecto, lo que dijo el usuario) sobre quién hace este tipo de paso, o cómo? ¿Me la estoy saltando porque el paso es «chico»?

**Señal de alarma.** «Primero le echo un vistazo y luego lo delego» · «esto es muy corto como para delegarlo».

**Qué hacer.** Clasifica el paso por su tipo, no por su tamaño: si es mecánico, va como dice la regla desde el primer comando. Si una excepción de verdad tiene sentido, dilo antes de hacerla y deja que el usuario decida.

### 70. Un encargo abierto deriva hacia lo más fácil de criticar: el objetivo y el alcance van en el encargo

`from: c5a61b04` · `by: ai`

**La idea.** Cuando le preguntas a un revisor (una persona o un agente) «¿qué nos falta?» o «¿dónde está la mayor palanca?», responde lo que se ve o se critica más fácil desde donde está, no lo que querías mejorar. Si el objetivo solo vive en tu cabeza, el revisor no tiene manera de saber que lo dejó fuera.

**Ejemplo.** El dueño de un asistente en vivo para llamadas de venta quería mejorar lo que dice el vendedor durante la llamada. Se lanzaron cuatro revisiones con la pregunta abierta «¿dónde está la mayor palanca para vender más?». Tres se fueron a lo que pasa antes y después de la llamada (agendar, dar seguimiento, cobros): consejo válido, pero no lo que se buscaba. El dueño lo dijo: se enfocaron en todo menos en lo que el dueño quería mejorar. Una segunda ronda, con el alcance escrito («solo lo que se dice dentro de la llamada; nada sobre el embudo ni el seguimiento»), trajo justo lo que faltaba.

**Pregunta detectora.** Si este revisor me trae diez ideas excelentes sobre otra cosa, ¿mi encargo lo habría evitado? ¿Escribí qué queda fuera?

**Señal de alarma.** «Les doy total libertad para que vean lo que no hemos visto».

**Qué hacer.** Escribe en el encargo el objetivo de quien pidió el trabajo, con sus palabras, más una línea con lo que queda fuera. Si quieres libertad para encontrar puntos ciegos, concédela dentro de ese alcance, y deja una sola línea para lo que encuentren fuera de él. Decirle al encargo dónde vive cada dato del negocio es la lección 6; un «encuentra todo» convertido en «los N principales» es la lección 16.

### 76. Una aprobación cubre la pieza para la que se dio

`from: 66dc161d` · `by: ai`

**La idea.** El «sí» de un dueño aprueba una pieza, con su función y su público. Llevar ese texto o ese patrón a otra pieza con otra función no lo aprueba: pregunta, o decide de nuevo a partir de las referencias de esa pieza.

**Ejemplo.** Una página de registro para una clase gratuita (una página de anuncio: una sola acción, sin menú, el experto arriba) y el titular de una página de ventas estaban aprobados. Al armar la página principal del sitio, se copiaron los dos «porque ya estaban aprobados». El dueño lo rechazó: la aprobación era solo para la página de la clase. Una página principal necesita navegación, la lista de lo que ofrece el sitio y una entrada para quienes ya están inscritos.

**Pregunta detectora.** ¿Qué estoy reutilizando: para qué pieza se aprobó, y esta tiene la misma función y el mismo público?

**Señal de alarma.** «Esto ya estaba aprobado».

**Qué hacer.** Antes de reutilizar un texto o un patrón aprobado, di para qué pieza se aprobó. Si la pieza nueva tiene otra función, trata la reutilización como una propuesta: decide a partir de las referencias de esa pieza y di en una línea qué reutilizas y por qué. Pregunta solo lo que le toca al dueño (datos, precios, promesas).

### 92. Lo que el dueño aprueba en la conversación se anota como tarea el mismo día

`from: 2ed94491` · `by: ai`

**La idea.** Cuando el dueño dice que sí a algo para construir (una demo, un boceto, «sí, así», con qué frecuencia debe aparecer cada pieza), eso es un acuerdo, no una idea de paso. Si no se anota como tarea, con lo que demuestra que está terminada, el trabajo se desvía hacia lo que quedó escrito y el acuerdo se pierde sin que nadie decida soltarlo. Un documento aprobado (un temario, un plan, un estándar de producción) también es un acuerdo, sin importar el día en que se aprobó.

**Ejemplo.** En una ronda, el dueño aprobó con demos clicables cinco rediseños de ejercicios que ya existían en un curso (una pregunta de opción múltiple que hace un personaje que reacciona, una predicción mostrada como tarjetas grandes con una ficha, un ejercicio de ordenar como mazo de cartas, un arrastrar a cajas más visual, y un «?» con un ejemplo de cómo se juega cada juego), y acordó que el ejercicio de predicción apareciera en solo una lección de cada tres del curso. El brief escrito solo cubría acortar las lecciones del curso y los juegos nuevos. Se acortaron y publicaron 140 lecciones del curso, y el dueño encontró los ejercicios viejos en producción: ninguno de los cinco rediseños se construyó, y el ejercicio de predicción estaba en 81 lugares.

**Otro ejemplo.** Al preguntar qué seguía en un curso, la respuesta salió del registro de avance: aprobar videos, tomar fotos, publicar. El temario aprobado once días antes terminaba con un módulo de búsqueda de empleo que nunca se construyó, y el estándar de producción exigía una lectura guiada en cada lección, que solo 2 de 88 tenían. Quien aprobó tuvo que preguntar dos veces para que salieran.

**Pregunta detectora.** ¿A qué le dijo que sí el dueño en esta conversación, y dónde está anotado cada uno como tarea? Antes de cerrar o publicar: ¿está hecho cada uno, o dicho como pendiente? Si preguntan qué sigue: ¿conté lo que existe contra cada documento aprobado, o solo leí el registro?

**Señal de alarma.** Un brief o un registro de avance que no nombra algo que el dueño aprobó · un «hecho» verificado solo contra el brief escrito, no contra la conversación · un «qué sigue» que solo nombra los pendientes de quien aprueba.

**Qué hacer.** El día que el dueño aprueba algo para construir, anótalo en el registro de avance como tarea, con la propiedad que lo demuestra terminado («página de pago: un solo paso, primero la tarjeta guardada; listo cuando se vea como el boceto aprobado en la dirección real», ver la lección 86). Un brief para quien construye lleva cada una de esas tareas (ver la lección 70). Antes de publicar, repasa uno por uno los acuerdos de la conversación, desde la conversación y no de memoria (ver la lección 8), y marca cada uno como hecho, pendiente o descartado por el dueño. Un ítem escrito que quedó viejo es la lección 35; lo que cubre una aprobación es la lección 76. Si preguntan qué sigue, enumera las piezas de cada documento aprobado y cuenta cuántas existen hoy; lo que falte va primero en la respuesta, con la fecha en que se aprobó.

### 100. Desplegar sube solo lo que hay en la carpeta de compilación: los archivos fuera de git necesitan su propia subida y comprobación

`from: 795610c8` · `by: ai`

**La idea.** Un despliegue empaqueta lo que haya en la carpeta desde la que corre. Los archivos que se guardan fuera de git (videos, audios, imágenes generadas, datos) viven en una sola máquina y tienen su propia ruta de subida. Si nadie los sube ni los comprueba en el sitio en vivo, el sitio sale sin ellos y nadie lo nota hasta que lo nota un usuario.

**Ejemplo.** Se desplegó un curso y la persona que lo encargó confirmó «sí, lo veo» al abrir sus páginas. Sus 64 videos vivían solo en la carpeta de una rama: nunca se subieron al almacenamiento de videos, y el despliegue se empaquetó desde otra carpeta que no los tenía. Cada video mostraba un marcador de «próximamente», y una persona revisora externa criticó el curso sin haber visto ninguno.

**Pregunta detectora.** ¿Qué ve el usuario que no está en git (videos, audios, imágenes generadas, datos)? ¿La carpeta que empaqueta el despliegue tiene cada uno de esos archivos, y abrí uno de cada tipo en el sitio en vivo, o solo vi cargar las páginas?

**Señal de alarma.** «Ya está en vivo» dicho porque las rutas responden 200, sin haber reproducido un video ni abierto un archivo de los tipos que no están en git.

**Qué hacer.** Antes de desplegar, enlista lo que no está en git, qué carpeta lo guarda y el comando que lo sube, y asegúrate de que la carpeta que empaqueta tenga esos archivos (ver las lecciones 47 y 79). Después de desplegar, abre una página de cada tipo nuevo en el sitio en vivo y confirma que el recurso carga, no el marcador (ver las lecciones 18 y 86). Si algo no se subió, dilo en el mismo mensaje que dice que ya está en vivo. Una advertencia en el paso de empaquetado que liste las páginas publicadas cuyo recurso falta lo atrapa antes de que alguien lo vea.
