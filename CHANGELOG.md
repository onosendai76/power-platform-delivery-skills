# Changelog

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y versionado semántico por skill.

## canvas-dataverse-delivery

### 0.5.0 — 2026-12-11

Aprendizajes del primer encargo repartido entre seis especialistas por Kanban.

#### Añadido

- Sección «Permisos al arrancar (pre-flight)»: una ronda de confirmaciones antes de lanzar el trabajo. Incluye:
  - inventario de acciones por especialista;
  - vía permitida para cada acción (la URL del entorno se puede leer en tiempo de ejecución, no guardar en ficheros);
  - reutilización de recursos existentes;
  - comprobación del entorno del trabajador;
  - pasos que siguen siendo humanos.
  Las respuestas se copian en cada brief.
- Trampas: una regla demasiado dura bloquea tanto como un error; PAC crea soluciones con `init` + `pack` + `import`, y el publisher se busca por nombre único.
- Checklist: pre-flight hecho y entorno del trabajador comprobado.

#### Observado

- Un especialista de ALM se bloqueó dos veces sin crear una solución vacía, por interpretar las restricciones como ausencia de vía autorizada.
- Otro falló porque el proceso que lo lanzaba no tenía `DOTNET_ROOT`, aunque la terminal de la persona sí.

### 0.4.0 — 2026-12-11

Aprendizajes de una entrega real de dos días con coautoría y Canvas Authoring MCP.

#### Añadido

- Sección «Operación del MCP de Canvas y la coautoría»:
  - lo empujado por MCP vive en un borrador, no en una versión; guardar y publicar lo hace una persona en Studio;
  - punto de retorno: versión guardada tras cada vista previa buena, con su hora anotada;
  - cómo reconocer y recuperar un borrador de coautoría corrupto (cerrar todas las sesiones, esperar 15 minutos, reabrir);
  - un solo escritor, comprobado por proceso y perfil;
  - con el modelo de reserva, solo lectura; el modelo se comprueba en el log, no por declaración del agente;
  - «verificado» solo con captura humana de la vista previa;
  - fijar la versión del servidor MCP (1.2.3; la 1.2.11 no lanzó el login interactivo) y recargar el MCP tras cambiar la configuración;
  - comprobar que el servidor viejo ha muerto antes de llamar (SIGTERM puede dejarlo vivo con el lock);
  - `sync_canvas` vacío: recargar Studio y repetir `connect` con `login_hint`;
  - un `compile_canvas` con timeout tiene resultado incierto: leer antes de reintentar;
  - el servidor omite los valores por defecto al serializar;
  - en coautoría, Reordenar y arrastrar en el árbol no funcionan;
  - botones Moderno: `Width` fijo, no solo `LayoutMinWidth`;
  - precio con coma: `ModernTextInput` con `Substitute` y `Value(…, "en-US")`, y `Text(…, "es-ES")` para mostrar;
  - empaquetado por comandos (`pac canvas pack`): experimental; deja los `Controls/*.json` antiguos del paquete.
- Reglas de orden por MCP: los controles nuevos se añaden al final y en orden inverso al del YAML; un contenedor nuevo cuyos hijos conservan nombres existentes se trata como renombrado en el sitio.
- Trampas: dos escritores sobre la misma app se pisan; «compila y pasa App Checker» no es un hito de UI; parar el servidor MCP obliga a un nuevo login interactivo.
- Dos líneas en el checklist: escritor único y modelo comprobado; vista previa vista por una persona y punto de retorno guardado.

#### Cambiado

- Matizada la regla «si un control se creó mal, recréalo»: varios intentos de recrear siguieron rotos y la causa era el borrador acumulado. Recrear sigue siendo válido, pero después de descartar el borrador.
- «Mover controles existentes a otro padre» pasa a ser un riesgo observado con salvedad (ocurrió en un borrador que luego resultó corrupto).
- Regla sobre el orden de hermanos al recrear: sustituida por las reglas de orden por MCP de arriba.

### 0.3.0 — 2026-11-24

Primera versión pública.

- Licencia MIT y descripción en formato de activación para agentes.
- Principios explícitos: contrato, preguntar antes de suponer, una prueba por estado y permisos mínimos.
- Nuevos pasos: verificación de etiquetas en columnas Choice, avisos de delegación tratados como errores y «compilar no es validar».
- Sección para pedir cambios con invariantes explícitas.
- Trampas frecuentes ampliadas (páginas sin acceso a datos, identificadores equivocados).
- Referencias separadas: plantilla de registro de evidencia y guía de métricas.
- Eliminados los detalles específicos del laboratorio de origen.

### 0.2.0 — 2026-10

Uso privado en laboratorio. Gates de consentimiento de coautoría y fuentes de datos de Canvas.

### 0.1.0 — 2026-10

Borrador privado a partir de la retrospectiva de una primera alpha.
