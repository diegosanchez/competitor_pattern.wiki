## Caso de prueba

```java
    public void testReduceCollectionToOneWithoutTackingCareAboutTheOrder() {
        Competitor[]arrayOfEntities = {
                new EntityBar(),
                new EntityFoo()
        };

        EntityCollection ec = new EntityCollection(arrayOfEntities);
        assertEquals(new EntityFoo(), ec.winner());
    }
```

## Código que resuelve el requerimiento

Esta es la porción de código que hace la reducción:

```java
    public Competitor winner() {
        return this.competitors.stream()
                .reduce(
                    new NullEntity(), 
                    (Competitor a, Competitor b) -> a.challenge(b) 
                );

    };
```

Para saber que hace el ```challenge``` tenemos que mirar cada una de las instancias que componen la colección:

#### EntityBar

```java
public class EntityBar implements Competitor {
    public Competitor challenge(Competitor another) {
        return another;
    }

}

```

#### EntityFoo

```java
public class EntityFoo implements Competitor {

    public Competitor challenge(Competitor another) {
        // It allways prevails 
        return this;
    }

    public boolean equals(Object another) {
        return this.getClass().equals( another.getClass() );
    }
}
```

#### NullEntity

```java
public class NullEntity implements Competitor {
    public Competitor challenge(Competitor another) {
        return another;
    }
}
```


## Como funciona?
1. El reduce comienza con un valore inicial ([NullEntity][NullEntity]).
2. [NullEntity][NullEntity] desafía a [EntityBar][EntityBar] y siempre pierde.
3. [EntityBar][EntityBar] desafía a [EntityFoo][EntityFoo] y siempre gana este último.
4. [EntityFoo][EntityFoo] prevalece!

 
Código completo [aquí][code_complete].

## Calidad y cobertura

Como resultado de implementar esto obtuvimos el siguiente reporte de cobertura.

![java coverage][1]

[winner_code]: https://github.com/diegosanchez/competitor_pattern/blob/master/java/src/main/java/com/fiuba/app/reduce/EntityCollection.java#L17
[code_complete]: https://github.com/diegosanchez/competitor_pattern/blob/master/java/src/main/java/com/fiuba/app/reduce/EntityCollection.java
[1]: https://github.com/diegosanchez/competitor_pattern/wiki/with_pattern/java_coverage.png
[EntityFoo]: https://github.com/diegosanchez/competitor_pattern/blob/master/java/src/main/java/com/fiuba/app/reduce/EntityFoo.java
[EntityBar]: https://github.com/diegosanchez/competitor_pattern/blob/master/java/src/main/java/com/fiuba/app/reduce/EntityFoo.java
[NullEntity]: https://github.com/diegosanchez/competitor_pattern/blob/master/java/src/main/java/com/fiuba/app/reduce/NullEntity.java
