
El workflow se llama **CI** y tiene un único job, **Build, pruebas y cobertura**. Explicación de cada bloque:

| Bloque | Qué hace |
|---|---|
| `on: push` | Dispara el pipeline en cada push a cualquier rama. Así detectamos errores minutos después de introducirlos. |
| `on: pull_request` (rama `main`) | Dispara el pipeline en cada Pull Request hacia `main`. Es el check que la rama protegida exige antes de permitir el merge. |
| `on: workflow_dispatch` | Permite lanzar el pipeline manualmente desde la pestaña Actions. |
| `permissions: contents: read` | Principio de mínimo privilegio: el pipeline solo puede leer el código, no modificarlo. |
| `runs-on: ubuntu-latest` | Define dónde corre: una máquina virtual nueva y limpia en cada ejecución. Nada queda instalado de una corrida a otra, por eso el resultado es reproducible. |
| `actions/checkout` | Descarga en el runner el código del commit que disparó el pipeline. |
| `actions/setup-java` con `cache: maven` | Instala Java 17 (distribución Temurin) y guarda las dependencias de Maven entre ejecuciones para que el build sea más rápido. |
| `mvn -B verify` | Compila, ejecuta las pruebas unitarias, genera el reporte de JaCoCo y verifica el umbral de cobertura. Si una prueba falla, no compila o la cobertura baja del 80%, el paso falla y el pipeline queda en rojo. |
| `Resumen de cobertura` (`if: always()`) | Lee `jacoco.csv` y escribe el porcentaje de cobertura de líneas en el resumen de la ejecución, incluso si el build falló. |
| `actions/upload-artifact` (`if: always()`) | Publica como artefacto `reportes` los reportes de Surefire y JaCoCo, incluso si el build falló, para poder revisar la causa del fallo. |

## Herramientas de build (`pom.xml`)
- **JUnit Jupiter:** pruebas unitarias, incluidas las parametrizadas con `@CsvSource`.
- **maven-surefire-plugin:** ejecuta las pruebas y genera los reportes en `target/surefire-reports/`.
- **jacoco-maven-plugin:** mide la cobertura, genera el reporte HTML y hace fallar el build si la cobertura de líneas baja del 80% (`jacoco.cobertura.minima = 0.80`).