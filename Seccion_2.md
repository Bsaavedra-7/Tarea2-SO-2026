## 2. Diseño de MonitorRW

`MonitorRW` protege con un mutex el número de lectoras activas y pendientes, el número de escritoras pendientes y la bandera de escritora activa. Las operaciones de entrada registran la solicitud como pendiente y comprueban su condición de admisión en un ciclo `while`. Si deben esperar, `cv.wait(lock)` libera el mutex y lo recupera al despertar. La hebra vuelve a comprobar la condición porque otra pudo adelantarse o el despertar pudo ser espurio. Una vez admitida, la hebra pasa de pendiente a activa y libera el mutex al retornar. El acceso al registro ocurre entre la entrada y la salida, lo que permite que varias lectoras trabajen al mismo tiempo.

| Política | Cuándo entra una lectora | Cuándo entra una escritora |
|---|---|---|
| Lectores | Cuando no hay escritora activa, incluso si hay escritoras pendientes. | Cuando no hay hebras activas ni lectoras pendientes. |
| Escritores | Cuando no hay escritora activa ni pendiente. | Cuando no hay hebras activas. |
| FIFO | Cuando le corresponde el turno y no hay escritora activa. | Cuando le corresponde el turno y no hay hebras activas. |

En FIFO, cada solicitud recibe bajo el mutex un turno consecutivo desde cero. Otro contador indica el próximo turno que puede entrar y avanza con cada admisión. Por ejemplo, si llegan dos lectoras y luego una escritora, la primera lectora avisa al entrar y la segunda puede comenzar a leer mientras la primera sigue activa. La escritora espera hasta que salga la última lectora. Una lectora con un turno posterior a esa escritora debe esperar su salida.

Las tres políticas comparten una variable de condición. La última lectora en salir y cada escritora al salir llaman a `notify_all()`. En FIFO también se avisa al admitir una lectora para que pueda avanzar la siguiente. Despertar a todas permite que la hebra habilitada compruebe su condición aunque las demás también estén esperando. En las políticas de prioridad, un flujo continuo del tipo favorecido puede postergar indefinidamente al otro. En FIFO, una vez asignado el turno, ninguna solicitud posterior puede adelantarse, suponiendo que las hebras progresen y terminen sus operaciones.

Con la traza habilitada, el monitor anota `Pide` al registrar la solicitud, `Entra` al admitirla y `Sale` al liberar el acceso. Usa el identificador lógico `id_hebra` y conserva el turno FIFO de cada hebra activa hasta su salida. En las políticas de prioridad registra −1. Tanto las anotaciones como la copia que devuelve `obtener_traza()` se hacen bajo el mismo mutex, por lo que el orden del vector refleja el orden de las transiciones.
