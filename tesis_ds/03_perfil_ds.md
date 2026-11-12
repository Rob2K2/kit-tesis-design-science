# E3. Perfil de investigación Design Science

*Actualizado el 8 de noviembre de 2026 para que coincida con el IFI final (`entrega_alsie/IFI_ALSIE.md`). La versión anterior, de septiembre de 2026, se conserva en el historial de git; este archivo ya no es una proyección, sino el registro de lo que efectivamente se investigó, construyó y validó.*

## Título final

**Selección de mecanismos de confiabilidad para integraciones asíncronas de sistemas monolíticos con servicios externos**

El título provisional de septiembre ("Arquitectura de referencia para integraciones asíncronas confiables con servicios externos: evaluación en transferencias financieras") describía un artefacto más amplio que el que terminó construyéndose. A medida que el modelo se precisó en E5-E7, quedó claro que la contribución no era una arquitectura de referencia completa, sino el criterio de **selección** de los mecanismos ya conocidos: no se inventan los mecanismos, se determina cuál corresponde a cada fallo. El título final lo refleja sin mencionar la banca ni el caso de laboratorio, que quedan como campo de acción, no como límite de los principios.

## Planteamiento del problema

Los sistemas de origen monolíticos que envían solicitudes a un servicio externo mediante mensajería asíncrona reciben, en algunos casos, una confirmación inicial y obtienen después un resultado que puede repetirse. En ese contexto, un cierre programado del servicio externo puede trasladar la indisponibilidad al usuario y obligarlo a repetir la operación; una respuesta satisfactoria duplicada puede aplicar más de un efecto si el origen no reconoce que corresponde a una transferencia ya procesada; la pérdida de la confirmación inicial deja al origen sin saber si debe reenviar; y una caída del proceso entre la aceptación y la publicación puede perder la solicitud o duplicar su efecto al reiniciar.

El problema de diseño consiste en seleccionar, para cada uno de esos cuatro fallos, el mecanismo de confiabilidad que conserve la solicitud aceptada y evite el efecto repetido. El problema de investigación, registrado en el IFI como problema científico, no es la ausencia de mecanismos: la aceptación durable, la identidad con efecto atómico, la consulta previa, el trabajo pendiente y la conciliación ya existen, documentados por proveedores reales de pagos y mensajería (PayPal, 2026; SIBS, s. f.-a, s. f.-b; RabbitMQ, s. f.-a). La brecha que sostiene la investigación es más estrecha que la formulación inicial: no se identificó una comparación controlada que aísle qué mecanismo y qué garantía corresponden a cada uno de los cuatro fallos de una integración monolítica asíncrona, ni que articule la condición externa en la que esa garantía deja de producirse.

## Pregunta de investigación

**¿Qué mecanismo de confiabilidad corresponde a cada fallo de una integración asíncrona entre un sistema monolítico y un servicio externo, qué garantía produce en el libro del origen y bajo qué condición externa deja de aplicar?**

Es una pregunta prescriptiva de nivel de clase: exige construir y evaluar el artefacto, e incorpora la utilidad de la asignación, no solo la existencia de los mecanismos. Las subpreguntas, alineadas con los cinco objetivos específicos del IFI, son:

1. ¿Cómo se comportaba la conservación de solicitudes y la duplicación de efectos en una integración real, y qué indicadores la caracterizan antes de construir?
2. ¿Qué fundamentos teóricos de confiabilidad, entrega de mensajes e idempotencia sostienen la selección de mecanismos?
3. ¿Qué componentes y relaciones esenciales tiene el modelo teórico que asigna un mecanismo a cada fallo?
4. ¿Cómo se concreta ese modelo en una instancia de laboratorio que permita contrastar las respuestas?
5. ¿En qué medida esa instancia conserva la solicitud aceptada y deja una sola fila de efecto por transferencia, frente a una respuesta de control?

## Objeto de estudio

El objeto de estudio es la confiabilidad de las integraciones asíncronas entre un sistema monolítico y un servicio externo que modifica estado. El servicio histórico (diagnóstico) y las transferencias financieras del laboratorio (validación) no son el objeto: son los dos casos empíricos sobre los que se observó y se contrastó esa confiabilidad. El campo de acción, definido en su propio apartado más abajo, es distinto de ambos casos.

## Objetivos

### Objetivo general

Proponer un modelo de selección de mecanismos de confiabilidad que conserve las solicitudes aceptadas y evite efectos repetidos en integraciones asíncronas de sistemas monolíticos con servicios externos, para precisar en qué fallo corresponde cada mecanismo y bajo qué condición externa deja de aplicar, en los equipos de instituciones financieras de Bolivia que mantienen esas integraciones.

