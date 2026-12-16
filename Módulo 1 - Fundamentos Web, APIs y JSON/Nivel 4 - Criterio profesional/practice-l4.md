# Nivel 4 - Práctica: Solution Review

## 1. Cálculo de solicitudes diarias
$$
\frac{60/s}{5/s} => 12 * 60/m => 720 * 24/h = 17.280/d
$$
## 2. Posibles problemas y riesgos

#### 1. **Frecuencia x Cantidad:**
Consultar cada 5 segundos por la cifra indicada aumenta el uso de recursos operativos, reduciendo la disponibilidad de los mismos para otras tareas.
#### 2. **Frecuencia x Latencia:**
La reiteración de productos puede verse ralentizada si el programa no está diseñado para manejar más de 100 elementos simultáneamente, y si también a su vez solo puede gestionar una consulta por vez, la lógica de reintento podría detectar que no se recibió ninguna respuesta de una segunda petición (rechazada por el propio programa por proceso ya activo) y reejecutar las consultas (solo en caso de que estuviera mal diseñada, ya que el programa debería detectar y desactivar el reintento si ya tiene el proceso activo, hasta que finalice).
#### 3. **Cantidad x Costo:**
Además de la frecuencia, si no hay nuevos cambios a detectar, cada operación derrochará presupuesto de forma innecesaria (si se cobra por ejecución).
   No obstante, aunque se podría pensar en implementar operaciones por eventos, un alto margen de volumen de transacciones (cambio de stock) como modificaciones (precio, descripción, etc) podría hacer considerar como mejor opción la operación por frecuencia (si son 17.280 peticiones diarias por frecuencia, en un caso de altas transacciones, por eventos podrían ejecutarse hasta el doble o más; no es lo mismo 2 ejecuciones en diez segundos que 400 eventos en un segundo, respectivamente). Es por esto que este factor está sujeto a determinadas condiciones, tratando de encontrar un equilibro de beneficio/costo admisible.
#### 4. **Config.js:**
Este archivo debe declararse obligatoriamente dentro del archivo `.gitignore`, ya que almacenan tokens sensibles (por ejemplo que incluya la autorización necesaria para la ejecución de las consultas).
#### 5. **Errores:**
Que solo sean registrados en console.log demuestra una ineficiencia del seguimiento de trazabilidad, ya que la consola imprime otras líneas de información que puede no ser relevantes para el diagnóstico del sistema. Deben o deberían ser estrictos de archivos logs (es aceptable si son utilizados en entornos de desarrollo o testing).
#### 6. **Query `skip`:**
Si se consulta siempre sobre los primeros 100 productos, esta query pasa a ser innecesaria, aumentando ligeramente (o imperceptiblemente) la latencia y costo de ejecución.
#### 7. **Límite de 100:**
Consulta los mismos productos, excluyendo la posible existencia de más productos. Si es a conciencia, no habría inconvenientes. Si no lo es, la empresa estaría perdiendo información valiosa que puede utilizar para estudios de mercado, por ejemplo, por lo que debería ser incremental (`skip` tomaría sentido).
#### 8. **Reintentos:**
El retry se hace hasta recibir una respuesta. Si no existe un tiempo máximo de espera, puede quedar el sistema esperando indefinidamente.

## 3. Dictaminar severidad, impacto y recomendación

> <ins>**NOTA:** Aclaración</ins>
>
> Se entiende por:
> 1. Severidad: Urgencia/prioridad/Requiere revisión.
> 2. Impacto: Qué tan negativa es la consecuencia sobre el negocio. Menor puntaje, más tolerable.
> 3. Recomendación: Posible solución o sugerencia.

| Problema / Riesgo         | Severidad | Impacto | Recomendación                                                                                   |
| ------------------------- | --------- | ------- | ----------------------------------------------------------------------------------------------- |
| **Frecuencia x Cantidad** | 5/10      | 3/10    | Reconsiderar ampliar el tiempo de frecuencia.                                                   |
| **Frecuencia x Latencia** | 7/10      | 8/10    | Rediseñar la solución para que sea reescalable en cuánto a gestión de volumen.                  |
| **Cantidad x Costo**      | 8/10      | 8/10    | Realizar un estudio o análisis del impacto de operación sobre el costo/beneficio a largo plazo. |
| Config.js                 | 10/10     | 10/10   | Además del `.gitignore`, implementar encriptación de secretos (como dotenvx).                   |
| **Errores**               | 6/10      | 2/10    | Almacenarlos en logs, con respectiva fecha, hora y stack (línea específica del archivo).        |
| **Query `skip`**          | 2/10      | 1/10    | Revisar requerimientos sobre consultas de productos.                                            |
| **Límite de 100**         | 9/10      | 9/10    | Ídem.                                                                                           |
| **Reintentos**            | 8,5/10    | 7/10    | Examinar lógica de reintentos actual y ajustar detalles si es necesario.                        |
## 4. Documentación de DummyJSON sobre `limit/skip`

Propone esta combinación de límite y exclusión de registros al momento de recuperar como método de paginación. Eficientiza el manejo de grandes volúmenes de elementos.

## 5. Escenario de polling vs eventos

Como en lo descrito en el [punto 2.3](#3-cantidad-x-costo).

## 6. Node.js vs Power Automate vs n8n vs Make

Se comparan las conveniencias e inconveniencias de utilizar cada herramienta como solución.

### 6.1 Node.js

Necesita haber instalado Node.js, crear la API con la consulta, lógica de reintento y de demás procesos, a su vez que incorporar conectores o API keys para consultas a otras APIs.
Si bien con IA puede ser fácil de desarrollar, tiene un poco de inconveniencia al tener que generar la solución desde cero (aún implementando librerías), diseñar la arquitectura y ejecutar pruebas y criterios de aceptación para considerar que satisface las necesidades, ya que auditar todo el código generado por IA puede ser lento y costoso (si un negocio tiene pérdidas, mientras más se tarde en implementar la solución, mas seguirá perdiendo), debido a su naturaleza de caja negra (mucho código a analizar manualmente, por lo que se decanta en no auditar internamente o solo partes críticas), esperando solamente que los resultados sean los esperados.
Sin explayarme demasiado y retomando el caso competente, es un proceso de relatividad simple, que puede ser auditado tranquilamente por un humano, pero queda sujeto a pruebas y errores para corregir bugs, además que luego tener que planificar dónde desplegarlo y cuánto poder de cómputo sea necesario alquilar para que funcione de forma óptima, sin límite de procesamiento ni exceso desmedido inutilizado (costo perdido innecesariamente).

### 6.2 Power Automate

La ventaja aquí es que es un ecosistema o herramienta donde casi o directamente, se crean flujos procedimentales sin código.
Es una solución conveniente y cómoda (no requiere conocimiento de codificación profundo) para empresas familiarizadas con el ecosistema de Microsoft, donde sus operaciones utilizan a menudo las herramientas. Solo deberán configurarse los nodos de entrada y salida para mantener integridad en los datos (transformación, si es necesario).

### 6.3 n8n y Make

Similar al [punto anterior](#62-power-automate), pero se requiere de una base técnica suficiente para configurar sus procesos (sobre todo n8n).
Tanto Power Automate como estos, no requieren de preparar previamente un entorno de desarrollo para funcionar, sino que ya existen sobre un stack concreto (iPaaS, Plataforma de integración como servicio) con todas las librerías, herramientas, extensiones, APIs key, MCP y demás tecnologías para concretar el flujo de automatización pretendido.
