# Nivel 4 - Criterio profesional - Teoría

## 1. Variables de decisión

Factores importantes a examinar, estudiar, estimar y valorar para determinar si una integración es adecuada y/o necesaria ante determinadas situaciones.

- **Necesidad:** Diagnosticar si resuelve un problema real (costos, efectividad, latencia), y qué puede ocasionar no implementarlo (gravedad de consecuencias a corto, mediano y largo plazo: pérdidas de inversión, ventas, competitividad, etc).

- **Frecuencia:** Relacionada a la frecuencia del problema o flujo de datos e implementar una solución:

  - **Repetitiva:** Segundos o minutos. Considerar priorizarla, ya que por muy poco que sea el daño o ineficiencia de éste, se acumula en el tiempo (daño y/o retrasos).
    Ejemplo de tipos de soluciones: WebHooks o APIs.

  - **Excepcional:** Diaria o mensual. No afecta el funcionamiento normal del negocio, por lo que se posterga.
    Ejemplo de solución: Batchs programados.

- **Volumen:** Cantidad de información o datos que pueden verse afectados.

- **Latencia:** Tiempo de espera de resultados. Dependerá de la tolerancia permitida en el negocio.

- **Criticidad:** Relacionado a la necesidad, qué tan crucial resulta su implementación en base a:

  - Si su ausencia afecta la estabilidad del sistema (operatibilidad, seguridad).

  - Falta de monitorización de errores, estados o procesos que causan lentitud o fallas inesperadas en el negocio.

  - Inexistencia de métodos de respaldo de información.

  - Reemplazo de procesos heredados u obsoletos que afecten los resultados o *pipelines* (conjunto de procesos que transforman una entrada en una salida específica que será consumida por otro proceso o sistema).

  - Ausencia de herramientas de trazabilidad de resultados en procesos claves o KPIs (relacionado a monitorización).

- Estos son algunos ejemplos, y dependerá de la prioridad o relevancia sobre el negocio (omitir, dejar pasar o no).

- **Costo:** Inversión inicial, si es alta o baja, si está dentro del presupuesto del equipo de desarrollo o empresa/negocio, costo de mantenimiento, cuantía y tiempo de retorno aceptable y tolerable respectivamente.

- **Seguridad:** Si la integración procesará datos sensibles, críticos o no escenciales (se admite pérdida de información). Esto es para establecer la granularidad de restricciones y cifrado correspondientes.

- **Límites:** Restricciones a tener en cuenta:

  - **De software:** compatibilidad del sistema vigente así como la cantidad restringida de conexiones (como APIs keys) o falta de tipos de conexiones específicas.

  - **De hardware:** falta de poder de cómputo para manejar la integración (velocidad, peticiones), no satisfaciendo los criterios de aceptación.

- **Operación:** El tiempo o momento de actividad y resilencia requerida para la mitigación correcta y eficiente del inconveniente.

- **Alternativas:** Antes de considerar adherir una integración, analizar las herramientas o funcionalidades de los sistemas corporativos existentes (AWS, Google Cloud, Azure, otros terceros o personalizados) que puedan brindar y satisfacer una solución adecuada, siendo más "orgánica" o nativa, para evitar costos y complejidad innecesaria.

## 2. Polling

Polling es una técnica de consulta automática cronometrada en determinados intervalos de tiempo.

Al no ser un método que acciona mediante un evento externo, sino por sí misma, debe analizarse en qué situación es conveniente aplicarse por los costos continuos y riesgos que conlleva.

Esto dependerá de distintos escenarios:

- **Frecuencia:**

  - **Válido:** Si su rango de tiempo de ejecución es amplio (horas, diara, semanal, mensual, trimestre, etc).

  - **Inválido:** Para consultas con diferencia de segundos o minutos, resultando una acumulación de costos innecesarios si no trae datos nuevos.

- **Rate limits:**

  - **Válido:** Un número de reintentos razonable si una consulta falla, dejando nuevamente la posibilidad de consulta en el próximo período de ejecución si no se logra concretar la comunicación.

  - **Inválido:** Un rango de reintentos demasiado amplio (incluyendo la frecuencia de intentos originales de consulta), arriesgándose el cliente a recibir bloqueo por parte del servidor o acumular en memoria una gran cantidad de conexiones abiertas, posibilitando un colapso si no fue bien gestionado.

- **Costo:**

  - **Válido:** Si el tipo de operación a realizar conlleva poco tiempo o consume pocos o escasos recursos (*pay-to-use*; vinculado a frecuencia), o si es de funcionamiento crítico, dispuesto a pagar un alto precio por el beneficio.

  - **Inválido:** Si el precio a pagar es más alto que el valor que aporta la solución o resultado (ineficiencia de costo).