### Objetivos específicos

1. Caracterizar el estado de la conservación de solicitudes y de la duplicación de efectos en integraciones asíncronas de transferencias salientes, mediante indicadores definidos antes de la construcción.
2. Sistematizar los fundamentos teóricos de la confiabilidad, la entrega de mensajes y la idempotencia que sostienen ese campo de acción.
3. Precisar los componentes y las relaciones esenciales del modelo teórico de la selección de mecanismos.
4. Elaborar la propuesta que concreta el modelo y responde al problema científico en un laboratorio de transferencias salientes.
5. Validar esa propuesta en el mismo laboratorio, contrastando si conserva la solicitud aceptada y si se registra un solo efecto por transferencia.

Los cuatro objetivos de septiembre (diseñar variantes, evaluación formativa y rediseño, comparación sumativa) se reorganizaron en estos cinco: el antiguo objetivo de diseñar e implementar variantes se dividió en precisar el modelo (3) y elaborar la propuesta (4), y la evaluación formativa quedó documentada como parte de la construcción (apartado 4.6 del IFI), no como un objetivo propio.

## Tipología del artefacto

El artefacto es una composición de tres tipos, ya cerrada:

- **Modelo:** cuatro componentes (fallo, mecanismo, garantía, condición externa) y un elemento transversal (identidad estable), con cinco relaciones esenciales y tres relaciones transversales (Capítulo III del IFI).
- **Instanciación:** implementación en .NET 10 con SQL Server 2022 y RabbitMQ 4.3.6, con seis componentes en el origen (Receiver, Dispatcher, Recoverer, Applier, Ledger, Logger) más la cámara simulada y el ejecutor de pruebas (Capítulo IV, Anexo B).
- **Principios de diseño:** las cinco relaciones esenciales, formuladas como objetivo-contexto-mecanismo-principio, son la contribución de nivel de maestría; la instanciación es el medio que generó la evidencia, no el aporte.

## Campo de acción

La relación entre cada uno de los cuatro fallos de la integración y el mecanismo que lo cubre, junto con las propiedades que deciden si la solicitud aceptada se conserva y si se registra un solo efecto por transferencia. La evaluación se realizó mediante transferencias financieras salientes simuladas en un laboratorio local (.NET 10, SQL Server, RabbitMQ) con datos sintéticos durante 2026. El mapeo ilustrativo hacia AWS previsto en septiembre no se incorporó al IFI: el Capítulo IV mantiene la instancia local como única evaluada, y la sección 4.8 solo aplica el modelo, de forma ilustrativa y no evaluada, sobre la arquitectura del servicio histórico, con nombres de componentes ficticios. Quedan fuera integraciones síncronas, operaciones de solo lectura, el reintento de un fallo transitorio del intermediario y la evaluación criptográfica.

## Núcleo de la contribución

> El aporte teórico consiste en cinco relaciones esenciales sobre la integración asíncrona entre un sistema monolítico y un servicio externo que modifica estado. Cada una asigna un mecanismo de confiabilidad a un fallo: aceptar y diferir el envío durante un cierre temporal; registrar la identidad y el efecto en una misma transacción frente al resultado repetido; consultar por identidad antes de reenviar cuando la confirmación inicial se pierde; grabar el trabajo pendiente antes de publicar cuando el proceso puede caer; y marcar conciliación cuando no queda un despacho recuperable.

Las relaciones también separan lo que cada mecanismo garantiza de lo que no: una confirmación del intermediario no equivale al procesamiento del servicio externo, y registrar la solicitud no equivale a despacharla. La condición de contorno de septiembre se mantiene: los principios no aplican a integraciones síncronas ni a protocolos sin resultado posterior, y la garantía de la consulta depende de que el servicio externo reconozca la identidad repetida.

## Modelo de fallos y mecanismos (cerrado)

De los ocho fallos identificados en el modelo preliminar de septiembre, se seleccionaron cuatro, con su nombre y mecanismo definitivos:

