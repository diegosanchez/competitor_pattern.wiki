Puede encontrar [aquí][1] el código.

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

[java_coverage][1]



[1]: https://github.com/diegosanchez/competitor_pattern/wiki/with_pattern/images/java_coverage.png
