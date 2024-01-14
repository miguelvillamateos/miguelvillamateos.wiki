## Apuntes Git
### Estados de un archivo
```mermaid
sequenceDiagram
    participant Untracked
    participant Unmodified
    participant Modified
    participant Staged
    Untracked->>Staged: Añadir archivos (add)
    Unmodified->>Modified: Editar archivo
    Modified->>Staged: Preparar archivo (stage)
    Unmodified->>Untracked: Eliminar archivo (remove)
    Staged->>Unmodified: Confirmar archivo (commit)
```

### Referencia de comandos habituales

`git status` [Mostrar el estado actual del directorio de trabajo](https://git-scm.com/docs/git-status/es)

`git add` [Añadir contenido de archivos al índice](https://git-scm.com/docs/git-add/es)

`git remove` [Eliminar archivos](https://git-scm.com/docs/git-rm)

`git mv` [Renombrar archivos](https://git-scm.com/docs/git-mv)

`git diff` [Ver modificaciones](https://git-scm.com/docs/git-diff/es)

`git commit` [Confirmar cambios](https://git-scm.com/docs/git-commit/es)

`git commit` [Ver historial de confirmaciones](https://git-scm.com/docs/git-log)
