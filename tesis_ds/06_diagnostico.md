# E6. Diagnóstico con indicadores y criterios

## Función del diagnóstico

El diagnóstico cumple dos funciones de Design Science. La primera es aportar evidencia de que el problema existe antes de construir. La segunda es fijar la línea base y los criterios con los que se juzgará cada respuesta arquitectónica. Los valores esperados de este documento quedan comprometidos antes de la construcción; modificarlos después de observar resultados invalidaría la evaluación.

## Evidencia de existencia del problema

Al cierre original de esta etapa, el 6 de octubre de 2026, no se disponía de acceso al sistema histórico ni a sus registros de producción. Por ello, no se inventó entonces una frecuencia ni un costo monetario del caso recordado por el tesista, y la evidencia se apoyó en tres fuentes de distinta fuerza.

| Fuente | Qué acredita | Límite |
|:--|:--|:--|
| Testimonio profesional del tesista | En una integración saliente real ocurrieron resultados satisfactorios duplicados, cierres programados de aproximadamente cinco minutos y reenvíos iniciados por el usuario. | No cuantifica frecuencia ni impacto. Los registros incorporados el 28 de octubre de 2026 corroboraron el resultado duplicado y el reenvío, y la configuración inspeccionada el 29 de octubre fijó el corte en quince minutos; la duración de cinco minutos sigue apoyada solo en el testimonio. |
| Contratos operativos de proveedores de pago | PayPal (2026) documenta reintentos con identidad estable cuando la respuesta es incierta. SIBS (s. f.-a, s. f.-b) documenta notificaciones asíncronas entregadas al menos una vez, duplicadas, retrasadas o desordenadas, y prescribe consulta de estado para recuperación. | Describen la clase de integración, no el sistema histórico del tesista. |
| Literatura y plataformas examinadas en E4 y E5 | Los fallos parciales, las reentregas y la necesidad de idempotencia están documentados para mensajería y flujos durables (Ding et al., 2023; Kleppmann & Riccomini, 2026; RabbitMQ, s. f.-b). | No mide la frecuencia del problema en instituciones financieras bolivianas. |

La combinación satisfacía el mínimo de una fuente de práctica y una fuente documental, pero no una línea base organizacional cuantitativa. Esa ausencia se declaró entonces como una limitación del estudio, no como un dato que pudiera estimarse.

### Evidencia de producción incorporada el 28 de octubre de 2026

Con posterioridad al cierre original de E6, el tesista obtuvo extractos agregados de cuatro tablas operativas del servicio web histórico que intermediaba con la cámara de compensación: `ach_datos` (estado de cada orden), `ach_mensaje` (marca de tiempo de cada mensaje intercambiado), `ach_operror` (bitácora de incidencias) y `ach_respuesta` (resultado por el lado destinatario). El periodo cubierto va del 8 de agosto de 2017 al 30 de mayo de 2020, unos treinta y tres meses, sobre 78 727 órdenes. Los extractos no incluyen número de cuenta, documento de identidad, titular ni importe; solo identificadores de evento, código de estado y fecha. Esta incorporación no reabre el cierre de E6 ni modifica los valores esperados de la siguiente sección, fijados el 6 de octubre de 2026. En el documento institucional forma parte del cuerpo del Capítulo I, porque es un resultado del diagnóstico. No es un anexo: los anexos reservan instrumentos, manuales y material complementario, y no entran en el cómputo de páginas que va de la introducción a las recomendaciones.

#### Arquitectura inspeccionada

La inspección alcanzó el código de los tres componentes que participaban en el envío. Para proteger la identidad de la institución, se los designa con nombres ficticios y la correspondencia con los nombres reales no se registra en este repositorio.

