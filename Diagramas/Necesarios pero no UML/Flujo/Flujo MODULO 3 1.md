flowchart TD
    A([Inicio])
    B["Presionar SOS o palabra clave<br/>(requiere micrófono)"]
    C["Cuenta regresiva (3 seg)"]
    D{"¿Usuario cancela?"}
    E["Alerta no enviada"]
    F["Calcular prioridad:<br/>Edad (Adulto mayor 2, Infante 1) +<br/>Salud (Hipertensión/Diab. 2, Discap. 1)"]
    G["Avisar a Operadores<br/>y Contactos de Emergencia"]
    H{"¿Salida planeada<br/>en curso?"}
    I["Cancelar salida planeada"]
    J([Ir a Subflujo 3.2: Rastreio y Reenvío])
    Q([Fin])

    A --> B --> C --> D
    D -->|Sí| E --> Q
    D -->|No| F --> G --> H
    H -->|Sí| I --> J
    H -->|No| J