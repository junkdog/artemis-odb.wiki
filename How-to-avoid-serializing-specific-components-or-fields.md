### Don't serialize component by class

```java
@Transient 
public class MyComponent extends Component {
}
```

### Don't serialize field

```java
public class MyComponent extends Component {
    public transient String skipMe;
    public String includeMe;
}
```