| Nombre ficticio | Función | Interfaz |
|:--|:--|:--|
| Portal de operaciones | Aplicación web donde el operador presenta y autoriza la transferencia | Llama al servicio de originación y lee el estado directamente de la base |
| Servicio de originación | Valida la franja horaria, arma y firma el mensaje inicial, lo envía a la cámara y expone la consulta de una orden por su identidad | Es llamado por el portal y por el servicio de mensajería; llama a la cámara |
| Servicio de mensajería | Recibe la orden entrante, responde con el mensaje de aceptación y recibe el resultado final | Es llamado por la cámara; llama a la cámara y al servicio de originación |
| Base de datos operativa | Libro compartido de órdenes, mensajes, incidencias y franjas horarias | Escrita por los dos servicios y leída también por el portal |

```mermaid
flowchart LR
    subgraph origen["Sistema de origen"]
        portal["Portal de operaciones"]
        originacion["Servicio de originación"]
        mensajeria["Servicio de mensajería"]
        libro[("Base de datos operativa")]
    end
    camara["Cámara de compensación"]
    portal -->|"solicitud de envío"| originacion
    originacion -->|"mensaje inicial"| camara
    originacion -->|"consulta por identidad"| camara
    camara -->|"orden entrante"| mensajeria
    mensajeria -->|"aceptación"| camara
    camara -->|"resultado final"| mensajeria
    mensajeria -->|"estado de la orden"| originacion
    originacion --- libro
    mensajeria --- libro
    portal -.->|"lectura de estado"| libro
```

De esa inspección salen dos precisiones que el testimonio no permitía fijar. La primera es que el rechazo por horario ocurre en el servicio de originación, antes de grabar la orden: consulta la tabla de franjas horarias con la hora del momento y el tipo de día, y si ninguna franja habilitada la contiene devuelve un código propio de ciclo no habilitado, con el texto que indica revisar los horarios e intentarlo más tarde. El portal, que espera el código de aceptación, muestra ese error y pide comunicarse con el área técnica. No hay conservación de la solicitud ni reintento posterior: la operación termina ahí. La configuración conservada en esa tabla define, para los días hábiles, dos cortes de quince minutos entre franjas, y para fines de semana una sola franja continua; la comparación es estricta en ambos extremos, de modo que los instantes de borde también quedan fuera. Los cinco minutos que registra E2 provienen del testimonio y corresponden a una reducción posterior que el extracto no contiene. El criterio del laboratorio no depende de esa duración: mide el despacho dentro de los diez segundos siguientes a la reapertura, sea el corte de cinco o de quince minutos.

La segunda precisión es que la cámara ya ofrecía una operación de consulta de una orden por su identidad, y que el servicio de originación la exponía hacia adentro. El uso que el código le daba era puntual: el servicio de mensajería la invocaba para decidir si reenviaba su mensaje de aceptación ante una orden entrante repetida. No se usaba para resolver la confirmación inicial perdida en el lado que origina el envío. Esto sitúa la consulta por identidad como una capacidad disponible en la cámara del caso y no solo como una práctica documentada por proveedores extranjeros; a la vez muestra que estaba aplicada a un fallo distinto del que motiva el mecanismo propuesto.

Dos de los cuatro componentes de confiabilidad que motivan este estudio quedaron registrados por el propio sistema histórico, con dos instrumentos distintos que coinciden entre sí. El reenvío por pérdida de confirmación aparece en `ach_operror` como "Mensaje 3A reenviado por D09." (46 casos) y, de forma independiente, en `ach_mensaje` como mensajes de tipo "3A REENV" y "3B REENV" (110 y 89, respectivamente). El resultado duplicado aparece en `ach_operror` como "Mensaje 4A duplicado." (198 casos) y, con otro literal del mismo código, como "Mensaje 2A duplicado" o "Mensaje 2A duplicado." (81 casos en conjunto). Ninguna de las dos coincidencias prueba una frecuencia precisa, porque los dos registros de un mismo fenómeno no necesariamente cuentan el mismo evento una sola vez; sí prueba que el fenómeno no es un recuerdo aislado.

