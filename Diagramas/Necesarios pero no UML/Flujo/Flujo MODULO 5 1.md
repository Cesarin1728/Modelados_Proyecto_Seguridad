flowchart TD
    A([Inicio])
    B["Admin marca centro<br/>y elige radio"]
    C{"¿Radio entre<br/>50 m y 3 km?"}
    D["Error: Debe estar<br/>entre 50 m y 3 km"]
    E{"¿Usó todas las zonas<br/>de su plan?"}
    F["Error: Usaste todas<br/>las zonas de tu plan"]
    G{"¿Borró zona hace<br/>menos de 2 días?"}
    H["Error: Esperar 2 días<br/>desde el borrado"]
    I["Guardar zona e<br/>iniciar vigilancia"]
    Q([Fin])

    A --> B --> C
    C -->|No| D --> B
    C -->|Sí| E
    E -->|Sí| F --> Q
    E -->|No| G
    G -->|Sí| H --> Q
    G -->|No| I --> Q