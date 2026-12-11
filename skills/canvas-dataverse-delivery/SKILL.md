---
name: canvas-dataverse-delivery
description: Use when an agent builds or changes a Power Apps Canvas app backed by Dataverse (via Canvas Authoring MCP, PAC CLI or coauthoring). Enforces schema discovery before design, a minimal vertical slice, and separate evidence for compile, save, publish, runtime and read-back.
version: 0.5.0
author: Bruno de los Ríos (Under the Platform)
license: MIT
platforms: [linux, macos, windows]
metadata:
  status: experimental
  hermes:
    tags: [Power Apps, Canvas, Dataverse, ALM, delivery]
    related_skills: [canvas-app, configure-canvas-mcp, dv-metadata]
---

# Entrega de apps Canvas + Dataverse

Procedimiento para que un agente construya o modifique una app Canvas sobre Dataverse **con oficio**: sin inventar el esquema, con alcance acotado y con una prueba propia para cada estado. Complementa las skills oficiales de Microsoft (`canvas-app`, `configure-canvas-mcp`) en lo que no cubren: gates, evidencia y documentación.

> Estado: **experimental**. Nace de laboratorios reales, pero todavía no se ha repetido en suficientes apps distintas. Ver `README.md` del repositorio.

## Cuándo usarla

- Crear o cambiar una app Canvas respaldada por Dataverse.
- Preparar un vertical slice, una alpha o su documentación y evidencias.
- **No** es permiso para tocar producción, licencias, seguridad o datos reales. Esas decisiones siempre las toma una persona.

## Principios

1. **El contrato vale más que el prompt.** Esquema real, convenciones y decisiones de negocio por escrito antes de generar nada.
2. **Preguntar antes de suponer.** Ante una ambigüedad de negocio, para y ofrece opciones. Resuelve tú lo técnico; devuelve solo las decisiones de negocio.
3. **Cada estado tiene su prueba.** Compilado, guardado, publicado, funcionando en Player y leído de vuelta en Dataverse son hitos distintos.
4. **El agente trabaja con los permisos de quien lo usa.** Entorno de desarrollo, rol mínimo y aprobación explícita antes de escribir o publicar.

## Permisos al arrancar (pre-flight)

Las reglas duras («sin URLs ni IDs en ficheros», «solo terminal», «no ejecutes código», «un solo escritor») protegen, pero si se aplican sin un permiso explícito **bloquean el trabajo legítimo**. Observado: un agente de ALM se bloqueó dos veces sin crear una solución vacía. Interpretó que no había ninguna vía de escritura autorizada, cuando importar una solución con PAC lo era. Además, buscó el publisher por el prefijo en lugar de por su nombre único. Otro especialista falló porque el proceso que lo lanzó no tenía el entorno .NET que sí tenía la terminal de la persona.

Antes de lanzar el trabajo, el orquestador hace **una ronda de confirmaciones** y la persona responde una sola vez:

1. **Inventario de acciones por especialista.** Para cada agente, qué va a crear o cambiar (publisher, solución, tablas, carga de datos, flujos, conexiones, app, import/export, commit) y qué queda fuera (push, publicar, activar flujos, servicios de pago).
2. **Vía permitida para cada acción.** Por ejemplo:
   - solución: `pac solution init` + `pack` + `import`;
   - tabla y datos: Web API con token de `az`, leyendo la URL del entorno en tiempo de ejecución con `pac env who`;
   - app: MCP de Canvas;
   - flujo: definición en la solución.
   Deja claro que **leer la URL en tiempo de ejecución está permitido**: lo prohibido es dejarla escrita en ficheros, logs o comentarios.
3. **Recursos que ya existen.** Publisher por nombre único (no solo por prefijo), soluciones, tablas y conexiones. Reutilizar antes de crear.
4. **Comprobación del entorno del trabajador, no del de la persona.** Ejecuta `pac`, `dotnet`, `az` y el servidor MCP desde el mismo proceso que lanza a los especialistas (gateway, dispatcher o servicio), no desde la terminal propia. Si `pac` necesita `DOTNET_ROOT`, fíjalo para todo el sistema (en macOS, `/etc/dotnet/install_location`) o en el entorno del servicio.
5. **Puntos que siguen siendo humanos.** Consentimientos y conexiones que exigen pantalla, inicio de sesión, guardar y publicar. Se anotan como pasos humanos previstos, no como bloqueos.
6. **Registro.** Las respuestas se escriben en el contrato del proyecto y se copian en cada brief, para que cada especialista sepa qué tiene permitido sin volver a preguntar.

