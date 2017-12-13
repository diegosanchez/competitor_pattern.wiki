Código completo [aquí][code_complete]. Específicamente la implementación del [método winner][winner_code]. Esto es lo relevante:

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

Buscamos siempre devolver una ```Entity``` para evitar la utilización de ```null``` haciendo uso del patrón Null.  

Como resultado de implementar esto obtuvimos el siguiente reporte de cobertura.

![java coverage][1]

[winner_code]: https://github.com/diegosanchez/competitor_pattern/blob/master/java/src/main/java/com/fiuba/app/reduceCoverageLeak/EntityLeakCollection.java#L16
[code_complete]: https://github.com/diegosanchez/competitor_pattern/tree/master/java/src/main/java/com/fiuba/app/reduceCoverageLeak
[1]: https://github.com/diegosanchez/competitor_pattern/wiki/without_pattern/java_coverage.png
