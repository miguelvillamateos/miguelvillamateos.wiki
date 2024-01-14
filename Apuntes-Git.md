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

### Comandos útiles
`git status` [Mostrar el estado actual del árbol de trabajo](https://git-scm.com/docs/git-status)

`git add` [Añadir contenido de un fichero al índice](https://git-scm.com/docs/git-add/es)
