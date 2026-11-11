flowchart TD
    A([Inicio])
    B{"¿Acceso Web?"}
    C["Correo institucional"]
    D{"¿Rol autorizado?"}
    E["Bloqueo:<br/>Rol no autorizado"]
    F{"¿Inactivo >= 5 días?"}
    G["Bloqueo por inactividad"]
    H["Correo, nombre<br/>y fecha nac. (si es nuevo)"]
    I{"¿Correo existe?"}
    J["Crear cuenta<br/>(Rol usuario)"]
    K["Vincular cuenta existente"]
    L["Enviar código 2FA"]
    M([Ir a Subflujo 1.2: 2FA y Perfil])
    T([Fin])

    A --> B
    B -->|Sí| C --> D
    B -->|No| H --> I
    D -->|No| E --> T
    D -->|Sí| F
    F -->|Sí| G --> T
    F -->|No| L --> M
    I -->|No| J --> L
    I -->|Sí| K --> L