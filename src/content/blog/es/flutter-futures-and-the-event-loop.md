Un usuario toca **Actualizar** en la app de su banco. La pantalla muestra un spinner, descarga los movimientos recientes y los ordena por fecha. En una cuenta con pocos movimientos, todo parece instantáneo. En una cuenta con diez años de historial, el spinner se detiene justo cuando llegan los movimientos. El método que actualiza usa `await`. ¿Por qué se congelaría ahí?

Mientras la app espera a la red, Flutter puede dibujar frames y responder a toques. Cuando llega la respuesta, decodificar y ordenar los movimientos lleva tiempo en el isolate principal. Sigamos un toque por el bucle de eventos para ver dónde se traba el spinner.

## Seguí un toque a través de las colas

Cada isolate de Dart tiene su propio bucle de eventos. En el isolate principal de Flutter, un handler de toques, el callback de un timer y el trabajo de Dart para un frame necesitan su turno. Cuando un callback sincrónico empieza a ejecutarse, mantiene el control hasta que retorna. Al terminar el trabajo sincrónico actual, Dart vacía la **cola de microtareas** en el orden en que se agregaron los callbacks. Después puede tomar **un evento** de la cola de eventos. Tras ese evento, vuelve a revisar las microtareas.

Intentá predecir la salida de este pequeño programa. El evento dentro de `refresh` representa una respuesta que llega más tarde. Podés pegar el ejemplo completo en DartPad.

```dart
import 'dart:async';

Future<void> refresh() async {
  print('Refresh starts');
  await Future<void>(() => print('Response arrives'));
  print('Refresh resumes');
}

void main() {
  print('Tap received');
  unawaited(refresh());
  scheduleMicrotask(() => print('First microtask'));
  Future<void>.microtask(() => print('Second microtask'));
  print('Tap handler finishes');
}
```

```text
Tap received
Refresh starts
Tap handler finishes
First microtask
Second microtask
Response arrives
Refresh resumes
```

**Refresh starts** se imprime durante el handler del toque. Llamar a `refresh()` ejecuta su cuerpo de inmediato hasta que `await` encuentra la respuesta pendiente. Después, el código que la llamó encola las dos microtareas e imprime su última línea. Aunque el evento de la respuesta se programó primero, las dos microtareas se ejecutan antes. Cuando el future de la respuesta se completa, `refresh` continúa.

![Recorrido animado del ejemplo. main() imprime Tap received. refresh() imprime Refresh starts y se pausa en el await mientras la respuesta espera en la cola de eventos. main() encola dos microtareas y termina. Se ejecutan ambas microtareas, después el evento de la respuesta, y refresh() continúa.](/blog/flutter-futures-and-the-event-loop/event-loop-es.gif)

*El mismo programa, un turno a la vez. El código sincrónico termina, la cola de microtareas se vacía y recién entonces le toca a la cola de eventos.*

¿Y si la primera microtarea programa una tercera? Esa microtarea entra al final de la cola y se ejecuta después de la segunda, pero todavía antes del evento de la respuesta. Si cada microtarea agrega otra, hasta callbacks mínimos pueden hacer esperar indefinidamente al próximo toque o frame.

![Animación en dos partes. Primero, una microtarea programa una tercera, que entra al final de la cola de microtareas y aun así se ejecuta antes del evento de la respuesta. Después, cada microtarea programa otra, la cola nunca se vacía y un toque y el próximo frame siguen esperando en la cola de eventos.](/blog/flutter-futures-and-the-event-loop/microtask-starvation-es.gif)

*Una microtarea programada desde otra va al final de su cola, pero igual queda por delante de cualquier evento.*

## Constructores y métodos estáticos de Future

Un `Future<T>` puede estar pendiente o completarse con un valor o con un error. La tabla muestra cuándo cada constructor ejecuta su callback o produce un resultado, y cómo los métodos estáticos coordinan el trabajo asíncrono.

| API | Tipo | Qué hace |
| --- | --- | --- |
| `Future(fn)` | Constructor | Programa `fn` como un evento posterior mediante un timer. |
| `Future.microtask(fn)` | Constructor | Encola `fn` como microtarea y te da un future con su resultado o su error. |
| `Future.sync(fn)` | Constructor | Llama a `fn` de inmediato. Si lanza una excepción, se convierte en un error del future. Si `fn` devuelve un future, se propaga su resultado. |
| `Future.value(value)` | Constructor | Envuelve el valor recibido. Dart evalúa el argumento antes de llamar al constructor. |
| `Future.error(error)` | Constructor | Produce un future que se completa con el error recibido. |
| `Future.delayed(duration, fn)` | Constructor | Habilita `fn` para ejecutarse después de la demora. Incluso un timer de duración cero espera a las microtareas pendientes. |
| `Future.wait(futures)` | Método estático | Reúne los resultados exitosos en el orden de entrada. Por defecto, informa el primer error cuando terminan todas las entradas. |
| `Future.any(futures)` | Método estático | Toma la primera finalización, aunque sea un error. Las demás operaciones pueden continuar. |
| `Future.forEach(items, action)` | Método estático | Procesa los elementos en orden y espera cada acción antes de iniciar la siguiente. Un error detiene el recorrido. |
| `Future.doWhile(action)` | Método estático | Repite mientras la acción devuelva `true` y espera una respuesta asíncrona en cada vuelta. |
| `Future.pause(duration)` | Método estático | Devuelve un `Future<void>` que se completa después de la demora. La duración es cero por defecto (Dart 3.13+). |

