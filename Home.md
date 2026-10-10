# Taller de Integración Continua con GitHub Actions

**Curso:** Diseño y Arquitectura de Software · Universidad de La Sabana
**Repositorio:** https://github.com/vykymoon/DAYS-Integracion_continua

## Integrantes
- Victor Luna - victorlume@unisabana.edu.co

## Propósito
Configurar un pipeline de Integración Continua (CI) con GitHub Actions sobre un proyecto Java + Maven
(`CalculadoraNotas`). En cada commit, el pipeline compila, ejecuta las pruebas JUnit, verifica una cobertura
mínima del 80% con JaCoCo y publica los reportes. Además, la rama `main` queda protegida con un ruleset que
impide integrar cambios si el pipeline no está en verde.

## Contenido
- [El pipeline](El-pipeline)
- [Evidencias](Evidencias)
- [Cobertura](Cobertura)
- [Rama protegida](Rama-protegida)
- [Reflexión final](Reflexion)