Lo que no esté en la ronda de confirmaciones se bloquea con **una pregunta concreta** («¿puedo importar una solución vacía UTP_X con PAC?»), no con «no hay vía autorizada». Dos bloqueos por la misma regla son señal de que falta un permiso en el pre-flight, no de que haya que reintentar.

## Procedimiento

1. **Baseline y gates.** Inspecciona repo, app, solución y entorno existentes; reutiliza lo que haya. Define actor, datos, criterios de aceptación, límites y una semilla de datos ficticios. Pide autorización para escrituras, publicación, conectores o servicios de pago. No registres IDs de tenant o entorno, URLs privadas, credenciales ni datos reales. *Criterio: alcance y aceptación quedan por escrito.*
2. **Descubrimiento antes del diseño.** Lee el esquema real de Dataverse (MCP de Dataverse, PAC, Web API o tipos generados) y compáralo con la app existente. No inventes nombres lógicos, tipos, opciones, relaciones ni propiedad. Comprueba que las columnas Choice tienen etiquetas: un valor `100000000` sin etiqueta es un defecto de modelado, no algo que resolver adivinando. *Criterio: cada campo de pantalla se corresponde con el esquema verificado o con un cambio aprobado.*
3. **Vertical slice mínimo.** Implementa primero listado → alta → persistencia → detalle → regreso. Prueba obligatorios, Choice, fechas y formato regional, moneda, vacíos y errores. Deja fuera aprobaciones, edición o procesos posteriores hasta que se autoricen. *Criterio: el registro ficticio se ve tras guardar; si no hay lectura directa de Dataverse, se anota el límite.*
4. **Fuente Canvas controlada.** Con Canvas Authoring MCP, sincroniza a un directorio dedicado que contenga solo los `.pa.yaml` de esa app. Edita de forma dirigida y conserva propiedades y bindings que nadie pidió cambiar. Compila tras cada ola coherente de cambios. Al terminar, vuelve a sincronizar, compara con la fuente canónica y compila otra vez. El servicio puede omitir valores por defecto o normalizar el orden: no sobrescribas la fuente local sin revisar el diff. *Criterio: YAML parseable y compilación final sin bloqueos.*
5. **Diagnósticos y runtime.** Ejecuta App Checker y accesibilidad. Trata los **avisos de delegación como errores** de revisión: con pocos datos parecen inofensivos, con volumen real dejan registros fuera. Prueba en Player, no solo en Studio. Si una acción de Computer Use devuelve `unverifiable`, vuelve a capturar el estado y no afirmes éxito. *Criterio: cada resultado tiene evidencia y un estado preciso.*
6. **Compilar no es validar.** Contrasta cada regla de negocio con su comportamiento real, no solo con la compilación. Una fórmula que busca una palabra en un texto puede compilar con cero errores y hacer otra cosa. *Criterio: cada criterio de aceptación tiene una comprobación observada.*
7. **Consentimiento y fuentes.** Si Studio muestra términos de coautoría, no los aceptes en nombre de la persona: pide que los revise y acepte ella; un silencio o un timeout no es aceptación. El MCP no añade tablas por sí solo: si `list_data_sources` no devuelve la tabla, hay que añadirla en el panel Datos de Studio y verificarla con `list_data_sources` y `get_data_source_schema` antes de escribir Power Fx. Una tabla en la solución no equivale a una fuente de datos de la app.
8. **Capturas seguras.** Captura cada hito en el momento, con datos ficticios, y recorta antes de guardar. Revisa URL, IDs, cuenta, barras del navegador y datos privados. Añade identificador, pie, fecha y qué demuestra (y qué no) cada imagen. Plantilla en `references/registro-evidencia.md`.
9. **Documentación y métricas.** Actualiza README, decisiones, bitácora, matriz de pruebas, índice de evidencias y pendientes. Distingue observación, declaración de la persona, inferencia y recomendación. Ver `references/metricas.md`.
10. **Cierre.** Ejecuta tests, parseo de YAML, `git diff --check` y lint. Revisa `git status`; no hagas push ni publicación externa sin autorización. Declara qué quedó sin verificar y cuál es el siguiente gate.

