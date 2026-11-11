flowchart TD
    A([Inicio])
    B["Recibir ubicación<br/>(Cada 10 min o 30 s en alerta)"]
    C{"¿Batería < 5%?"}
    D["Aviso de batería baja<br/>con última ubicación"]
    E{"¿Teléfono apagado?"}
    F["Estado: Sin conexión<br/>con última ubicación"]
    G{"¿Lleva 3 días<br/>sin moverse?"}
    H["Marca: Persona no localizada<br/>+ Aviso a contactos"]
    I([Ir a Subflujo 6.2: Eventos de Zona])
    S["Esperar siguiente ubicación"]

    A --> B --> C
    C -->|Sí| D --> E
    C -->|No| G
    E -->|Sí| F --> S --> B
    E -->|No| G
    G -->|Sí| H --> I
    G -->|No| I