Historial de ejecuciones del pipeline en la pestaña **Actions**:

| Run | Commit | Resultado | Qué demuestra |
|---|---|---|---|
| #1 | Primer pipeline | Verde | Pipeline funcionando |
| #2 | test: prueba de nota necesaria en el tercer corte (Red) | **Rojo** | TDD fase Red (error de compilación) |
| #3 | feat: nota necesaria en el tercer corte (Green) | Verde | TDD fase Green |
| #4 | feat: concepto de la definitiva (sin pruebas, debe fallar cobertura) | **Rojo** | Falla por umbral de cobertura |
| #5 | test: pruebas de concepto para recuperar la cobertura | Verde | Recuperación con pruebas significativas |
| #6 | test: rompo una prueba a proposito (rama `prueba-rota`) | **Rojo** | Base del PR bloqueado |

<img width="1527" height="761" alt="image" src="https://github.com/user-attachments/assets/6f227366-15bd-4def-a777-0e02ec1f5dbb" />


---

## Paso 2: primer pipeline en verde (run #1)
El pipeline compiló, ejecutó las pruebas y verificó el umbral. Duración total: 26 s. Cobertura de líneas: **100% (16 de 16)**.

<img width="1882" height="898" alt="image" src="https://github.com/user-attachments/assets/30af291b-09cd-4f80-835b-b30d8fa6c17b" />

---

## Paso 3: TDD (Red → Green)

### Fase Red: solo la prueba (run #2)
Se hizo un commit con **únicamente** `NotaNecesariaTest.java`, que llama a `calculadora.notaNecesariaTercerCorte(...)`,
un método que todavía no existe. El pipeline quedó en **rojo** en el paso de compilación y GitHub reportó cinco
anotaciones `cannot find symbol` en las líneas 22 y 27 de la prueba.

Es un fallo **de compilación**: Maven ni siquiera llega a ejecutar las pruebas. Por eso no se generó el reporte de
cobertura y el resumen dice *"No se generó reporte de cobertura"*.

<img width="1881" height="895" alt="image" src="https://github.com/user-attachments/assets/f1fcd0aa-ceda-4fcd-9a3f-8f0950568143" />


### Fase Green: la implementación (run #3)
Se implementó `notaNecesariaTercerCorte(corte1, corte2)` en `CalculadoraNotas`:
- Nota necesaria = (3.0 − 0.3·corte1 − 0.3·corte2) / 0.4, redondeada hacia arriba a una décima.
- Si es mayor que 5.0, lanza `IllegalStateException` (ya no es posible aprobar).
- Si es negativa, devuelve 0.0.
- Las notas de entrada se validan igual que en `calcularDefinitiva`.

Con la implementación el código compila, las pruebas pasan y el pipeline vuelve a **verde**. Cobertura: **100% (25 de 25)**.

<img width="1897" height="840" alt="image" src="https://github.com/user-attachments/assets/4ac6a4d2-33f0-40c9-95b4-818ae31ad7b3" />


---

## Paso 4: rojo por cobertura y recuperación

### Rojo por cobertura (run #4)
Se agregó el método `concepto(double definitiva)` **sin pruebas**. Todas las pruebas existentes seguían pasando,
pero la cobertura de líneas bajó a **75.8% (25 de 33 líneas)**, por debajo del umbral del 80%, y el pipeline quedó en rojo.

Mensaje de JaCoCo en el log:

~~~
Rule violated for bundle calculadora-notas: lines covered ratio is 0.75, but expected minimum is 0.80
~~~

En el log se ve que las 16 pruebas pasan (`Tests run: 16, Failures: 0, Errors: 0`), pero el goal
`jacoco:check` falla y Maven termina con `BUILD FAILURE`. Este fallo es distinto al del run #2: aquí el
código compila y las pruebas pasan, pero faltan pruebas que ejecuten el código nuevo. El umbral es lo
único que bloquea este run.

<img width="1883" height="886" alt="image" src="https://github.com/user-attachments/assets/b1371c56-4ac5-46d2-bba2-89ee0ca7e6fc" />

<img width="1222" height="697" alt="image" src="https://github.com/user-attachments/assets/e07c3c6e-5d3b-4bca-9f26-09d78a5808d4" />

### Recuperación (run #5)
Se agregó `ConceptoTest.java` con pruebas **con aserciones reales** (`assertEquals` sobre cada rango y en los
valores frontera, y `assertThrows` para notas fuera de rango):

| Definitiva | Concepto esperado |
|---|---|
| 5.0 y 4.5 | Excelente |
| 4.4 y 4.0 | Sobresaliente |
| 3.9 y 3.0 | Aprobado |
| 2.9 y 0.0 | Reprobado |
| 5.1 y -0.1 | `IllegalArgumentException` |

El pipeline volvió a **verde** con cobertura **100% (33 de 33)**. No se modificó el umbral del `pom.xml`.

<img width="1886" height="817" alt="image" src="https://github.com/user-attachments/assets/5c19d33a-3499-47a0-b744-e3faabee4c94" />