## Pedir cambios de forma revisable

Formula cada cambio como una historia de usuario con **invariantes explícitas**: qué hay que cambiar y qué no se puede tocar (consultas, esquema, identificador de página, comportamiento ya validado). Un cambio con invariantes se revisa en minutos; uno sin ellas obliga a revisar toda la app.

## Diseño UX/UI en Canvas

1. Parte de la guía de diseño de Canvas vigente y de la especificación UX del proyecto; prioriza patrones Canvas/Fluent sobre guías genéricas de frontend web.
2. Analiza cada pantalla por tarea: qué busca la persona, qué decide, qué errores puede cometer, densidad, navegación, accesibilidad y tamaño de pantalla. Revisa la app real y los controles disponibles antes de elegir componentes.
3. Un único botón principal por contexto, jerarquía tipográfica y espaciado coherentes. No inventes KPI ni contadores ni imágenes decorativas.
4. Elige controles por la decisión que presentan: radio visible para pocas opciones excluyentes, desplegable para listas largas, tarjeta por fila navegable (con los huecos de imagen a `Blank()` si no hay imagen real). Dentro de una Gallery, envuelve cada fila en un contenedor AutoLayout que se estire a sus límites.
5. Conserva etiquetas, orden de foco, mensajes de error accionables, datos introducidos tras un error, estado comunicado también sin color y áreas táctiles suficientes.
6. Implementa pantalla a pantalla y compila tras cada una. Valida en Studio y en Player por separado, a 360, 768 y 1366 px, antes de llamarlo responsive.
7. Si aparece una pantalla de inicio de sesión, no toques credenciales: pausa y pide a la persona que se autentique.

## Trampas frecuentes

- La autorización para crear un registro de prueba no autoriza activar flujos ni servicios de pago.
- Una captura de un formulario vacío no prueba un envío; un aviso de «publicando» no prueba una publicación terminada.
- Una página generada que no recibe acceso a datos (por ejemplo, sin `dataApi` en sus props) es un dibujo, aunque parezca terminada.
- No supongas numeración automática ni unicidad si no las has visto en el esquema o en ejecución.
- Un `GUID` válido pero equivocado (por ejemplo, el ID de organización de Dataverse en lugar del ID de entorno) despliega en el sitio equivocado: verifica identificadores contra la fuente antes de escribir.
- Avisar de un riesgo no es evitarlo: si detectas una ambigüedad, resuélvela con la persona antes de compilar.
- **Un YAML correcto en el servidor no prueba que Studio lo dibuje.** Observado: 7 GroupContainer se veían como un rectángulo de 500x200 sin dirección aunque `sync_canvas` devolvía todas sus propiedades. Recrearlos con nombre nuevo (sufijo V2) lo arregló, lo que sugirió que "un control mal creado hay que recrearlo". **Esa regla quedó matizada:** varios intentos posteriores (V3, V4, V5, incluso el YAML idéntico al bueno) siguieron rotos, y al cerrar sesiones y esperar a que caducara el borrador, Studio cargó la versión guardada y se veía perfecta. La causa era el borrador de coautoría acumulado, no el control. Recrear es una herramienta válida, pero no la primera: antes descarta el borrador (ver sección de operación del MCP).
- **Mover controles existentes a otro padre es arriesgado.** Observado (en un borrador que luego resultó estar corrupto, así que con salvedad): los hijos existentes colgados de un padre nuevo salieron como bloques negros. Si hay que reestructurar, recrea con nombres nuevos todo el subárbol, no solo la raíz, y comprueba en la vista previa.
- **Orden de los controles nuevos por MCP (observado, confirmado en la vista previa).** El servidor añade los controles *nuevos* al final de su contenedor y, dentro de ese tramo, en orden INVERSO al del YAML, aunque el YAML los ponga en medio. Para que salgan en el orden A, B, C escribe en el YAML C, B, A (todos nuevos, con nombres nuevos). Un control existente no cambia de sitio por moverlo en el YAML. Comprueba siempre con `sync_canvas`, que serializa en el mismo orden que dibuja Studio.
- **Un contenedor nuevo cuyos hijos conservan nombres ya existentes se trata como un renombrado en el sitio** y mantiene su posición; no va al final. Si quieres que sea nuevo del todo y se coloque al final, renombra también todos sus hijos. Antes de compilar, lista los nombres y comprueba que ninguno se reutiliza ni queda un sufijo viejo: un renombrado por expresión regular puede saltarse los que ya tenían sufijo.
- **Dos escritores sobre la misma app se pisan.** Antes de empujar, comprueba que ningún otro perfil o router tiene una sesión activa con el MCP de Canvas. Un hook de despacho entre perfiles no garantiza exclusión mutua: si falla en abierto, el especialista sigue ejecutándose a la vez.
- **Un mensaje de aviso de "compila y pasa App Checker" no es un hito de UI.** No cierres una pantalla sin una captura de la vista previa renderizada.
- **Parar el servidor MCP de Canvas pierde el token: reconectar exige un inicio de sesión interactivo.** El servidor guarda el token en memoria (la caché en disco puede estar vacía). Si lo paras, el siguiente `connect` queda esperando un login que nadie ve y se agota a los 300 s, reteniendo el lock MSAL compartido. Antes de una demo o charla, haz ese login con una persona delante del equipo y no en directo; no pares ni reinicies el servidor sin que haya alguien que pueda iniciar sesión. Si tu agente relanza el servidor, la primera llamada muere ("lost its stdio subprocess"): inspecciona el estado antes de reintentar y no encadenes reintentos ciegos de 5 minutos.
- **Si la vista previa se rompe tras muchos empujes y el servidor devuelve un YAML correcto, el fallo puede estar en el borrador de coautoría.** No sigas recreando controles: cierra todas las sesiones, espera a que caduque el borrador (unos 15 minutos), reabre y comprueba la última versión guardada. En un caso real la versión guardada se veía perfecta y producción nunca estuvo afectada. Guarda versiones a menudo mientras algo funcione.

