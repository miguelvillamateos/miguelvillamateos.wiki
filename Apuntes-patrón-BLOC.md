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

Tiene la responsabilidad de la obtención y manipulación de los datos de una o varias fuentes.
A su vez, puede dividirse en: 
* Proveedor de datos

Tiene la responsabilidad de obtener los datos de cada fuente.  Expone una _API_ que permite realizar operaciones _CRUD_

* Repositorio

Es una envolvente de uno o más proveedores de datos con las que el _BLOC_ se comunica.


## Capa de lógica de negocio

Desde esta capa se tiene la responsabilidad de responder a los eventos que ocurren en la capa de presentación y responder con nuevos estados. 

Puede depender de uno o varios repositorios para la definición del estado de la aplicación.

## Capa de presentación

Teniendo en cuenta el estado de uno o varios _BLOCs_ se muestra una u otra información y gestiona los eventos de entrada del usuario de la aplicación para comunicárselos a uno o varios _BLOCs_