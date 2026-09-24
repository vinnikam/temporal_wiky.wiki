```mermaid
graph LR
    %% Definición de los Componentes
    m_f_portatiles["💻 m_f_portatiles <br> (Frontend / UI)"]
    ms_portatiles["⚙️ ms_portatiles <br> (Microservicio Quarkus)"]
    gestor_persistencia[("💾 gestor_persistencia <br> (Base de Datos)")]

    %% Relaciones y Flujo de datos
    m_f_portatiles -->|Peticiones HTTP / JSON| ms_portatiles
    ms_portatiles -->|JPA / Panache| gestor_persistencia

    %% Estilos visuales
    style m_f_portatiles fill:#b3e5fc,stroke:#03a9f4,stroke-width:2px
    style ms_portatiles fill:#c8e6c9,stroke:#4caf50,stroke-width:2px
    style gestor_persistencia fill:#ffecb3,stroke:#ffc107,stroke-width:2px
```
