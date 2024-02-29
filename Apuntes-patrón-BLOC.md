# Patrón BLOC
Partiendo de la descripción en https://bloclibrary.dev/#/architecture

Tenemos tres capas:
* Datos
* Lógica de negocio
* Presentación

```mermaid
---
title: Patrón BLOC
---
stateDiagram-v2     
    direction LR
    UI: Presentación
    D: Datos
    UI --> BLOC : eventos
    BLOC -->UI : estados
    BLOC -->D: petición
    D -->BLOC: respuesta
    
```

## Capa de datos
Es la responsable de la obtención y manipulación de los datos de una o varias fuentes.
A su vez, puede dividirse en: 
* Proveedor de datos

Tiene la responsabilidad de obtener los datos de cada fuente.  Expone una API que permite realizar operaciones CRUD

* Repositorio
## Capa de lógica de negocio
## Capa de presentación