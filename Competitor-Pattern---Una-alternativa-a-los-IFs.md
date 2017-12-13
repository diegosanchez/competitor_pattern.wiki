Qué motivó el patrón:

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
