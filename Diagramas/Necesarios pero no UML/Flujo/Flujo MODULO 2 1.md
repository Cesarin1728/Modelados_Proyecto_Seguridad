flowchart TD
    A([Inicio])
    B{"¿Crear comunidad?"}
    C{"¿Pertenece ya<br/>a 3 comunidades?"}
    D["Error: Límite de<br/>3 comunidades alcanzado"]
    E["Crear comunidad<br/>(Usuario es Admin)"]
    F{"¿Admin quiere<br/>invitar?"}
    G["Escribir correo del invitado"]
    H{"¿Grupo lleno<br/>según plan?"}
    I["Error: El grupo está lleno"]
    J["Enviar invitación"]
    K{"¿Invitado acepta?"}
    L["Marcada como rechazada"]
    M{"¿Invitado ya en<br/>3 comunidades?"}
    N["Agregar invitado a comunidad"]
    O([Ir a Subflujo 2.2: Privacidad])
    R([Fin])

    A --> B
    B -->|Sí| C
    B -->|No| F
    C -->|Sí| D --> R
    C -->|No| E --> O
    F -->|Sí| G --> H
    F -->|No| O
    H -->|Sí| I --> R
    H -->|No| J --> K
    K -->|No| L --> R
    K -->|Sí| M
    M -->|Sí| D
    M -->|No| N --> R