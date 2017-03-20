QRCP supports the rxJava. Use class ObservableMapper.

```java
ObservableMapper.queryAll(TestEntity.class)
.flatMap(Observable::from)
.map(entity -> entity.getName())
.doOnNext(System.out::println)
.subscribe();
```