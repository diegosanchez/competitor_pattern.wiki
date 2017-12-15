Al encarar la solución haciendo uso del if mediante la exposición de un mensaje ([Entity.happens][entity_happens]) se desprenden los siguientes problemas:

- La mayoría de las veces que encontramos un método que devuelve un valor ```boolean``` existe un tercero consultándolo y tomando desiciones en consecuencia. Viola el principio de [Tell Don't Ask](https://martinfowler.com/bliki/TellDontAsk.html).
- De lo anterior se desprende una baja de cobertura que se subsana aumentando los casos de pruebas. [Aquí ejemplo de reporte](https://github.com/diegosanchez/competitor_pattern/wiki/without_pattern/java_coverage.png)
- La decisión de quién es el ganador la toma ([EntityLeakCollection][EntityLeakCollection]) interpelando a las Entidades ([EntityBiz][EntityBiz], [EntityQux][EntityQux]) vía algún método que ellas exponen.
- El punto anterior conlleva un riesgo potencial de violar el ocultamiento de la información.

## Ejemplos de implementación

- [Java](https://github.com/diegosanchez/competitor_pattern/wiki/Java-Sin-Patron)

[EntityBiz]: https://github.com/diegosanchez/competitor_pattern/blob/master/java/src/main/java/com/fiuba/app/reduceCoverageLeak/EntityBiz.java
[EntityQux]: https://github.com/diegosanchez/competitor_pattern/blob/master/java/src/main/java/com/fiuba/app/reduceCoverageLeak/EntityQux.java
[EntityLeakCollection]: https://github.com/diegosanchez/competitor_pattern/blob/master/java/src/main/java/com/fiuba/app/reduceCoverageLeak/EntityLeakCollection.java#L16
[entity_happens]: https://github.com/diegosanchez/competitor_pattern/blob/master/java/src/main/java/com/fiuba/app/reduceCoverageLeak/Entity.java