- **Volumen:**

  - **Válido:** El volumen está estrechado con la necesidad del negocio, por lo que un gran procesamiento de datos a una determinada hora del día o generación de respaldos críticos por hora pueden ser escenarios válidos.

    Esta carácterística está condicionada por costos de operación y frecuencia.

  - **Inválido:** Sujeto al criterio del encargado de implementar una solución, en este caso el propio polling: tendrá que tener en cuenta al menos la cantidad de información a procesar y frecuencia, que estará correlacionado a costo y carga (eficiencia y efectividad, en general). Las mismas condiciones descriptas en el punto válido al fin y al cabo. Todo esto hará al volumen un factor decisivo o no.

- **Carga:**

  - **Válido:** Si los recursos necesarios para realizar y completar la operación son justificables (relación costo-frecuencia-volumen).

  - **Inválido:** Consumo excesivo de los mismos en el servidor (el cual también se encarga de procesar solicitudes de otros clientes o tareas internas).

- **Duplicados:**

  - **Válido:** Se admite redundancia de datos para asegurar la integridad de la información del negocio, así también el costo ligado al reprocesamiento.

  - **Inválido:** Redundancia no deseada. Los datos procesados por primera vez deben poseer un estado *PROCESADO* para evitar esto o al menos los que llegaron a procesarse antes de que el polling falle durante su ejecución y se realize el reintento sobre los mismos datos. Si bien es el mismo concepto de idempotencia (desarrollada en el nivel anterior), funciona más en lógica de procesamiento del negocio, mientras que su complementario (el desarrollado) es a nivel de red.

- **Ventanas de falla (Fallo durante la ejecución):**

  - **Válido:** Tolerable si la operación de polling no es crítica, esperando entonces a la siguiente ejecución.

  - **Inválido:** No tolerable si es operación crítica. En caso de implementar, debe existir una estrategia de reintento, de al menos 1 o 2 intentos adicionales (según costo extra tolerable por ejecución), así como también comprobar si se ha recibido una determinada información, respuesta o resultado luego de un lapso de tiempo para considerar un nuevo reintento (por ejemplo, 10 minutos después de la última ejecución, aunque haya sido también un reintento).

## 3. Polling vs WebHook

"*Polling es simple y controlado por el consumidor, pero puede generar requests innecesarios y latencia. Webhook reacciona a eventos, pero requiere receptor, validación de origen, manejo de retries/duplicados y operación. Depende de requisitos.*"

Adhiero también (como requisitos extras) si el sistema a integrar es antiguo y no posee integración con webhooks, como también el volumen a gestionar: polling para grandes volúmenes generalmente, pero también pueden ser 10 mil peticiones dentro de una hora, conveniendo webhook pero respaldado por el suficiente poder de cómputo para cargas pico (más cola de peticiones, para absorber solamente una parte de la carga).

## 4. Código vs Workflow

Esta sección está relacionada al Nivel 3 del módulo, donde se debe analizar el tipo de integración a implementar en forma de solución.

Aquí las comparativas:

