flowchart TD
    A([Inicio])
    B["Programar salida:<br/>Zona origen, motivo y tiempo"]
    C["Estado: Programada"]
    D{"¿Cancela salida?"}
    E["Estado: Cancelada"]
    F{"¿Volvió a la zona?"}
    G["Estado: Completada"]
    H{"¿Faltan <= 10 min<br/>para plazo?"}
    I["Enviar aviso para<br/>extender tiempo"]
    J{"¿Extiende tiempo?"}
    K{"¿Venció el plazo?"}
    L["Aviso: Salida no autorizada<br/>(No es SOS)"]
    M["Revisar nuevamente"]
    Q([Fin])

    A --> B --> C --> D
    D -->|Sí| E --> Q
    D -->|No| F
    F -->|Sí| G --> Q
    F -->|No| H
    H -->|No| M --> D
    H -->|Sí| I --> J
    J -->|Sí| D
    J -->|No| K
    K -->|No| M
    K -->|Sí| L --> Q