| Hallazgo | Total 2017–2020 | Tabla y filtro |
|:--|--:|:--|
| Órdenes totales | 78 727 | `ach_datos` |
| Aceptadas | 76 606 (97,3 %) | `ach_datos.datestado = 4` |
| Rechazadas | 1 930 (2,45 %) | `ach_datos.datestado = 3` |
| En error | 160 (0,2 %) | `ach_datos.datestado = 5` |
| Sin resolver, estado inicial | 31 | `ach_datos.datestado = 1` |
| Error de red `RA08` (en tránsito) | 444 | `ach_datos.datcoderror` |
| Error de red `RA08` sin transacción al corte | 1 | `ach_datos.datestado=5, datnrotrans=0, datcoderror='RA08'` |
| Reenvío automático por D09 | 46 | `ach_operror.operrdesc` |
| Mensajes de reenvío 3A/3B | 110 / 89 | `ach_mensaje.menstipo` |
| Resultado 4A duplicado | 198 | `ach_operror.operrdesc` |
| Resultado 2A duplicado | 81 | `ach_operror.operrdesc` |

El desglose anual muestra que el volumen creció de forma sostenida. La fila de 2020 no es un año completo: la última orden tiene fecha de proceso del 30 de mayo de 2020 y la última incidencia de la bitácora es del 24 de mayo de 2020. Comparar ese conteo con el de 2019, sin esta salvedad, haría parecer que el problema disminuyó cuando solo se observaron cinco meses.

| Año | Órdenes | Rechazadas | `RA08` | Dup. 2A | Dup. 4A | Reenvío D09 | Estado inicial sin resolver |
|:--|--:|--:|--:|--:|--:|--:|--:|
| 2017 (desde agosto) | 2 594 | 128 | 11 | 2 | 4 | 0 | 3 |
| 2018 | 17 030 | 497 | 150 | 20 | 64 | 0 | 14 |
| 2019 | 39 266 | 851 | 226 | 46 | 111 | 38 | 3 |
| 2020 (hasta el 30 de mayo) | 19 837 | 454 | 57 | 13 | 19 | 8 | 11 |

Esos conteos, leídos por cada mil órdenes del mismo periodo, evitan que el año incompleto distorsione la comparación. El error de red `RA08` pasa de 4,24 en 2017 a 8,81 en 2018, baja a 5,76 en 2019 y queda en 2,87 en los cinco meses de 2020. El resultado 4A duplicado sigue la misma forma: 1,54; 3,76; 2,83 y 0,96. El año de mayor volumen, 2019, no es el de mayor incidencia. La figura siguiente muestra otra cosa: el total de cada incidencia en todo el extracto, para que la magnitud absoluta se lea de un vistazo. No repite la tabla anual.

```mermaid
xychart-beta
    title "Incidencias entre agosto de 2017 y mayo de 2020"
    x-axis ["RA08", "4A duplicado", "2A duplicado", "Reenvio D09", "Estado inicial", "RA08 sin cierre"]
    y-axis "Casos" 0 --> 500
    bar [444, 198, 81, 46, 31, 1]
```

El reenvío automático por D09 no aparece en 2017 ni en 2018 y se concentra en 2019 y 2020; esto es compatible con un cambio posterior en el código o en el comportamiento de la cámara, pero los extractos disponibles no permiten distinguir entre ambas causas. Las 31 órdenes que, a lo largo de todo el periodo, quedaron en estado inicial sin avanzar nunca son el hallazgo más directo para I1 y I3: una solicitud que el sistema aceptó y de la que no queda un desenlace observable. El error `RA08` fue frecuente en tránsito (444 apariciones) pero casi siempre se resolvió antes del corte de los datos, con una sola orden todavía sin transacción; esto no permite afirmar que el mecanismo de recuperación histórico fuera adecuado, solo que la mayoría de esos casos no permaneció en el estado más grave observado.

