flowchart TD
    A([Inicio])
    B["Ver lista de alertas<br/>ordenadas por prioridad"]
    C["Seleccionar una alerta"]
    D{"¿Tomada por otro<br/>operador?"}
    E["Error: Alerta en atención"]
    F["Bloquear alerta para operador"]
    G{"¿Es escucha silenciosa?"}
    H["Avisar al usuario:<br/>Tu alerta fue recibida"]
    I["Usar canal:<br/>Chat, Escucha, Video o Llamada"]
    J([Ir a Subflujo 4.2: Verificación y Cierre])

    A --> B --> C --> D
    D -->|Sí| E --> B
    D -->|No| F --> G
    G -->|No| H --> I
    G -->|Sí| I --> J