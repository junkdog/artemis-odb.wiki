#### <a id="InterSystemCommunication"></a>Inter-system communication

Systems can access other systems. Like all odb-native types Systems get injected automatically into your `System`. 

```java
public MySystem extends ... {
   MyOtherSystem myOtherSystem; // automatically injected.
}
```

See [[@Wire]] for details.