We choose only entities with the name 'test'

```java
List<TestEntity> list = Mapper.queryAll(TestEntity.class,
                new String[] {"name"},
                new String[] {"="},
                new String[] {"test"}
        );
```