Este apartado no identifica a la entidad ni a la cámara de compensación, en consonancia con la decisión registrada en `02_delimitacion.md` de abstraer el antecedente como una arquitectura genérica.

## Línea base

La línea base cuantitativa será la variante de control de cada escenario, medida en el laboratorio con datos sintéticos y el mismo simulador. No se presentará como el desempeño histórico del banco.

| Escenario | Variante de control | Comportamiento esperado antes de medir |
|:--|:--|:--|
| Cierre programado | Rechazo inmediato al usuario | La solicitud no queda pendiente y el usuario debe repetirla. |
| Resultado duplicado | Comprobar existencia y después aplicar el efecto, en pasos separados | Dos entregas concurrentes pueden producir dos efectos. |
| Confirmación inicial perdida | Reenvío inmediato sin consulta | El efecto remoto puede duplicarse o el resultado puede quedar desconocido. |
| Fallo local | Publicar después de modificar el estado local, fuera de la misma transacción | La solicitud aceptada puede perderse al reiniciar. |

Los conteos de esa línea base se obtendrán durante la evaluación y no se usarán para reescribir los umbrales de esta sección.

## Indicadores

### I1. Pérdida de solicitudes aceptadas

- **Definición:** proporción de solicitudes confirmadas al usuario que, después del fallo o reinicio, no tienen un registro recuperable con su identidad.
- **Fórmula:** solicitudes aceptadas sin registro recuperable / solicitudes aceptadas.
- **Unidad:** proporción.
- **Fuente:** registro automático de cada ejecución.
- **Línea base:** desconocida en producción; se medirá en la variante de publicación directa.
- **Valor esperado de la variante durable:** 0.

### I2. Efectos de negocio duplicados

- **Definición:** cantidad de transferencias cuya identidad de negocio produjo más de un débito o más de una liberación definitiva.
- **Fórmula:** transferencias con más de un efecto definitivo / transferencias con al menos un resultado procesado.
- **Unidad:** proporción.
- **Fuente:** libro sintético de efectos y tabla de identidades procesadas.
- **Línea base:** desconocida en producción; se medirá en la variante de comprobación separada.
- **Valor esperado de la variante atómica:** 0.

### I3. Operaciones observables al cierre

- **Definición:** proporción de solicitudes aceptadas que terminan debitadas, rechazadas con retención liberada o marcadas para conciliación.
- **Fórmula:** solicitudes en estado terminal o conciliable / solicitudes aceptadas.
- **Unidad:** proporción.
- **Fuente:** estado final registrado.
- **Línea base:** se medirá en cada variante de control.
- **Valor esperado:** 1 en todas las variantes que declaren aceptación. Una variante que rechaza antes de aceptar no entra en el denominador.

### I4. Repetición manual durante el cierre

- **Definición:** cantidad de solicitudes que el simulador de usuario debe volver a enviar después de un rechazo por cierre.
- **Fórmula:** reenvíos manuales / solicitudes presentadas durante el cierre.
- **Unidad:** proporción.
- **Fuente:** registro del cliente simulado.
- **Valor esperado de la aceptación durable:** 0.
- **Valor esperado del rechazo inmediato:** puede ser mayor que 0 y constituye la línea base de comparación.

### I5. Tiempo hasta el despacho posterior

- **Definición:** tiempo transcurrido desde que el simulador declara la reapertura hasta que se inicia el primer intento de envío de cada solicitud pendiente.
- **Unidad:** segundos.
- **Fuente:** marcas de tiempo del despachador.
- **Valor esperado:** menor o igual a 10 segundos para cada solicitud pendiente.
- **Resumen:** se reportarán mediana, rango y percentil 95.

### I6. Espera antes de consultar

