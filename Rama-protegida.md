Se configuró un ruleset en **Settings → Rules → Rulesets**:

| Opción | Valor |
|---|---|
| Nombre | `proteger-main` |
| Enforcement status | **Active** |
| Target branches | Default branch (`main`) |
| Require a pull request before merging | Activado |
| Require status checks to pass | Activado, con el check **Build, pruebas y cobertura** (GitHub Actions) |
| Bypass list | Vacía (nadie puede saltarse la regla) |

<img width="781" height="525" alt="image" src="https://github.com/user-attachments/assets/5b101e17-3626-437c-8ab6-0c187ea0d1a5" />

<img width="817" height="311" alt="image" src="https://github.com/user-attachments/assets/b71b2da8-349a-492d-bdff-e922eac7a3f2" />


## Pull Request bloqueado
Se creó la rama `prueba-rota` con una prueba modificada a propósito
(`"5.0, 5.0, 5.0, 1.0"` en `CalculadoraNotasTest`) y se abrió el **Pull Request #1** hacia `main`.

El pipeline falló y GitHub mostró **"All checks have failed"**, con los dos checks
`CI / Build, pruebas y cobertura` (`pull_request` y `push`) en rojo y marcados como **Required**. El botón
**Merge pull request** quedó **deshabilitado**, por lo que el cambio defectuoso no puede llegar a `main`.
El PR se cerró sin hacer merge.

<img width="1490" height="876" alt="image" src="https://github.com/user-attachments/assets/fc2b4ffc-a639-45ca-9cd6-d7cbcd15a4c4" />
