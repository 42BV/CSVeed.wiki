```java
public class BeanSimpleConverter extends AbstractConverter<BeanSimple> {

    @Override
    public BeanSimple fromString(String text) throws Exception {
        return new BeanSimple(text);
    }

    @Override
    public Class getType() {
        return BeanSimple.class;
    }

}
```