- **Una regla demasiado dura bloquea tanto como un error.** Si un especialista se bloquea dos veces citando restricciones («sin URLs», «sin ejecución de código», «sin vía autorizada»), revisa el pre-flight antes de reintentar: probablemente falta un permiso explícito o una aclaración de qué significa la regla.
- **PAC sí crea soluciones en el entorno:** `pac solution init --publisher-name <nombre único> --publisher-prefix <prefijo>` + `pac solution pack` (o `dotnet build`) + `pac solution import`. El publisher se busca por nombre único; un prefijo puede pertenecer a un publisher con otro nombre.

## Operación del MCP de Canvas y la coautoría

- **Lo que se empuja por MCP vive en un borrador de la sesión, no en una versión.** En Studio, Versiones solo muestra lo guardado; lo publicado es lo último guardado y publicado. Mientras sólo haya empujes, producción no corre riesgo. No hay herramienta MCP ni comando `pac` que guarde el borrador: guardar y publicar es una acción de Studio, de una persona.
- **Punto de retorno.** Cada vez que una persona vea bien la vista previa, que guarde una versión en Studio y anota su hora ("Guardado HH:MM") en la bitácora. Si el borrador se corrompe, vuelves a esa versión.
- **Recuperar un borrador corrupto.** Señal: vista previa rota (bloques negros, tamaños por defecto) mientras `sync_canvas` devuelve YAML correcto e idéntico a lo bueno. Cierra TODAS las sesiones de coautoría (Studio y cualquier servidor MCP de cualquier perfil), espera al menos 15 minutos y reabre: Studio carga la última versión guardada. Mientras haya sesiones, restaurar versiones falla con "is locked by user… wait at least 15 minutes after all authoring sessions are closed".
- **Un solo escritor.** Comprueba por proceso y por perfil (la variable de entorno del perfil del agente que lanzó el servidor) quién tiene un servidor con sesión; un router entre perfiles puede derivar mensajes a un segundo escritor. Para una entrega, pausa el router y anótalo para reactivarlo.
- **Modelo de reserva: solo lectura.** Si el agente cae a un modelo de reserva por un 429 o por credenciales, no escribe en la app ni da nada por verificado. Comprueba el modelo en el log de llamadas a la API (línea `model=… provider=…`), no por lo que el propio agente diga de sí mismo. Un trabajo hecho con el modelo de reserva se trata como no verificado.
- **"Verificado" solo con captura humana de la vista previa.** `compile_canvas`, App Checker, accesibilidad y la lectura de vuelta son evidencia de compilación y de contenido del servidor, no de cómo lo dibuja Studio. Escribe "empujado, no verificado" hasta que la persona lo vea, y anota su hora. No redactes la conclusión en la misma llamada que ejecuta la comprobación: lee primero el diff.
- **Fija la versión del servidor MCP.** La 1.2.11 no lanzó el inicio de sesión interactivo (dos `connect` agotados a 300 s, sin pestaña de login, caché de tokens vacía); la 1.2.3 conectó sin problemas. Fija `--version 1.2.3` en los `args` del `dnx` de la configuración MCP del perfil y recarga los servidores MCP de tu agente: muchos agentes no releen la configuración MCP por sí solos y relanzan el servidor con los argumentos antiguos. Comprueba por ruta que el proceso nuevo es la versión fijada antes de hacer `connect`.
- **Parar el servidor.** `SIGTERM` puede dejar el proceso vivo reteniendo el lock MSAL: comprueba que ha muerto (y que el PID es tuyo) antes de llamar a otra herramienta, o la llamada irá al servidor viejo y se agotará.
- **Si `sync_canvas` devuelve "No files returned"**, tras un `connect` correcto: recarga la pestaña de Studio y repite `connect` con `login_hint` (la cuenta que devolvió el primer `connect`), y después `sync_canvas`. Observado: tres sync vacíos y, tras el segundo `connect` con `login_hint`, el cuarto trajo los ficheros. El mecanismo no está demostrado.
- **Un `compile_canvas` que agota 100 s tiene resultado incierto.** No lo reintentes a ciegas: haz `sync_canvas` a un directorio limpio, compara con tu copia y reintenta solo si no se aplicó.
- **Parte de la copia sincronizada, no del repo,** cuando el repo y el servidor difieren en nombres. Cambia con edición dirigida, confirma con `diff` que solo cambia lo previsto antes de compilar, y vuelve a sincronizar para comparar.
- **El servidor omite los valores por defecto** al serializar (p. ej. `LayoutOverflowX/Y = Hide`, `X=0`). Su ausencia en el `sync` no significa que no se aplicara: comprueba el valor por defecto con `describe_control`.
- **En coautoría, Reordenar (Subir/Bajar) y arrastrar en el árbol no funcionan.** El orden se cambia recreando (ver arriba), no a mano.
- **Botones Moderno en contenedor automático:** con `FillPortions` 0 manda `Width` (96 por defecto); `LayoutMinWidth` solo fija un mínimo y no evitó que el texto se partiera. Fija `Width`.
- **Precio con coma en España:** `ModernNumberInput` solo acepta el separador del idioma del navegador. Sustitúyelo por `ModernTextInput` y convierte con `Value(Substitute(Trim(x.Text), ",", "."), "en-US")`; para mostrar, `Text(valor, "#,##0.00", "es-ES")`. Sustituir un control cambia su posición: ver el orden de los controles nuevos.
- **Empaquetar por comandos (experimental, no usar sin probar).** `pac canvas download` devuelve la versión guardada, no el borrador. `pac canvas pack` acepta el YAML de `sync_canvas`, pero deja intactos los `Controls/*.json` antiguos del paquete y avisa de que hay que abrirlo en Studio para validarlo. No está demostrado que una importación aplique el YAML; no lo uses en una entrega sin probarlo antes.

## Checklist

- [ ] Pre-flight hecho: acciones, vías y pasos humanos confirmados por la persona y copiados en cada brief.
- [ ] Entorno del trabajador comprobado (pac, dotnet, az, MCP) desde el proceso que lanza a los especialistas.
- [ ] Alcance, esquema y autorizaciones verificados.
- [ ] Recursos existentes reutilizados; ningún metadato adivinado; Choice con etiquetas.
- [ ] Vertical slice con datos ficticios comprobado en Player, o límite declarado.
- [ ] Fuente Canvas sincronizada y compilada tras el último cambio.
- [ ] Un solo escritor, modelo principal comprobado en el log y versión del MCP fijada.
- [ ] Vista previa vista por una persona; punto de retorno guardado y anotado.
- [ ] Sin avisos de delegación pendientes.
- [ ] Diagnósticos y pruebas de ejecución documentados por separado.
- [ ] Capturas legibles, saneadas y enlazadas.
- [ ] Métricas con alcance, fuente y salvedades.
- [ ] Tests y diff correctos; ninguna publicación o push dado por hecho.
- [ ] Pendientes y siguiente gate explícitos.
