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