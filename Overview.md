# Tags

The first thing you want to do is to define what tags and attributes you need. To define a tag you can simply inherit from the class `XueAbstractElementTag`. Then you have to define a list of attributes and attribute-groups (later more on this) , which class should get instantiated when the tag appears and the way the object should be constructed.

### Example

```java
public class TestBase {
    protected String name;
    protected int value;
}

public class TestBaseTag extends XueAbstractElementTag<TestBase> {

    public TestBaseTag() {
        this(new TestBase());
    }

    @Override
    protected List<Attribute<? super TestBase, ?>> defineAttributes() {
        return buildAttributeList(new TestBaseA());
    }

    @Override
    protected List<AttributeGroup<? super TestBase>> defineAttributeGroups() {
        return buildAttributeGroupList();
    }
}
```

This defines a tag which will result in an instance of `TestBase`.

# Attributes

After you defined your tag you obviously want to create appropriate attributes as well. This can be done with inheriting from `AbstractAttribute`:

### Example

```java

private static class TestBaseA extends AbstractAttribute<TestBase, Float> {
    private static final String NAME = "a";

    @Override
    public String getName() {
        return NAME;
    }

    @Override
    public void apply(TestBase element, Float value) {
        element.a = value;
    }
}
```

The method `getName()` obv. defines the name of the tag (the name you **have** to use in your xml files). In the method `apply(...)` you define your attribute logic. The first generic parameter makes clear which tags can use this attribute, the second one is the type of the value you pass per xml. So the example above accepts `TestBaseA` as tag and expects a float value in the xml. A working xml-tag could look like this
```xml
<!-- To identify your objects you have to give them names (this attribute is of course implemented by the system) -->
<TestBase name="cool" a="0.0" />
```

# Mapping

So now you have a great defined tag with several great attributes. You just have to tell the system which tag definitions it should use. This can be done with implementing `BuilderMapping` (I have to change the name 😄 ). Implementing it is pretty straight forward:

### Example

```java
BuilderMapping<TestBase> testBaseBuilderMapping = new BuilderMapping<TestBase>() {
    @Override
    public XueTag<? extends TestBase> createBuilder(String name) {
        if ("TestBase".equals(name))
            return new TestBaseTag();
        return null; //don't do this in your code :)
    }
};
```

# BasicXue

Now that you have your tags, attributes and buildermapping, you just have to create an instance of `BasicXue` and setting it up.

### Example

```java
BuilderMapping<TestBase> bm = new TestBaseBuilderMapping();
BasicXue xue = new BasicXue(yourXmlAsInputStream);
xue.addMappingUnsafe(ElementsTagGroupHandler.class, bm);
```

Now you just have to call `xue.load()` and you have successfully loaded your xml. Then you can just retrieve your object with the method `xue.getElementByName(yourObjectName)`.

Of course the system provides much more features, but these will be described on other wiki pages.