Pensemos en `Future.value(parseTransactions(body))`. Dart ejecuta el parser mientras evalúa el argumento, así que un error de parseo puede escaparse antes de que el código que llama reciba un future. `Future.sync(() => parseTransactions(body))` también parsea de inmediato, pero entrega el error a través del future devuelto. Así, quienes usan el repositorio pueden manejar los errores de parseo y de red en el mismo `try`/`catch` alrededor del `await`.

Las dos APIs de microtareas usan la misma cola. Elegí `Future.microtask` cuando el código que llama necesita el resultado o el error. La función `scheduleMicrotask` devuelve `void`. En los dos casos, mantené los callbacks cortos, porque el próximo frame espera a que la cola se vacíe.

## ¿Qué método de Future conviene en cada caso?

En la pantalla de una cuenta, los saldos de la cuenta corriente y de la caja de ahorro pueden cargarse por separado. Guardar cambios en orden es otro problema. Para elegir el método, preguntate qué tiene que terminar antes de que la app siga.

### Dos saldos, una sola espera

```dart
final balances = await Future.wait([
  fetchBalance(checkingId),
  fetchBalance(savingsId),
]);
```

Cada llamada a `fetchBalance` inicia una petición mientras Dart arma la lista. Una petición de 400 ms puede superponerse con una de 600 ms, así que la pantalla espera unos 600 ms en total. Si la caja de ahorro termina primero, `balances[0]` sigue conteniendo el saldo de la cuenta corriente.

![Animación de una línea de tiempo. Con Future.wait, una petición de 600 ms para la cuenta corriente y otra de 400 ms para la caja de ahorro se ejecutan a la vez. Ahorro termina primero y ocupa la posición 1, después corriente ocupa la posición 0 y la espera termina cerca de los 600 ms. Esperar una llamada y después la otra tarda unos 1000 ms.](/blog/flutter-futures-and-the-event-loop/future-wait-es.gif)

*Los resultados respetan el orden de entrada, sin importar qué petición termine primero.*

En las escrituras, el detalle que delata el problema es dónde ponés el mensaje “Guardado”. Con `items.forEach((item) async { await save(item); })`, el método que lo contiene puede anunciar el éxito mientras las escrituras siguen pendientes. `Iterable.forEach` descarta los futures que devuelven sus callbacks. Con `await Future.forEach(items, save)`, la línea siguiente se ejecuta recién cuando todos los guardados terminaron bien.

![Animación de una línea de tiempo. Iterable.forEach inicia tres guardados a la vez y el mensaje Guardado aparece a los 0 ms, con los tres todavía pendientes. Future.forEach ejecuta los guardados uno después del otro y Guardado aparece a los 1200 ms, cuando terminaron los tres.](/blog/flutter-futures-and-the-event-loop/foreach-es.gif)

*Iterable.forEach no puede esperar callbacks asíncronos. Future.forEach sí.*

### Cuando un pago supera el tiempo de espera

Tanto una consulta de saldo como el envío de un pago pueden superar un límite de cinco segundos. La pantalla de saldo puede ofrecer actualizar. En la pantalla de pago, el timeout solo te dice que la app dejó de esperar. Puede que el servidor ya haya aceptado el pago. Consultá su estado antes de ofrecer enviarlo otra vez.

![Animación de una línea de tiempo. La app deja de esperar al llegar al timeout de cinco segundos y recibe una TimeoutException, pero el servidor sigue procesando y acepta el pago a los 6,2 segundos. Enviarlo otra vez podría cobrarlo dos veces. Consultar primero el estado muestra que el pago fue aceptado.](/blog/flutter-futures-and-the-event-loop/payment-timeout-es.gif)

*Un timeout termina la espera, no la operación. Los tiempos son ilustrativos.*

## De vuelta al spinner congelado

Medí la espera de red por separado del tiempo que lleva convertir bytes en filas. Mover el parser a `Future(() => parseTransactions(body))` le da un turno posterior en el mismo isolate. Una vez que empieza, el próximo frame igual espera a que termine el parseo.

En las plataformas nativas de Flutter, `Isolate.run` o la función `compute` de Flutter pueden mover el parseo intensivo en CPU a un isolate secundario. En Flutter web, `compute` usa el bucle de eventos actual.

![Tres líneas de tiempo de la misma actualización. En todos los casos los frames siguen llegando durante la espera de red. Parsear justo después del await, o dentro de Future(), bloquea los frames en el isolate principal y congela el spinner. Con Isolate.run, el parseo corre en un isolate secundario, los frames siguen llegando y el spinner sigue girando.](/blog/flutter-futures-and-the-event-loop/frozen-spinner-es.gif)

*Future() cambia cuándo empieza el parseo. Isolate.run cambia dónde se ejecuta.*

Para investigar el spinner congelado, empezá a perfilar en la primera línea **después** del `await` de red. Ahí es donde la app empieza a convertir diez años de movimientos en algo que el usuario pueda ver.

### Para seguir leyendo

- [El bucle de eventos y el modelo de concurrencia de Dart](https://dart.dev/language/concurrency)
- [API de Future en Dart](https://api.dart.dev/dart-async/Future-class.html)
- [Programación de microtareas y saturación de la cola](https://api.dart.dev/dart-async/scheduleMicrotask.html)
- [Guía de Flutter sobre concurrencia e isolates](https://docs.flutter.dev/perf/isolates)
