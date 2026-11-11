flowchart TD
    A([Desde Subflujo 6.1])
    B{"¿Cambió estado en<br/>zona segura?"}
    C{"¿Salió de la zona?"}
    D{"¿Tiene salida programada?"}
    E["Registrar salida autorizada<br/>(sin aviso)"]
    F["Aviso: Salida no autorizada<br/>(al Admin y Grupo)"]
    G{"¿Salida programada<br/>en curso?"}
    H["Registrar entrada<br/>(sin aviso)"]
    I["Aviso: Entrada a zona segura"]
    J{"¿Entró/salió de<br/>zona roja?"}
    K["Aviso al usuario:<br/>Transición zona roja"]
    S([Esperar siguiente ubicación])

    A --> B
    B -->|No| J
    B -->|Sí| C
    C -->|Sí| D
    D -->|Sí| E --> J
    D -->|No| F --> J
    C -->|No| G
    G -->|Sí| H --> J
    G -->|No| I --> J
    J -->|Sí| K --> S
    J -->|No| S