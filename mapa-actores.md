# Red de actores y dependencias

**Pregunta:** ¿quién necesita de quién para convertir una decisión en aprendizaje?

```mermaid
flowchart TD
    C["Comité técnico"] -->|Recomienda y reporta| G["Gerencia"]
    G -.->|Decisión y razón| E["Equipos ejecutores"]
    E -.->|Resultado observable| R["Responsable de seguimiento"]
    R -.->|Contraste con meta| C
    F["Facilitación"] -.->|Organiza ronda y registra| C
    F -.->|Resguarda secuencia acordada| G
```

Continua: dependencia descrita en el escenario sintético. Discontinuas: conexiones y roles del diseño propuesto. El papel de los equipos ejecutores en el ciclo actual requiere validación.

[Actores y restricciones](../02-sistema/mapa-del-sistema.md).
