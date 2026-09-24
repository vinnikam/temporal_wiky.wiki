Prueba


|Nombre|apellido|correo|
|-|-|-|
|Jose|lopez|@|
|Jose|lopez|q|
```mermaid
classDiagram
    %% Definición del Paquete Datos
    namespace datos {
        class Portatil {
            +String serial
            +String marca
            +TipoElectronico tipo
        }
        class TipoElectronico {
            <<enumeration>>
            LIVIANO
            GAMER
            SERVER
        }
    }

    %% Definición del Paquete Operaciones
    namespace operaciones {
        class GestionPortatil {
            +guardar(Portatil portatil) void
        }
    }

    %% Relaciones entre las clases
    Portatil --> TipoElectronico : tiene
    GestionPortatil ..> Portatil : usa / opera
```

