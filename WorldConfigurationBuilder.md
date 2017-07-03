### Why

Convenience var-arg addition of systems, managers. Supports [[plugins|Writing-Plugins]].

### Usage

```java
WorldConfiguration config = new WorldConfigurationBuilder()
   .with( new MyManagerA(), new MyManagerB()  ) 
   .with( new MySystemA(), new MySystemB(), new MySystemN()  )
   .with( new MyPluginA(), new MyPluginB(), new MyPluginN()  )
   .register( new MyDIResolver())
   .build();
```

see [[WorldConfiguration]]

### Order

Order of addition is preserved, but can be overridden.<br/>
This is especially useful for writing [[plugins|Writing-Plugins]].

```java
  .with( WorldConfigurationBuilder.Priority.HIGH + 1, new MyPluginA())
```

Artemis-odb calls systems and managers from highest to lowest priority.<br/> 
Default priority is `NORMAL`.