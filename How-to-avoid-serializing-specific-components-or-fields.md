### Don't serialize component by class

```java
@Transient 
MyComponent extends Component {
}
```

### Don't serialize field by class

```java
MyComponent extends Component {
    public transient String skipMe;
    public transient String includeMe;
}
```