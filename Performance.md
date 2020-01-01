


## JMX
Para poder ver consumos de memoria en java podemos añadir estas variables en spoon.sh
```sh
CATALINA_OPTS="-Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port=9000 
\ -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.authenticate=false
```
Una vez hecho esto podemos ver los resultados mediante jconsole o grafana.

## Configuración de Variables:
Hay algunas variables que normalmente cambio en los entornos
* **KETTLE_MAX_LOG_SIZE_IN_LINES:** que establece el número máximo de líneas de registro que Kettle mantiene internamente. Establecer esto en 0 (el valor predeterminado) obliga a PDI a mantener todas las filas.
* **KETTLE_MAX_LOG_TIMEOUT_IN_MINUTES:** que representa la edad máxima (en minutos) que PDI debe mantener internamente una línea de registro. Establecer esto en 0 (el valor predeterminado) mantiene todas las filas indefinidamente.
* **KETTLE_MAX_JOB_TRACKER_SIZE:** que establece el número máximo de rastreadores de trabajos guardados en la memoria. El valor predeterminado es 1000.
* **KETTLE_MAX_JOB_ENTRIES_LOGGED:** que establece el número máximo de resultados de entrada de trabajos guardados en la memoria para fines de registro. El valor predeterminado es 1000.
* **KETTLE_MAX_LOGGING_REGISTRY_SIZE:** que establece el número máximo de entradas de registro de registro guardadas en la memoria para fines de registro. El valor predeterminado es 1000.