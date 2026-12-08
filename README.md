# SPE01_Yugcha_Kassandra

1. ¿En qué momento exacto del reto su proceso pasó del estado Running a Asleep?

El proceso pasó al estado Asleep cuando se ejecutó la función pause() dentro del bucle principal. En ese momento, dejó de ejecutar instrucciones y permaneció suspendido hasta recibir la señal SIGALRM, la cual permitió ejecutar el manejador y continuar con la cuenta regresiva.

2. ¿Qué ocurre si elimina la línea alarm(1) de dentro de la función manejadora? ¿Por
qué sucede esto?

El programa únicamente mostraría el primer mensaje de la cuenta regresiva y después permanecería dormido indefinidamente. Esto sucede porque la función alarm() genera una sola alarma; por lo tanto, si no se vuelve a llamar desde el manejador, no se enviarán nuevas señales SIGALRM que permitan continuar con el temporizador.

3. ¿Por qué cree que es necesario declarar la variable global como volatile?

Es necesario porque la variable puede modificarse de manera asíncrona cuando se ejecuta el manejador de señales. La palabra reservada volatile evita que el compilador realice optimizaciones que ignoren estos cambios; además, el tipo sig_atomic_t permite realizar accesos individuales a la variable de forma atómica respecto a las señales.

4. ¿Qué diferencia fundamental existe entre usar sleep() y usar alarm() + pause()?

La función sleep() suspende directamente la ejecución de un proceso durante un tiempo determinado, mientras que alarm() programa el envío de una señal y pause() suspende el proceso hasta recibir una señal que ejecute un manejador o lo termine. Esta segunda alternativa permite controlar el comportamiento del programa mediante señales y ejecutar acciones específicas cuando estas son recibidas.

5. Conclusion Personal

Durante el desarrollo de esta práctica comprendí cómo un proceso puede suspender y reanudar su ejecución mediante señales en Linux. La implementación del temporizador me permitió observar la importancia de configurar un manejador para controlar la señal SIGALRM y evitar que el programa termine inesperadamente. También comprendí que es necesario reprogramar la alarma para mantener activa la cuenta regresiva, lo que me ayudó a relacionar los estados de un proceso con el funcionamiento de las funciones POSIX.
