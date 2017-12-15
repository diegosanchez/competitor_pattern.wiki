# Competitor Pattern

## Donde surje

Dada una colección de elementos queremos reducirla ([reduce]() - [PF](PF)) a un único elemento de la colección buscando:
- La lógica de la selección o la política por la cuál un elemento prevalece es potestad de este (OnlyCanBeSent, CantSentXunits, etc).
- Evitar la utilización del ```if``` debido a como afecta negativamente la métrica de cobertura (ver [aquí](https://github.com/diegosanchez/competitor_pattern/wiki/Sin-Patron) los efectos negativos)

Código a partir del cuál salimos en búsqueda de la mejora:

```java
public Entity winner() {
    Entity result = null;

    for( Entity e : this.entities) {
        if ( e.happens() ) {
            result = e;
            break;
        }
    }

    if ( result == null ) {
        result = new NullLeakEntity();
    }

    return result;
};
```

## Dos estratégias posibles

- [Solución sin patrón](https://github.com/diegosanchez/competitor_pattern/wiki/Sin-Patron)
- [Solución con patrón](https://github.com/diegosanchez/competitor_pattern/wiki/Con-Patron)

[reduce]: https://en.wikipedia.org/wiki/Fold_(higher-order_function)
[FP]: https://en.wikipedia.org/wiki/Functional_programming