| Variables de decisión    | Código[^1]                                                                                                                                                                                                  | Workflow especializado (n8n/Make)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Workflow corporativo                                                                                                                                                                                                                                                                                        | Sistema/Aplicación nativa                                                                                                                                                                                                                                                                                                    |
| ------------------------ |:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| **Complejidad**          | **Alta**. Debe construirse desde cero, pero permite un nivel determinístico muy detallado sobre su comportamiento.                                                                                          | **Media**. Si bien requiere de conocimientos técnios básicos, no genera una brecha de dificultad sustancial para su implementación.                                                                                                                                                                                                                                                                                                                                                                                                      | **Baja-Media**. Solución accesible para la empresa que ya trabaje sobre un ecosistema empresarial. Suelen ser herramientas ya desarolladas donde solo deben acoplarse al circuito de trabajo.                                                                                                               | **Baja**. Funciones integradas dentro del propio sistema o aplicación. Debe ser la opción primordial al momento de buscar una solución, ya que esto no tendrá generalmente costos de implentación, donde solo deben configurarse ciertos parámetros para su funcionamiento (mucho más sencillo que el workflow corporativo). |
| **Mantenibilidad**       | **Alta**. Requiere actualizarse de acuerdo a nuevas tecnologías, actualizar las existentes (parches de seguridad), y un entendimiento casi exhaustivo sobre cómo y en dónde hay consecuencias ante cambios. | **Media**. Facilidad de comprensión visual sobre el funcionamiento y recorrido esperado de la integración, pero deben aplicarse buenas prácticas de organización y/o módulos ya que un único flujo grande puede dificultar su ilación y causar confusión.                                                                                                                                                                                                                                                                                | **Baja**. Su funcionamiento casi no tendría que ser intervenido si se respeta la forma de trabajar/conexión del ecosistema.                                                                                                                                                                                 | **Baja (automática)**. Al depender de la propia aplicación, el buen funcionamiento queda en manos del proveedor.                                                                                                                                                                                                             |
| **Skills**               | **Alta**. Requiere un conocimiento más especializado sobre el código y arquitectura a trabajar, por lo que solo desarrolladores experimentados pueden crear o modificarlo.                                  | **Media**. Conocimientos básicos sobre entrada y salida de datos, scripts e integración de APIs externas.                                                                                                                                                                                                                                                                                                                                                                                                                                | **Baja**. Generalmente no requieren de conocimiento expecífico para su implementación, por lo que su dificultad dependerá más del UX/UI.                                                                                                                                                                    | **Baja**. Ídem del anterior.                                                                                                                                                                                                                                                                                                 |
| **Gobierno y seguridad** | **Alta**. Permite un diseño granular sobre las necesidades a satisfacer. Tanto su flujo como el nivel de seguridad a implementar pueden adaptarse a ellas, permitiendo un control total.                    | **Media**. La seguridad dependerá más con el tipo de datos a manipular: no sensibles/críticos -  seguridad básica, críticos - se reciban ya encriptados. También afecta la frecuencia en la que son expuestos estos datos durante el envío y recibo a estos tipos de procesos, ya que aunque se transfieran mediante protocolos seguros, aún así pueden ser sujetos de intercepción. Dependerá lógica de negocio. Y en cuanto a la gobernabilidad, se mantiene a buen nivel, casi al del código, gracias a su implementación de scripts. | **Media**. Si bien permite recibir parámetros de configuración para adaptarlo el flujo de la empresa, su gobernabilidad sobre su funcionamiento es limitada, pero ofreciendo un muy buen nivel de seguridad, al poseer las nubes sus propios protocolos y capas especializadas para cualquier tipo de dato. | **Baja**. Es una caja negra donde estos factores dependen totalmente del proveedor, por lo que se recomienda investigar sus políticas de seguridad (liciencias o  ISOs aplicadas) y privacidad (en cuanto a información sensible).                                                                                           |
| **Volumen**              | **Escalable**. Puede adaptarse a cualquier tipo de volumen, el único límite son los recursos de hardware a disposición.                                                                                     | **Media**. La cantidad de datos a procesar y funciones a ejecutar dependerá del plan de pago y del poder computacional ofrecido, cómo también su disponibilidad. No es recomendable para volúmenes gigantescos, sino para tareas más básicas.                                                                                                                                                                                                                                                                                            | **Media**. Ídem anterior, pero generalmente ya se paga por el ecosistema completo (suites o conjunto de herramientas), por lo que el costo puede ser menor, además de estar mejor preparados para este tipo de operaciones masivas.                                                                         | **Fijo**. La capacidad de gestión depende absolutamente de los límites internos establecidos.                                                                                                                                                                                                                                |
| **Costo**                | **Alto**. Al ser una solución 100% adaptable, su estructuración a medida conlleva tiempo de espera (entregables) y pruebas exhaustivas.                                                                     | **Medio**. Según si es mensual o por uso, por ejemplo.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | **Cero-Medio**. Dependerá si el costo ya está incluido dentro del ecosistema pago o si requiere pago para desbloquear determiandas funcionalidades.                                                                                                                                                         | **Cero-Medio**. Según si la funciónalidad es integrada o se requieren extensiones, quepueden ser gratuitas o pagas.                                                                                                                                                                                                          |
| **Observabilidad**       | **Alta**. Cualquier función, estado o proceso puede ser medible hasta el más mínimo detalle (logs, trazabilidad con librerías o aplicaciones externas).                                                     | **Medio-Alta.** Según el nodo (proceso) a medir, el nivel de observabilidad puede variar, ya que en ciertas situaciones se trabaja con APIs externas y estas pueden retornar información detallada o no.                                                                                                                                                                                                                                                                                                                                 | **Medio-Alta**. Generalmente permiten buenos niveles de observabilidad, incluyendo logs.                                                                                                                                                                                                                    | **Cero-Baja**. La recopilación de métricas están condicionadas a la implementación por parte del proveedor, pero generalmente es de un nivel bajo (caja negra).                                                                                                                                                              |
| **Vendor Lock-in[^2]**   | **Bajo**. Te pertenece, puedes desplegarlo en servidores propios o externos.                                                                                                                                | **Alto**. Inexportable, deberás construir el programa desde cero para desplegarlo en alguna alternativa o servidor propio.[^3]                                                                                                                                                                                                                                                                                                                                                                                                           | **Muy alto**. Tu integración o solución depende absolutamente del ecosistema, haciendo que replicarlo desde cero sea altamente costoso.                                                                                                                                                                     | **Total**. Dependes de la continuidad y modernización por parte del proveedor.                                                                                                                                                                                                                                               |

