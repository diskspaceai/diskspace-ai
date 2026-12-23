# Novedades

DiskSpace AI se actualiza sola. También en [diskspaceai.com/es/novedades](https://diskspaceai.com/es/novedades).

## 1.1.4

- Al desinstalar una app, si macOS protege parte de sus datos, el historial ya no lo cuenta como un fallo: dice qué ha pasado y te lleva a dar el permiso.
- Los datos que queden de una app que desinstalaste salen siempre en «Restos de apps desinstaladas», aunque ocupen poco.

## 1.1.3

- Marca o desmarca un grupo entero de la lista con «Todo», en su cabecera. Si has buscado algo, solo marca lo encontrado.
- Antes de limpiar, un aviso te dice cuántas cosas no se pueden deshacer y cuánto ocupan, y puedes quitarlas de golpe.

## 1.1.2

- Junto al logo ves si tienes Pro o la versión gratis. Púlsalo para ver tu licencia o activarla.

## 1.1.1

- Al abrir la app, te avisa si hay una versión nueva. Antes solo lo miraba una vez al día y podías tardar en enterarte.
- Si lo dejas para luego, queda un botón «Actualizar» en la cabecera.

## 1.1.0

- Cabecera nueva: Limpieza, Aplicaciones, Fotos y Explorador son ahora secciones de la misma ventana.
- Historial de limpiezas: qué limpiaste, cuándo y cuánto ocupaba. Está en Archivo → Historial de limpiezas (⌘Y).
- Aplicaciones enseña también las apps de iPhone y iPad que tienes en el Mac, con sus datos, y puedes desinstalarlas desde ahí.
- Reconoce dos cosas más que puedes borrar sin riesgo: las actualizaciones que algunas apps descargan y no borran, y la caché de Swift Package Manager.
- La ayuda responde sobre el precio, la devolución y cómo deshacer.


**Más seguro**


- Tus carpetas protegidas se respetan también al desinstalar apps, en la Terminal y desde Claude, Codex y otros agentes. Antes, en esos casos, podían ignorarse.
- Si Docker, npm u otra herramienta no responde en 10 minutos, la limpieza sigue sin ella y te lo dice.
- Los datos de las apps de iPhone y iPad ya no aparecen como restos mientras las tengas instaladas.


**Arreglos**


- El repaso distingue lo que se libera ya de lo que se aparta 7 días.
- Las fechas salen en el idioma de la app, y los textos de color se leen mejor en modo claro.
- En la Terminal, analizar y simular sigue siendo gratis; limpiar forma parte de Pro, como en la app.

## 1.0.30

- DiskSpace AI deja de ser una beta. Pro sigue siendo gratis hasta el 31 de enero de 2027 como oferta de lanzamiento, y la app te avisará durante enero de cuántos días quedan.
- Ya puedes comprar Pro desde la web: 14,99 €, pago único, en hasta 3 Macs. Recibes la clave al momento y por correo.

## 1.0.29

- La beta se alarga un mes: Pro sigue siendo gratis hasta el 31 de enero de 2027. La app te avisará durante enero de cuántos días quedan.
- Las licencias pasan a nuestro propio servidor. Al activar Pro solo se envían tu clave y el nombre de tu Mac.
- Si una clave ya está en 3 Macs, ahora la app te dice en cuáles. Y si la pierdes, «¿La has perdido?» te lleva a la página para pedirla otra vez con tu correo.

## 1.0.28

- Nuevo botón «Aplicaciones» (⇧⌘U): todas tus apps ordenadas por lo que ocupan, contando sus datos, con cuándo las usaste por última vez y, si quieres, qué es cada una y qué pierdes al quitarla, explicado por la IA de tu Mac.
- Marca una o varias y pulsa «Desinstalar»: se cierran si están abiertas, la app va a la Papelera y sus datos (cachés, ajustes, sesiones) se apartan 7 días por si te arrepientes. «Apps que no usas» ahora también las desinstala así.
- Puedes vaciar la Papelera desde la app: en la fila «Papelera» o justo después de desinstalar. Antes te avisa de que se borra todo lo que hay en ella y no se puede deshacer.
- Si macOS protege alguna carpeta de una app, la limpieza sigue con las demás, te explica por qué y te lleva a dar Acceso total al disco.

## 1.0.27

- Si Docker Desktop está cerrado, la app ya no se queda en «ábrelo tú»: pulsa «Abrir Docker» y lo abre en segundo plano, enseña cuánto ocupa cada imagen, la caché de compilación y los volúmenes, y después te ofrece volver a cerrarlo.
- Limpiar la caché de compilación de Docker ahora libera todo lo que anuncia (antes se quedaba en una parte).
- Si Docker no responde, la app deja de esperarlo y te lo dice, en vez de quedarse parada.

## 1.0.26

- Si en tu Mac hay más cuentas, ahora puedes ver cuánto ocupa cada una: en el Explorador, en «Este Mac», pulsa «Ver cuánto ocupan…». Te pedirá la contraseña de un administrador, porque macOS no deja que ninguna app mire dentro de otra cuenta.
- Verás el total de cada cuenta, en qué carpetas está el espacio, cuándo se usó por última vez y lo que la app reconoce dentro (cachés, modelos de IA…). Solo mide: no abre sus documentos ni borra nada.
- Si una cuenta lleva más de 3 meses sin usarse, te lo dice y te lleva a Usuarios y grupos, por si ya no hace falta.

## 1.0.25

- Mientras la app analiza o explica con IA, una barra te dice qué está haciendo y cuánto le falta (lo calcula con lo que tardó la última vez). Así sabes cuándo podrás pulsar «Limpiar».
- Los botones cambian de tono al pasar el ratón por encima.

## 1.0.24

- Antes de limpiar, repasas la lista: al pulsar «Limpiar» ves todo lo marcado agrupado por lo que le pasa (se borra ya, lo borra su herramienta o se aparta 7 días), con su explicación, cuánto ocupa y, si viene de «Recomendado», por qué.
- Si algo no te convence, lo desmarcas ahí mismo: el total se actualiza y nada se borra hasta que confirmas.

## 1.0.23

- La Ayuda explica lo último: qué significan las fechas («sin cambios desde hace…», «usado hoy»), el aviso de disco lleno, el nuevo desglose de «Ver disco entero» y la diferencia entre «Lo seguro» y «Recomendado».

## 1.0.22

- Nuevo «Recomendado»: además de lo seguro, marca lo que no usas y se puede recuperar (simuladores y modelos de IA sin usar, sistemas de simulador viejos, instaladores, dependencias de proyectos parados y apps que no abres). Cada elemento dice por qué entra. Nunca marca tus archivos ni Docker.
- Abajo, «Lo seguro» y «Recomendado» enseñan cuánto liberarían. El que está puesto se ve relleno, y si cambias algo a mano pasa a «Tu elección».
- Con el disco casi lleno, el aviso de arriba también ofrece «Recomendado».

## 1.0.21

- Nueva ventana «Enviar sugerencia» (en el menú Ayuda, en la Ayuda y en Ajustes): cuéntanos una idea o un fallo sin salir de la app y, si dejas tu correo, te contestamos.
- Si algo no funciona, puedes adjuntar un diagnóstico técnico: versión, macOS, espacio del disco, qué encontró la app y los errores de la última limpieza. Lo ves entero antes de enviarlo y nunca lleva nombres de archivos ni rutas.

## 1.0.20

- Con el disco casi lleno, un aviso arriba te dice cuánto queda, recupera lo seguro con un botón y te enseña las tres cosas más grandes que tienes que decidir.
- Lo grande que hay que revisar dice cuándo lo usaste o cambiaste por última vez: «con cambios hoy», «sin cambios desde hace 6 meses». Los simuladores apagados ya muestran su fecha real en vez de «nunca abierto».
- «Ver disco entero» separa el bloque gris en macOS, Aplicaciones y tus archivos.
- Las explicaciones de la IA se ven enteras y siempre en el idioma de la app.

## 1.0.19

- Al limpiar, una ventana te enseña cómo va: qué está limpiando, cuántos elementos quedan y cuánto llevas liberado. Al terminar comprueba el disco y te muestra el resultado en la misma ventana.
- El resumen de «¡Limpieza hecha!» sale ahora en todas las limpiezas, no solo en las grandes. El confeti se guarda para cuando pasas de medio giga.
- Si no se puede limpiar nada, la app te dice por qué.

## 1.0.18

- Ayuda nueva: un solo buscador que filtra las preguntas mientras escribes (con Intro, se lo preguntas a la IA de Apple), «cómo funciona» en tres pasos y las preguntas ordenadas por temas.
- Cada respuesta trae un botón para hacerlo: ver lo apartado, abrir Fotos o el Explorador, conectar tu agente de IA… Y preguntas relacionadas para seguir leyendo.
- Preguntas nuevas: si la app es segura y está firmada por Apple, y cómo compartir lo que has limpiado. Los atajos de teclado, en una tabla.

## 1.0.17

- Reconoce tres carpetas más: la caché de Perplexity, la caché de Python de Apple y la de la herramienta generate_appcast de Sparkle.
- Para tu agente de IA: si le pides limpiar las dependencias de un proyecto que has tocado hace poco, ahora puede hacerlo, y el plan le explica cómo incluirlas.

## 1.0.16

- Al limpiar, una ventana te enseña cuánto has limpiado, cómo queda tu disco, lo que más ocupaba y lo que llevas limpiado en total con DiskSpace AI, con un hito cuando llegas a 10, 50 o 100 GB.
- Compártelo con un clic: con el menú de compartir de macOS, publicándolo en X o copiando la imagen para pegarla donde quieras. La tarjeta es nueva, más clara, y solo cuenta categorías: nunca nombres de proyectos ni rutas.

## 1.0.15

- Firmada y notarizada por Apple: se abre sin avisos, y macOS comprueba que nadie la ha modificado.
- Los permisos se mantienen: a partir de esta versión, las actualizaciones ya no vuelven a pedir acceso a tus carpetas ni a Fotos. Con esta te los pedirá una última vez.

## 1.0.14

- Explorador: una ventana como el Explorador de Windows, pero con lo que ocupa de verdad cada carpeta. Árbol a la izquierda, tabla ordenable con tamaño, porcentaje, clase y fecha, y filtro por nombre. Pulsa «Explorador» arriba o ⇧⌘E.
- «Este Mac»: tus discos con su espacio libre y lo que ocupa cada carpeta tuya, de un vistazo.
- Intro abre, ⌫ sube, espacio es la Vista Rápida. Con el clic derecho, archivar o apartar 7 días lo tuyo, siempre preguntando.

## 1.0.13

- Archivo → «Archivar una carpeta…» (⇧⌘A): elige cualquier carpeta o archivo tuyo y verás cuánto ahorrarías antes de archivarlo.
- «Para archivar» está siempre en la lista, con «Elegir…» para archivar lo que tú decidas.
- Por seguridad, no deja archivar carpetas de macOS enteras, lo de Library, apps ni bibliotecas.

## 1.0.12

- Archivar en vez de borrar: los proyectos sin cambios desde hace meses y los archivos grandes olvidados que comprimen bien aparecen en «Para archivar», con lo que ahorrarías medido de verdad.
- «Archivar» crea un .zip junto al original (se abre con doble clic en cualquier Mac), lo comprueba entero y solo entonces aparta el original 7 días, con «Deshacer». Si algo falla, no se toca nada.
- También con el clic derecho → «Archivar…» en los archivos grandes olvidados.

## 1.0.11

- Fotos parecidas: las fotos casi iguales hechas seguidas, agrupadas. La IA de Apple, en tu Mac, propone quedarte con la mejor de cada grupo.
- Duplicados en Fotos: copias exactas de la misma foto o vídeo. Ves cada grupo junto, con la que se queda marcada, o puedes fusionarlos con la herramienta de Fotos.
- Fotos y vídeos duplicados en tus carpetas (Imágenes, Descargas, Escritorio…), aunque sean pequeños. Se queda la del sitio más estable.
- Doble clic en una foto para verla en grande antes de decidir.

## 1.0.10

- Botón «Fotos» arriba, para revisar las capturas, los vídeos grandes y las ráfagas de tu fototeca sin buscarlo en los menús.
- Fotos y vídeos: la app se cerraba al pulsar «Quitar». Ya funciona: macOS te pide confirmación y lo que quites va a «Eliminado recientemente».
- Las miniaturas de Fotos ya no se pisan unas a otras.

## 1.0.9

- Fotos y vídeos: revisa las capturas de pantalla, los vídeos de más de 100 MB y las fotos sobrantes de las ráfagas de tu fototeca. Nada viene marcado, y lo que quites va a «Eliminado recientemente» de Fotos (30 días). Ábrelo desde la fila «Fototeca» o en Edición → Revisar fotos y vídeos…
- Otro disco: mira qué ocupa un disco externo en el mapa, con la lupa, la búsqueda y la Vista Rápida. Solo para mirar.
- Capturas de pantalla del Escritorio: aparecen juntas para revisarlas; las que limpies se apartan 7 días.

## 1.0.8

- Instaladores ya usados: el .dmg de una app que ya tienes instalada, o el .zip que ya descomprimiste, pasan a «se puede borrar sin riesgo». Lo que contenían ya está en tu Mac.
- Vista Rápida: pulsa la barra espaciadora sobre un bloque del mapa o una fila para ver qué es sin abrir nada, como en el Finder. También en el menú del clic derecho.
- Búsqueda: escribe arriba de la lista (o pulsa ⌘F) y verás solo lo que coincide; en el mapa se apaga el resto.
- Pro incluye las actualizaciones gratis.

## 1.0.7

- Licencias listas: cuando compres Pro, pega la clave del correo y pulsa Activar. Vale en hasta 3 Macs y la puedes pasar de uno a otro.
- ¿Has perdido tu clave? Un enlace junto a la casilla te lleva a tus pedidos, donde la recuperas con tu correo.
- Aviso del fin de la beta: en diciembre verás cuántos días quedan, y el 1 de enero la app te explica qué sigue siendo gratis. Nada deja de funcionar de golpe ni sin avisar.
- Si la limpieza semanal se pausa por no tener Pro, el panel de la barra de menús lo dice.

## 1.0.6

- La Ayuda explica con claridad qué sale de tu Mac: solo la comprobación de la licencia y de actualizaciones, y, si conectas un agente de IA en la nube, los nombres de carpetas y tamaños que le respondes (nunca el contenido de tus archivos).
- Nueva guía en la web para conectar tu agente: diskspaceai.com/es/mcp.

## 1.0.5

- Conecta DiskSpace AI con Claude Code o Claude Desktop con un clic, desde Ajustes → IA: sin terminal. Claude Code lo reconoce también dentro de la app de escritorio de Claude.
- «Versiones antiguas de Claude Code» ya no marca la versión a la que apunta un acceso directo (como ~/.local/bin/claude), para no dejarlo roto.

## 1.0.4

- Conecta DiskSpace AI con tu agente de IA (Claude Code, Codex, Claude Desktop…) desde Ajustes → IA: el comando ya va dentro de la app.
- Tu agente puede analizar el disco, ver qué hay en cada carpeta, explicar las que no se conocen y proponer una limpieza.
- Para limpiar siempre te pide permiso, sigue las mismas reglas que la app (tus carpetas protegidas no se tocan) y lo tuyo se aparta 7 días.
- Todas las novedades, también en la web: diskspaceai.com/es/novedades.

## 1.0.3

- Al abrir un bloque con la lupa, cada carpeta enseña dentro lo que contiene: ves dos niveles de un vistazo, sin tener que pinchar.
- Las carpetas que solo envuelven otra (un «.bundle», un «data»…) se saltan solas: la máquina virtual de Claude enseña directamente su disco, rootfs.img.
- La ficha de cada bloque dice lo más grande que hay dentro.

## 1.0.2

- Mira dentro de cualquier bloque: pasa el ratón y pulsa la lupa con «+» (o la misma lupa en su fila de la lista). El mapa enseña sus carpetas con lo que ocupa cada una, y puedes seguir entrando.
- Arriba, la ruta para volver (o Esc). Dentro solo se mira: no se marca ni se borra nada.
- En la lista, el icono de carpeta abre el Finder y la lupa abre el bloque en el mapa.
- El comando diskspace de la terminal habla también inglés (clean, undo, ask…).

## 1.0.1

- El mapa se lee de un vistazo: lo marcado va en color pleno con ✓, lo que no entra se ve pálido con borde, y lo que no se puede limpiar ahora sale rayado.
- Al pasar el ratón por cualquier bloque, también los más pequeños, aparece al momento una ficha con qué es, cuánto ocupa y si está marcado.
- Al pinchar un bloque, la lista de la derecha te lleva a su fila y la resalta.
- Las filas marcadas de la lista llevan un tinte de su color.

## 1.0.0

- Esta ventana: después de cada actualización te cuenta qué ha cambiado (y siempre en Ayuda → Novedades).
- Atajos de teclado: ⌘R analiza, ⌘E explica con IA, ⇧⌘S marca lo seguro y ⌘⌫ limpia (siempre con confirmación).
- Ayuda nueva: dónde están los Ajustes, los atajos y por qué una carpeta ocupa menos aquí que en el Finder.
- «Cierra la app antes» dice siempre el nombre de la app.


**Durante la beta**


- Limpieza automática semanal (Pro) y aviso con notificación cuando queda poco espacio.
- Cachés de apps como Slack, Discord, Cursor o VS Code, y botón de Ajustes en la ventana.
- Cifras exactas: los archivos clonados por APFS se cuentan una vez.
- Simuladores de Xcode uno a uno, iCloud Drive, instaladores de macOS y apps que no usas.

## 0.9.9

- Botón de Ajustes en la ventana y en el panel de la barra de menús.
- El panel de la barra de menús enseña cuándo toca la limpieza semanal y cuánto liberó la última.
- Las actualizaciones te cuentan aquí qué ha cambiado.


**En las versiones anteriores**


- Limpieza automática semanal (Pro) y aviso con notificación cuando queda poco espacio.
- Cachés de apps como Slack, Discord, Cursor o VS Code.
- Cifras más exactas: los archivos clonados por APFS ya no se cuentan dos veces.
- Simuladores de Xcode uno a uno y siete tipos de carpeta nuevos.