1. Corte programado - Aceptar y diferir. El servicio externo no acepta solicitudes durante un intervalo conocido; el origen acepta la solicitud, graba la retención y el mensaje en la misma transacción, y despacha al reabrir.
2. Resultado repetido - Identidad y efecto en una transacción. El resultado puede entregarse más de una vez; reservar la identidad y confirmar la fila de efecto en la misma transacción revierte el segundo intento.
3. Confirmación inicial perdida - Consulta antes de reenviar. El origen espera al menos diez segundos, consulta por identidad y no reenvía si el servicio ya tiene la solicitud.
4. Caída local, con y sin trabajo pendiente - Trabajo pendiente antes de publicar y Conciliación. Si el trabajo pendiente se confirmó junto con la aceptación, el reinicio retoma el despacho; si no, la solicitud queda marcada en conciliación, sin debitar ni liberar.

Los otros cuatro fallos del modelo preliminar (resultado tardío o fuera de orden, concurrencia extrema sobre la misma identidad, acumulación después de la recuperación, mensaje no procesable) quedaron fuera del alcance evaluado, tal como se previó en septiembre.

## Fundamentación en la base de conocimiento

La confiabilidad se descompuso según ISO/IEC 25010:2023, en las subcaracterísticas de tolerancia a fallos y recuperabilidad (International Organization for Standardization, 2023), operacionalizadas por fallo. El fallo parcial y la consistencia se fundamentaron en Kleppmann y Riccomini (2026); la idempotencia ante reintentos, en Ding et al. (2023) y Whitaker et al. (2025); la recuperación de estado durable, en Jia y Witchel (2021); los patrones de resiliencia evaluados y descartados, en Mendonça et al. (2025) y Amiri et al. (2023); la inyección de fallos a nivel de servicio, en Meiklejohn et al. (2021); y la posición frente a dividir el monolito en servicios pequeños, en Talaver y Vakaliuk (2023). Estas fuentes modificaron decisiones concretas del modelo (Capítulo II y III del IFI); ninguna se conservó sin cambiar un requisito, un componente o un criterio de evaluación.

## Diseño metodológico

La investigación siguió las seis actividades del DSRM (Peffers et al., 2007): identificación y motivación (Capítulo I); objetivos de solución (objetivo general y específicos); diseño y desarrollo (Capítulos III y IV); demostración (4.5, aplicación ilustrativa); evaluación (4.6); y comunicación (este IFI). Los ciclos de ingeniería e investigación de Wieringa (2014) quedaron documentados por versión en el Anexo B.7: la versión 0 (camino sin fallos), la versión 1 (contraste de la caída local, evaluación formativa) y la versión 2 (ajuste de conciliación al arrancar, tras el hallazgo de la formativa).

## Estrategia de evaluación (ejecutada)

Siguiendo FEDS (Venable et al., 2016):

1. Evaluación artificial formativa (versión 1, 18-19 de octubre de 2026): el fallo local entre aceptación y despacho, sobre cinco repeticiones por respuesta, mostró que la publicación directa perdía el despacho en las cinco pasadas y dejaba la solicitud retenida sin ningún estado de cierre.
2. Rediseño y verificación interna (versión 2, 22 de octubre de 2026): se agregó la conciliación al arrancar para las solicitudes con fondos retenidos, sin trabajo pendiente y sin confirmación del intermediario. La repetición de la formativa sobre este ajuste dejó las cinco pasadas de publicación directa en conciliación y las cinco de trabajo pendiente debitadas.
3. Evaluación técnica sumativa por descomposición (22 de octubre de 2026, verificada de nuevo el 8 de noviembre de 2026): ocho respuestas, dos por cada uno de los cuatro fallos, por treinta repeticiones, doscientas cuarenta ejecuciones en total. Las ocho respuestas dieron el comportamiento esperado en las treinta repeticiones de cada una, sin ninguna excepción.

No se declaró evaluación de campo. La evidencia demuestra comportamiento en condiciones controladas de laboratorio, no utilidad en operación bancaria real.

## Criterios comprometidos (indicadores I1 a I7, Tabla 3 del IFI)

- I1. Pérdida de solicitudes aceptadas, valor esperado 0.
- I2. Efectos duplicados, valor esperado 0.
- I3. Cierre observable de toda operación aceptada, valor esperado 1.
- I4. Repetición manual durante el corte, valor esperado 0 al aceptar y diferir.
- I5. Despacho tras la reapertura, valor esperado menor o igual a 10 segundos.
- I6. Espera antes de consultar, valor esperado 10 segundos.
- I7. Sobrecarga de la aceptación, valor esperado menor o igual a 0,20 respecto de la publicación directa.

Los siete se fijaron el 6 de octubre de 2026, antes de construir, y no se modificaron después de ver los resultados.

## Tipo de contribución reclamada

