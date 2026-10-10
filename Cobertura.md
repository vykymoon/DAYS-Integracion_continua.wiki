El umbral mínimo de **80% de cobertura de líneas** está definido en el `pom.xml` mediante la propiedad
`jacoco.cobertura.minima` y lo verifica el goal `check` de JaCoCo durante `mvn verify`.

| Momento | Cobertura de líneas | Resultado |
|---|---|---|
| Run #1 (código original) | 100% (16 de 16) | Verde |
| Run #3 (con `notaNecesariaTercerCorte`) | 100% (25 de 25) | Verde |
| Run #4 (`concepto` sin pruebas) | 75.8% (25 de 33) | **Rojo** |
| Run #5 (con `ConceptoTest`) | 100% (33 de 33) | Verde |

## Reporte JaCoCo
El pipeline publica el artefacto `reportes`, que contiene el reporte HTML de JaCoCo
(`target/site/jacoco/index.html`) y los reportes de Surefire. Se descargó del run #5 en verde.

<img width="1910" height="286" alt="image" src="https://github.com/user-attachments/assets/9ea0e6fd-0792-4e6c-af83-96c481cedf1f" />

<img width="1572" height="162" alt="image" src="https://github.com/user-attachments/assets/6a307d7a-490f-48be-b6bb-6ea5b2053ea9" />
