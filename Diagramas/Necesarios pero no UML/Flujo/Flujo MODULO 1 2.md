flowchart TD
    A([Desde Subflujo 1.1])
    B["El usuario ingresa código"]
    C{"¿Código correcto<br/>y vigente?"}
    D["Error: Código incorrecto<br/>o vencido"]
    E["Iniciar sesión"]
    F{"¿Es cuenta nueva?"}
    G["Llenar perfil de salud:<br/>sexo, tipo de sangre,<br/>condiciones y notas"]
    H["Mostrar pantalla principal<br/>según el rol"]
    I([Fin])

    A --> B --> C
    C -->|No| D --> B
    C -->|Sí| E --> F
    F -->|Sí| G --> H
    F -->|No| H
    H --> I