La contribución es de nivel de clase: cinco relaciones esenciales con sus condiciones de contorno, para integraciones asíncronas estructuralmente similares. En el marco de Gregor y Hevner (2013), la posición es de mejora: los mecanismos ya eran conocidos por la literatura y por los contratos de pago publicados; la evidencia nueva es sobre su asignación, su interacción (las tres relaciones transversales) y sus límites. No se reclama una teoría de diseño con validez universal ni evidencia de más de un contexto independiente.

## Selección y muestra experimental (cerrada)

No hubo participantes humanos. Las unidades experimentales fueron doscientas cuarenta ejecuciones independientes: ocho respuestas, una de control y una del modelo por cada uno de los cuatro fallos, por treinta repeticiones, ejecutadas el 22 de octubre de 2026 y vueltas a verificar el 8 de noviembre de 2026 con el mismo resultado. Cada ejecución reinició el libro, las colas y la cuenta sintética antes de correr.

La cámara simulada ofreció confirmación inicial, consulta por identidad, resultado posterior y reconocimiento de reenvíos con la misma identidad: condiciones de contorno declaradas, no propiedades atribuidas a todas las cámaras reales.

## Cronograma operativo (ejecutado)

- Hasta el 6 de octubre de 2026: perfil, marco teórico, diagnóstico (78 727 órdenes), indicadores y criterios de éxito fijados antes de construir.
- 18 de octubre de 2026: versión 0 construida y verificada (camino sin fallos y reinicio con trabajo pendiente).
- 18-19 de octubre de 2026: evaluación formativa (versión 1) sobre la caída local; hallazgo documentado.
- 22 de octubre de 2026: rediseño (versión 2, conciliación al arrancar) y evaluación sumativa de doscientas cuarenta ejecuciones.
- 28 de octubre de 2026: incorporación de los registros de producción del servicio histórico al diagnóstico.
- 31 de octubre y 5 de noviembre de 2026: predefensa (Luis Roberto Pérez Rios, Ph.D., y Dra. Aidel), con observaciones.
- 6 al 8 de noviembre de 2026: correcciones del IFI contra la rúbrica de 44 criterios y contra las observaciones de la predefensa; autoevaluación en 100 sobre 100; reverificación del artefacto, 240 de 240 ejecuciones reproducidas sin cambios.
- Pendiente, sin fecha fijada: validación del tutor y de la Dra. Aidel sobre esta versión corregida; defensa.

## Plan de análisis (ejecutado)

Para cada ejecución se extrajeron: solicitudes aceptadas, identidades procesadas, filas de efecto, estado final, consultas, reenvíos y el tiempo hasta el despacho posterior a la reapertura. Los criterios binarios se informaron como conteos sobre treinta repeticiones; I5 e I7 se resumieron por mediana, sin rango ni percentil 95 porque el registro guardó solo el cumplimiento, un límite declarado en la Tabla 15 y en el Anexo B.8. Ningún criterio se redefinió después de observar los datos.

Las amenazas a la validez identificadas en septiembre se sostuvieron y se ampliaron en el IFI (4.6): validez de constructo (el laboratorio no es una cámara real), validez interna (la espera de 400 ms en la comprobación separada), validez externa (cuatro fallos, un caso local, sin validación en la nube ni en producción), validez de la conclusión (sin inferencia estadística), y el sesgo del investigador como constructor y evaluador, mitigado por la automatización de la medición en el ejecutor y la trazabilidad de versiones.

## Anexo del artefacto (cerrado)

El Anexo B del IFI incluye los cuatro proyectos .NET (Transferencias.Compartido, Transferencias.Origen, Transferencias.Camara, Transferencias.Ejecutor), el esquema SQL del libro, las variables de configuración, las versiones y comandos (verificar-v0 a verificar-sumativa) y los límites conocidos. El mapeo hacia AWS previsto en septiembre no se incorporó. No contiene nombres, código ni documentos de la entidad bancaria histórica; la sección 4.8 usa nombres de componentes ficticios para la aplicación ilustrativa sobre esa arquitectura.

## Cierre de E3 (actualizado)

El perfil original (E3, septiembre de 2026) proyectaba una arquitectura de referencia con cuatro objetivos y un mapeo hacia AWS; lo que se construyó y defendió es un modelo de selección de cinco relaciones esenciales, con cinco objetivos y sin el mapeo a la nube. Esta actualización del 8 de noviembre de 2026 alinea el perfil con el IFI final, verificado ese mismo día mediante la reejecución completa del artefacto: doscientas cuarenta de doscientas cuarenta ejecuciones, treinta de treinta por respuesta, sin ninguna excepción.
