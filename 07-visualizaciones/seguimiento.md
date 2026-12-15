# Seguimiento de la evidencia y las decisiones

```mermaid
flowchart TD
    A["Ratificar el protocolo"] --> B["Simular el cambio de turno"]
    B --> C{"¿La prueba es interpretable?"}
    C -->|No| D["Completar o repetir E-001"]
    D --> B
    C -->|Sí| E{"¿Señal favorable en I-02?"}
    E -->|No| F["Ajustar o detener el cambio"]
    E -->|Sí| G["Revisar adopción y viabilidad"]
    G --> H{"¿D-003 autoriza campo?"}
    H -->|No| F
    H -->|Sí| I["Piloto acotado y revisión de valor"]
```

**Estado del recorrido:** diseño documentado. El protocolo y los roles están pendientes de ratificación. Las simulaciones y las decisiones de campo siguen pendientes. [Indicadores](../05-seguimiento/indicadores.md) · [Backlog](../05-seguimiento/estado-proyecto.md) · [D-003](../06-decisiones/registro-decisiones.md).
