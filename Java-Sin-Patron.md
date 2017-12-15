## Caso de prueba 

```java
    public void testBizAlwaysWin() {
        Entity[]arrayOfEntities = {
                new EntityBiz(),
                new EntityQux()
        };

        EntityLeakCollection ec = new EntityLeakCollection(arrayOfEntities);
        assertEquals(new EntityBiz(), ec.winner());
    }
```

### Código que resuelve el requerimiento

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

La estrategia que seguimos aquí es encontrar cuál entidad ocurre **primero** mediante la implementación del método ```happens```. Veamos como lo implementa cada entidad.

### EntityBiz
```java 
public class EntityBiz implements Entity {

    @Override
    public boolean happens() {
        return true;
    }

    // ... 
}
```

### EntityQux

```java
public class EntityQux implements Entity {
    @Override
    public boolean happens() {
        return false;
    }
}
```

### NullLeakEntity

```java
public class NullLeakEntity implements Entity {
    @Override
    public boolean happens() {
        return false;
    }
}
```

Buscamos siempre devolver una ```Entity``` para evitar la utilización de ```null``` haciendo uso del patrón Null.  

## Cómo funciona?

En este caso la implementación es obvia. Se trata de hacer una búsqueda en la colección utilizando el criterio oculto en ```happens```.

Código [aquí][code_complete]

## Calidad y cobertura

![java coverage][1]

[winner_code]: https://github.com/diegosanchez/competitor_pattern/blob/master/java/src/main/java/com/fiuba/app/reduceCoverageLeak/EntityLeakCollection.java#L16
[code_complete]: https://github.com/diegosanchez/competitor_pattern/tree/master/java/src/main/java/com/fiuba/app/reduceCoverageLeak
[1]: https://github.com/diegosanchez/competitor_pattern/wiki/without_pattern/java_coverage.png