[^1]: En pleno 2026, el costo y tiempo de desarrollo es relativo. Con la revolución de la inteligencia artificial, generar estas integraciones o APIs pueden ser mucho más rápidas y baratas aún si posee una complejidad elevada. Una orquestación bien dirigida mediante SDD (*Spec-Driven Development* o Desarrollo dirigido por especificaciones) u ODD (*Organic Driven Development* o Desarrollo dirigido orgánicamente) 

[^2]: "Secuestro del proveedor" en español, es el nivel de dependencia de una empresa sobre una herramienta o ecosistema, complejizando el traspaso a otras alternativas debido al tiempo y costo que conlleva, siendo más barato quedarse donde está aunque no satisfaga sus necesidades actuales.

[^3]: Reiterando la nota 1, la IA ha abaratado y agilizado la reconstrucción y/o transformaciones de aplicaciones de forma masiva.

## 5. Fallas parciales

La integración recibe un estado `200` pero sin contenido, o no el esperado (contrato no cumplido). Esto es lo que se considera un estado `200 OK` falso.

En esta situación, se recomienda analizar en el cuerpo de la respuesta posibles mensajes de error. Esto permite saber si se trata de un fallo del sistema destino o una modificación en la forma de enviar el contenido (esquema).

Estos errores pueden ser indicios de:

- Error del proveedor.

- Actualización de campos.

- O código heredado el cual no posee documentación al día sobre cambios realizados.

Ante esta situación, no se debe verificar solamente el código de estado, sino campos como `success`, de errores y `message` o cualquier otro que dé noción de fallo.

También, realizar verificaciones para comprobar el esquema o estructura esperada, donde si no es coincidente debe rechazarse, protegiendo el sistema de nuevos errores. Aunque en excepciones, donde el sistema destino provee datos nuevos además de los que venía enviando históricamente y tu sistema no los necesita, estos nuevos datos puede ignorarse ya que no afectan al proceso cotidiano (Tolerant Reader o Consumidor Tolerante).

Y además, comprobar si el endpoint al que se consulta puede quedar en desuso pronto o ser eliminado, correspondiendo actualizar a una nueva versión de éste.

En resumen, nunca debe confiar ciegamente en que siempre recibirá la misma respuesta, por lo que debe aplicar prevenciones.

### 5.1 Resultados parciales

Se recibieron 30 registros de 40 solicitados.

Esto forma parte de la verificación de los datos, donde según lógica de negocio pueden aceptarse esos 30 o rechazarse, pero aplicando registros de logs y alertas para ser revisadas en una auditoría.

### 5.2 ACL y SMH

Son dos métodos defensivos ante un cambio imprevisto sobre el nombre de un campo o varios.

- **Anti-Corruption Layer (Capa Anti-Corrupción):** Se crea un módulo traductor intermediario, donde se busca detectar tanto el nombre nuevo como el antiguo (client_id como antiguo, cliente_uuid como nuevo, por ejemplo). ACL solo trabaja sobre palabras fijas, lo que lo caracteriza como determinístico.

- **Schema Matching Heuristics (Algoritmos heurísticos de Coincidencia de Esquemas):** A diferencia del método determinístico, este se basa en probabilidades. Busca palabras clave como "client", "id", "customer" o "uuid", comprueba el tipo de dato y elige el que mayor coincidencia posea sobre el campo que el sistema interno espera.
  Por ejemplo, pueden existir en una respuesta "client_status" y "customer_uuid"; el método comprueba sus tipos, detecta que el primero posee un valor no número (string o booleano), por lo que lo ignora. Hace lo mismo con el segundo campo y lo acepta (mientras su tipo sea alfanumérico), ya que es el más coincidente con el campo o variable interna que se utiliza en el sistema ("client_id", por ejemplo, donde "client" y "id" son de las palabras buscadas. Además de que la sección "uuid" del campo recibido, sus dos últimas letras coinciden con "id").

