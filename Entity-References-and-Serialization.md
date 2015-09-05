Valid methods of referencing entities compatible with serialization:

```java
public class Parent extends Component  {

    public Entity entity;
    public Bag<Entity> entities;

    @EntityId 
    public int parentId;

    @EntityId 
    public IntBag entityIds = new IntBag();  
}
```