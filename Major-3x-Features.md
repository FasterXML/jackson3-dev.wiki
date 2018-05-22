Here is a loose list of planned and implemented Major Features and Feature Areas for Jackson 3.x

# Implemented Major Features

* Immutable, Builder-based Entities (stream factories, object mapper)

## Immutable Builder-based Entities

### `TokenStreamFactory` (nee `JsonFactory`)

Former `JsonFactory`-- renamed as `TokenStreamFactory` -- and its format-specific subtypes are now created using Builders (subtype of `TokenStreamFactory.TSFBuilder`).
Resulting factories are immutable, full thread-safe, and also JDK-serializable; as well as "re-buildable" meaning that a Builder can be created from a factory, to create differently configured variants.

Code example:
```java
// TO BE WRITTEN
```

### `ObjectMapper`

Similar to `TokenStreamFactory`, `ObjectMapper` instances are now built using format-specific subtype of `MapperBuilder`.
Resulting mappers are immutable, full thread-safe, and also JDK-serializable; as well as "re-buildable" meaning that a Builder can be created from a factory, to create differently configured variants.

Code example:
```java
// TO BE WRITTEN
```
