Qué motivó el patrón:

Dada una colección de elementos queremos reducirla ([reduce o fold][reduce] - [PF][FP]) a un único elemento de la colección buscando:
- La lógica de la selección es potestad de los elementos.
- Evitar la utilización del ```if``` debido a como afecta negativamente la métrica de cobertura.

Código a partir del cuál salimos en búsqueda de la mejora:

```java
public static int getInconsistencyValue(Environmet env) {
    Inconsistency inconsistencies[] = {
            new OnlyCanBeSent( env ),
            new CantSentXunits( env ),
            new AgreeAgree( env ),
            new OnlyToAgree( env ),
            new OnlyPuis( env )
    };

    for( Inconsistency i : inconsistencies) {
        if ( !i.happens().equals( none ) ) {
            inconsistency = i;
            break;
        }
    };

    return inconsistency.getNumber();

}
```

Las implicancias de seguir esta estrategia para solucionar este problema son: [Solución sin patrón](https://github.com/diegosanchez/competitor_pattern/wiki/Sin-Patron)

Aquí el código completo en: 
- [java](https://github.com/diegosanchez/competitor_pattern)

[reduce]: https://en.wikipedia.org/wiki/Fold_(higher-order_function)
[FP]: https://en.wikipedia.org/wiki/Functional_programming