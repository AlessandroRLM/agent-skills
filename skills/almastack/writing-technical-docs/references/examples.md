# Examples

Invented examples. The "before" column shows the voice to avoid.

## A rule without its reason

| Before | After |
|---|---|
| Instalar los hooks una vez por clon. No omitirlos. | Los hooks se instalan una vez por clon. Hasta que se instalen no corre ninguna validación local, y el clon no lo advierte. |
| No reconstruir la imagen en cada ambiente. | La imagen se construye una sola vez, porque reconstruirla en cada ambiente produciría imágenes distintas a partir del mismo commit. |

## Internal labels and maxims

| Before | After |
|---|---|
| Donde una convención la hace cumplir un gate, el gate es la fuente de verdad. | Los hooks y CI deciden qué pasa y qué no. Esta guía los describe, de modo que si dice algo distinto de su configuración, vale lo que está configurado. |
| El guard rechaza bases shallow. | La comparación falla cuando el clon no tiene el historial completo, porque no puede calcular qué cambió. |

## Stacked fragments

| Before | After |
|---|---|
| Los hooks rechazan el commit. No corrigen. No vuelven a hacer staging. | Los hooks rechazan el commit pero no corrigen nada, así que el formato se arregla a mano antes de volver a intentarlo. |

## Presentation surface

| Before | After |
|---|---|
| **Problema.** Cada integración resuelve lo mismo por su cuenta. **Propuesta.** Un backbone común. | Las dos integraciones actuales viven dentro del ERP y cada una implementa sus propios reintentos. Este documento compara tres formas de sacar ese trabajo del ERP y lo que cuesta cada una. |
| El orden de los tests es **aleatorio**, y eso es **clave**. | El orden de los tests es aleatorio. Un orden fijo oculta que un test dependa de otro, y con orden aleatorio esa dependencia aparece como una falla. |
| Lo que nadie cuenta del polling (como título de sección) | Costos del polling |

## Translated and coined terms

| Before | After |
|---|---|
| El relevo hace sondeo del buzón de salida cada minuto. | El relay hace polling del outbox cada minuto. |
| Cada hecho canónico se publica en el bus. | Cada evento de integración se publica en el broker. |

## Unsettled as settled

| Before | After |
|---|---|
| Acordado: outbox con relay. | Se recomienda el outbox con relay. La elección queda pendiente hasta conocer la latencia aceptable de cada flujo. |
| El patrón ya existe en el repositorio de infraestructura. | El repositorio de infraestructura tiene una definición de ese patrón que nunca se desplegó, de modo que sirve como borrador y no como precedente. |

## Costs and limits

| Before | After |
|---|---|
| La solución es robusta y cubre todos los casos. | La verificación cubre el código, no los datos. Un error que solo aparece con volumen real se detecta después del merge. |
| El evento no puede perderse. | La entrega es at-least-once hasta el adaptador. El efecto en el sistema del proveedor depende de que su API acepte un reintento sin duplicar la operación. |
| La alternativa C es la única que cumple los tres criterios. | La alternativa C cumple integridad e independencia. En trabajo por integración adicional cuesta más que la A en el primer caso y menos a partir del segundo. |
