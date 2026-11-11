flowchart TD
    A([Desde Subflujo 4.1])
    B{"¿Emergencia verídica?"}
    C["Llamar contactos de<br/>emergencia uno a uno"]
    D{"¿Hace falta 911?"}
    E["Llamar o derivar al 911"]
    F["Escribir expediente y notas"]
    G["Seleccionar clasificación (1 de 4,<br/>incluida falsa alarma)"]
    H["Cerrar alerta"]
    Q([Fin])

    A --> B
    B -->|No| F
    B -->|Sí| C --> D
    D -->|Sí| E --> F
    D -->|No| F
    F --> G --> H --> Q