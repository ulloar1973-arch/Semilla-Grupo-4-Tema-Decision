# Funcionamiento propuesto · Protocolo de diseño

**Pregunta:** ¿cómo entra una objeción en la discusión y cómo vuelve el resultado al comité?

```mermaid
flowchart TD
    A["Criterio individual previo"] --> B["Ronda técnica de objeciones"]
    B --> C["Gerencia anuncia preferencia y decide"]
    C --> D["Ficha: razón, indicador, fecha y responsable"]
    D --> E{"¿Resultado disponible?"}
    E -->|Sí| F["Comparar con la meta y registrar acción"]
    E -->|No| G["Asignar obtención del dato y reprogramar"]
    G --> E
    F --> H["Incorporar aprendizaje a decisiones futuras"]
    H --> A
```

Las flechas representan pasos del **diseño propuesto**. E-001 prueba solo el momento del anuncio. E-002 prueba el registro al cierre y E-003 evalúa el esfuerzo de revisión cuando el dato está disponible.

[Protocolos](../03-experimentos/README.md) · [Ficha de decisión](../templates/ficha-decision.md).
