### Don't serialize component by class

```java
@Transient 
MyComponent extends Component {
}
```

### Don't serialize field

```java
MyComponent extends Component {
    public transient String skipMe;
    public transient String includeMe;
}
```