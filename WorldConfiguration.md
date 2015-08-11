Contains configuration for your world.

### Allows

- Adding Systems
- Adding Managers
- Registering Pojo to [[inject|@Wire]]
- Registering [[custom dependency injector|Customized-injection]]

### Managers and Systems

#### by instance

```java
  new WorldConfiguration()
       .setSystem(new MySystem())
       .setManager(new MyManager());
```

#### by class

```java
  // class references are valid as long as the
  // system or manager provides a no-arg constructor.
  new WorldConfiguration()
     .setSystem(MySystem.class)
     .setManager(MyManager.class);
```

#### Register Pojo for injection

```java
  new WorldConfiguration()
     .inject(new MyPojo());
```
See also [[@Wire|@Wire]]