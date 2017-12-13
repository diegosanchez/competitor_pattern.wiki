Código completo [aquí][code_complete]. Específicamente la implementación del [método winner][winner_code]. Esto es lo relevante:

```java
    public Competitor winner() {
        return this.competitors
                .stream()
                .reduce(new NullEntity(), (Competitor a, Competitor b) -> {
                    return a.challenge(b);
                });

    };
```

Como resultado de implementar esto obtuvimos el siguiente reporte de cobertura.

![java coverage][1]

[winner_code]: https://github.com/diegosanchez/competitor_pattern/blob/master/java/src/main/java/com/fiuba/app/reduce/EntityCollection.java#L17
[code_complete]: https://github.com/diegosanchez/competitor_pattern/blob/master/java/src/main/java/com/fiuba/app/reduce/EntityCollection.java
[1]: https://github.com/diegosanchez/competitor_pattern/wiki/with_pattern/java_coverage.png
