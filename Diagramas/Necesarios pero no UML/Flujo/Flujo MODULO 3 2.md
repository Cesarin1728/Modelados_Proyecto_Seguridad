flowchart TD
    A([Desde Subflujo 3.1])
    B["Compartir ubicación<br/>cada 30 segundos"]
    C{"¿5 min sin atención?"}
    D["Aviso de reenvío al usuario"]
    E{"¿Cancela reenvío?"}
    F["Detener reenvío"]
    G["Reenviar alerta"]
    H["Operador atiende alerta<br/>(Flujo 4)"]
    Q([Fin])

    A --> B --> C
    C -->|No| H --> Q
    C -->|Sí| D --> E
    E -->|Sí| F --> H
    E -->|No| G --> H