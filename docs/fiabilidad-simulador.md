# Propuesta de fiabilidad del simulador

Base de revisión `2e90d87`. Esta propuesta define nueve cambios y sus pruebas de aceptación. No modifica la ejecución del simulador. Usar únicamente datos sintéticos, Solana en modo lectura y operaciones simuladas.

## Orden de implementación

1. **Datos de mercado.** En `simulator/index.html`, separar el estado de conexión de la suscripción y de la llegada efectiva de operaciones. Invalidar cotizaciones al perder conexión. Probar primero con reproducción local, sin credenciales.
2. **Posiciones.** En `src/grokdesk/paper.py`, calcular el máximo por unidad o ajustarlo al saldo tras una venta parcial. Evitar que el cambio de cantidad simule una caída de precio.
3. **Persistencia.** Coordinar `ledger.py` y `paper.py` para que ejecución, ticket, posición y diario se confirmen en una transacción. Restaurar el último estado confirmado y esperar un precio nuevo.
4. **Panel.** Proponer una API de solo acceso local sobre PaperDesk. El navegador debe presentar el estado del motor, conservar la parada de emergencia y requerir aprobación humana donde corresponda.
5. **Reproducción.** Versionar los eventos con identificador, orden, tiempo de mercado, tiempo de recepción y lagunas. Fijar reloj y semilla. Separar el resultado ideal de los costes de ejecución y excluir sesiones incompletas de las conclusiones.

## Matriz de aceptación

Antes de integrar cada bloque, conservar una referencia de las pruebas existentes. Adjuntar a la revisión el resultado de cada caso, el commit probado y los diarios de simulación sin secretos.

### 1. P0 · Verificar la recepción de operaciones de PumpPortal

Reproduce una conexión abierta con suscripción rechazada y otra con dos compradores sintéticos distintos.

- [ ] El panel distingue conexión, suscripción y recepción de operaciones. Sin datos válidos se bloquea la entrada y aparece el motivo.

### 2. P0 · Evitar cierres con cotizaciones obsoletas

Interrumpe las cotizaciones con una posición abierta y reconecta con eventos repetidos.

- [ ] No hay cierres con precios caducados. La posición se recupera una sola vez y espera una cotización nueva.

### 3. P1 · Corregir el trailing stop tras ventas parciales

Compra en la simulación, vende el 50 % y mantén el mismo precio. Después simula una caída que cruce el umbral configurado.

- [ ] La venta parcial no provoca otro cierre por sí sola. La caída posterior sí activa la regla configurada.

### 4. P1 · Registrar cada operación de forma atómica en SQLite

En una base SQLite de prueba, fuerza un fallo entre el registro de ejecución y el saldo. Repite con dos ventas simultáneas.

- [ ] El fallo revierte toda la operación. No hay doble gasto, saldos negativos ni compras duplicadas por ticket.

### 5. P1 · Unificar el motor Python y el dashboard

Compara una misma sesión en el panel y en PaperDesk. Activa la parada de emergencia.

- [ ] Posiciones, saldos y cierres coinciden. El panel no calcula operaciones por separado y respeta la parada.

### 6. P1 · Recuperar sesiones del tracker tras reinicios

Guarda una sesión pausada con posiciones abiertas, reinicia y vuelve a cargarla.

- [ ] Se conservan saldo, máximos, costes, historial y pausa. No se repiten operaciones ni se decide con precios antiguos.

### 7. P2 · Grabar eventos de mercado para reproducir sesiones

Reproduce una grabación con duplicados, eventos desordenados y una laguna de datos.

- [ ] Cada evento válido se procesa una vez y la cobertura incompleta queda identificada.

### 8. P2 · Construir un backtest reproducible

Ejecuta dos veces la misma grabación con semilla, reloj y parámetros idénticos. Modifica después un evento futuro.

- [ ] Ambas ejecuciones iniciales generan el mismo diario y saldo. El cambio futuro no altera decisiones pasadas.

### 9. P2 · Evaluar resultados netos y calidad de los datos

Compara los escenarios ideal y con fricción sobre las mismas sesiones. Incluye una sesión incompleta.

- [ ] El informe separa costes, tamaño de muestra y cobertura. Explica las exclusiones y evita sacar conclusiones con datos insuficientes.
