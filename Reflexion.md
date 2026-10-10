# Reflexión final

## 1. ¿Qué diferencia hay entre un pipeline en rojo por compilación, por pruebas fallidas y por cobertura?
- **Por compilación:** el código no se puede construir (por ejemplo, `cannot find symbol` en el run #2, cuando la
  prueba llamaba a un método inexistente). Maven se detiene antes de ejecutar las pruebas y no se genera reporte de cobertura.
- **Por pruebas fallidas:** el código compila, pero el comportamiento no coincide con lo esperado (como en el run #6,
  donde modificamos una prueba a propósito). Indica un defecto de lógica o una expectativa incorrecta.
- **Por cobertura:** el código compila y todas las pruebas pasan, pero hay muy poco código verificado (run #4: 75.8%
  frente al mínimo de 80%). El problema no es lo que existe, sino lo que no está probado.

En los tres casos el pipeline queda en rojo, pero el log de cada uno apunta a una causa distinta y a un tipo de arreglo distinto.

## 2. ¿Qué garantiza y qué no garantiza un 80% de cobertura?
**Garantiza** que al menos el 80% de las líneas se ejecutan durante las pruebas, así que el código nuevo no entra
al repositorio sin ninguna prueba (en el run #4 el pipeline lo frenó).

**No garantiza** que el código esté bien verificado. La cobertura mide qué código se **ejecutó**, no qué se
**comprobó**: una prueba sin `assert` también suma cobertura. Tampoco garantiza que el 20% restante esté libre de
errores críticos, ni que se hayan probado los casos frontera. Por eso en la recuperación escribimos pruebas con
`assertEquals` y `assertThrows` sobre cada rango y valor límite, y no pruebas vacías para llegar al número.

## 3. ¿Por qué el umbral de cobertura se define en el `pom.xml` y no en el YAML?
- Garantiza que el resultado sea **el mismo en la máquina del desarrollador y en el servidor de CI**: `mvn verify`
  aplica la misma regla en ambos lados, y no hay sorpresas al hacer push.
- El umbral viaja **versionado junto al código**, y cambiarlo es una decisión visible en un commit.
- El YAML queda independiente de la herramienta de medición: solo ejecuta el build, no necesita conocer JaCoCo.
- Evita depender de una revisión "a ojo": la regla se verifica automáticamente.

## 4. ¿Qué tendríamos que agregarle a este pipeline para cumplir la entrega 3 del proyecto?
- **Pruebas de integración** del Corte 2 ejecutándose en el pipeline.
- **Construcción de la imagen Docker** del proyecto.
- **Escaneos de seguridad (DevSecOps):** análisis de dependencias, de la imagen y análisis estático del código.
- **Despliegue continuo (CD)** automatizado tras pasar todos los checks.
- Ajustar el umbral de cobertura del dominio (mínimo 70%) y un **badge de estado** en el README.
- Reforzar la protección de `main`: exigir la **aprobación de otro integrante** (hoy el ruleset exige 0 aprobaciones).
- Revisar que el pipeline completo tarde menos de 10 minutos, aprovechando la caché de dependencias.

## Aprendizajes del equipo
Ver el ciclo Red → Green en el historial de Actions hace visible el TDD para todo el equipo, y el ruleset demuestra
que la calidad no depende de la disciplina de cada persona, sino de una regla que se aplica sola.