- **Definición:** tiempo desde que vence el plazo de recepción de 1B hasta que se inicia la consulta por identidad.
- **Unidad:** segundos.
- **Fuente:** marcas de tiempo del componente de recuperación.
- **Valor esperado:** 10 segundos en el laboratorio, confirmado por el tesista el 6 de octubre de 2026.
- **Justificación:** SIBS (s. f.-a) recomienda consultar cada 5 a 10 segundos en flujos de corta duración. Se adopta el límite superior de ese intervalo. Este plazo no es el mismo que I5: I5 mide el inicio del despacho después de la reapertura; I6 mide la espera después de perder 1B y antes de consultar el estado.

### I7. Sobrecarga del camino sin fallos

- **Definición:** incremento del tiempo de aceptación local de la variante con persistencia durable respecto de la variante que responde sin dejar trabajo pendiente.
- **Fórmula:** (mediana durable − mediana directa) / mediana directa.
- **Unidad:** proporción.
- **Fuente:** ejecuciones sin fallo inyectado, separadas de los cuatro escenarios.
- **Valor esperado:** menor o igual a 0,20, confirmado por el tesista el 6 de octubre de 2026.
- **Límite de interpretación:** mide solo la aceptación local, no la validación de la institución receptora ni el cierre de la transferencia.

## Criterios de éxito fijados antes de construir

1. I1 = 0 en la variante de conservación durable.
2. I2 = 0 en la variante de efecto atómico.
3. I3 = 1 para toda solicitud aceptada.
4. I4 = 0 cuando la respuesta elegida es aceptar y diferir.
5. I5 ≤ 10 segundos para cada solicitud pendiente.
6. I6 = 10 segundos antes de consultar tras la pérdida de 1B.
7. I7 ≤ 0,20 de sobrecarga en la aceptación local sin fallos.

Estos criterios no se ajustarán después de conocer los resultados. Si una variante no los cumple, el resultado se informará como incumplimiento.

## Declaración contra el ajuste posterior

Los umbrales anteriores se establecen el 6 de octubre de 2026, antes de diseñar la implementación definitiva y antes de ejecutar la evaluación. La línea base experimental podrá conocerse recién al medir las variantes de control; esa medición no autoriza a cambiar los valores esperados.

## Fuentes de contexto confirmadas

El tesista confirmó el 6 de octubre de 2026 el uso de la documentación operativa de PayPal y SIBS como evidencia de la clase de problema. Esas páginas no describen el banco histórico ni sustituyen una línea base de producción.

PayPal (2026) exige el encabezado `PayPal-Request-Id` para que un reintento con la misma identidad devuelva el estado de la solicitud anterior y no capture el pago otra vez. Si el encabezado se omite, PayPal duplica la solicitud. Dos solicitudes simultáneas con la misma identidad pueden hacer que la segunda falle.

SIBS (s. f.-b) entrega notificaciones de forma asíncrona, al menos una vez, sin orden garantizado. La misma notificación puede llegar varias veces y el comercio debe procesarla con `transactionID` de modo idempotente. SIBS (s. f.-a) indica consultar el estado cuando falta la notificación, y recomienda un intervalo de 5 a 10 segundos en flujos breves. Las acciones de negocio solo proceden ante un estado final.

## Cierre de E6

Cada indicador tiene definición operacional, fórmula o unidad, fuente y valor esperado fijado antes de construir. La línea base de producción no existe como línea base organizacional con fórmula y meta declaradas antes de construir, y se sustituye, de forma declarada, por las variantes de control del laboratorio. La evidencia del problema combina testimonio, literatura, contratos operativos de pago y, desde el 28 de octubre de 2026, extractos agregados de producción del servicio histórico. E6 queda cerrada el 6 de octubre de 2026. La evidencia incorporada ese día, con su desglose anual y la figura de barras de los totales del periodo, refuerza que el problema existe y no modifica los criterios de éxito ni los valores esperados fijados en la fecha de cierre. El año 2020 del extracto llega solo hasta el 30 de mayo.
