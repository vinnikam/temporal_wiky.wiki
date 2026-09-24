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

```mermaid
graph TA
    %% Definición de los Componentes con estilo de caja
    m_f_portatiles["💻 m_f_portatiles <br> (Frontend / Interfaz de Usuario)"]
    ms_portatiles["⚙️ ms_portatiles <br> (Microservicio Quarkus)"]
    gestor_persistencia[("💾 gestor_persistencia <br> (Base de Datos / Hibernate)")]

    %% Relaciones y Flujo de datos
    m_f_portatiles -->|Peticiones HTTP / JSON| ms_portatiles
    ms_portatiles -->|Drivers JDBC / JPA| gestor_persistencia

    %% Estilos visuales para diferenciar las capas
    style m_f_portatiles fill:#b3e5fc,stroke:#03a9f4,stroke-width:2px
    style ms_portatiles fill:#c8e6c9,stroke:#4caf50,stroke-width:2px
    style gestor_persistencia fill:#ffecb3,stroke:#ffc107,stroke-width:2px
```

