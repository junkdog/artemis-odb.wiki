#### Initializing your system

Override `#initialize()` to initialize your system, not your constructor. Initialize is called after dependency injection.

```java
class MySystem extends BaseSystem { 
   @Override 
   public initialize() 
   {
      // your initialization logic here.
   }
}
```