Por lo tanto, la utilización del determinismo o del probabilismo en base en patrones de coincidencia, dependerá de que tan rígida debe ser la operación, donde se busca el nombre exacto o se rechaza, o se elige uno que tenga la chance de ser el campo que se busca, y si no lo es, la consecuencia o daño es mínima.

## 6. Seguridad

Debe considerarse la rigurosidad sobre los datos a tratar, ya que una integración sencilla puede tener métodos protección simples, mientras que una más compleja (crítica) requerirá más permisos y verificaciones, haciendo la integración más burocrática (legalidades para evitar sanciones judiciales) y con mayor latencia (bajo rendimiento) al momento de transferir información, y por ende, suba de costos sobre su mantenimiento.

Ahora bien, centrándonos en los aspectos básicos, debemos tener en cuenta:

- Evitar los tokens hardcodeados en producción (solo para desarrollo o testing). Utilizar variables de entorno seguras **siempre** (`.env`), sea producción o no.

- No almacenar información sensible en logs; es innecesario, éstos deben encargarse solamente de la trazabilidad.

- Utilizar los protocolos de transferencias correspondientes (como HTTPS/TLS 1.3, SFTP u otros, y asegurar su vigencia y legitimidad de los certificados).

- No darle acceso innecesario entre los sistemas a conectar, solamente los permisos y funciones escenciales para cumplir el determiando propósito, evitando así sobrecargar responsabilidades, como también gestionar quién y hasta dónde puede acceder (credenciales) y/o manejar la integración.

- Qué datos pueden ser visibles o no: para una persona, más o todos, incluidos desarrolladores. Pero siendo realistas, será inevitable que alguno acceda por motivos de mantenimiento. Por esto, aquellos datos senbiles tendrán que estar encriptados si así se requiere.

## 7. Operación

Relacionado al funcionamiento de la integración a largo plazo. Funciona el primer día o la primera vez, pero:

- ¿Cómo funciona bajo carga constante?,

- ¿A quién se advierte sobre una excepción o fallo?,

- ¿Sus procesos e intervenciones se trazan?,

- ¿Debe mantenerse por alguien, varios o nadie?



Intentando responder:



### 7.1 Carga constante

Debe implementarse mecanismos de observabilidad para verificar que su funcionamiento sea el esperado, ejecución tras ejecución.

Si falla, su reejecución dependerá de cómo fue diseñada (manual o automática (eventos)) y si conserva datos todavía no almacenados (memoria) para continuar su tratamiento. Y para prevenir casos de fallo completo (vacío de memoria), implementar *backups* períodicos.

Entonces, en base a la información recopilada, se hacen los ajustes necesarios.



### 7.2 Advertencias/Alertas

Generalmente, al que realizó la integración, o en su defecto, el responsable de mantenerlo (si hay o corresponde tenerlo).

### 7.3 Auditoría

No basta simplemente generar logs del proceso, sino registrar aquellos que modifiquen la integración y qué cambió. Esto permite tener un historial de cómo funciona el sistema en determinadas configuraciones y quién la originó, para determinar un responsable antes cualquier situación (aunque se espera que ya haya sido asignado previamente para mantenerla).

### 7.4 Mantenimiento

Los encargados asignados dependerá de la complejidad:

- si la integración es muy fiable y entrega los mismos resultados en un 95% de los casos (porcentaje ideal) puede requerir un único responsable, como también que no, si la integración puede resolver por sí misma las excepciones o fallos (que de todos modos, siempre habrá alguien que supervise);

- o si crítica o compleja, donde siempre debería haber un mínimo de dos personas, por una cuestión de disponibilidad de soporte.



## 8. Trade-offs

Contratos y/o decisiones de costo-beneficio, donde se renuncia parcial o totalmente a una característica a cambio de una ventaja mayor o conveniente para una situación.

En las integraciones, puede pesar más sacrificar el rendimiento a cambio de introducir más capas de seguridad y burocracia, rendimiento por sobre altos costos, bajo costo por limitación de poder de cómputo (VPS), etc.

Todo esto pertenece al conjunto de variables explayados en el [punto 1](#1-variables-de-decisión).

Y por ende, si los objetivos cambian, la priorización de estas características también.

El objetivo común siempre va a ser encontrar el punto de equilibrio que cubra la mayor parte de estas áreas (sin dejar de priorizar el objetivo final). O en su defecto, elegir un extremo porque su costo es nulo o tolerable.



## 9. Checklist

Podemos resumir todos los puntos anteriores en una lista:

- Objetivo.

- Contrato.

- Volumen.

- Frecuencia.

- Autenticación.

- Errores.

- Límites.

- Idempotencia.

- Logs/alertas.

- Ownership (acceso/responsable/s).

- Costo.

- Alternativas.
