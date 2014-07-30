Components are pure data classes with optionally some helper methods. 

#### Best Practices

* Small and focused components are easier to reuse.
* Place game logic into [[entity systems|EntitySystem]] and [[managers|Manager]], never in Components.
* Avoid referencing to assets and entities directly.
  * Entity references will go stale and cause bugs! Safely refer to entities via identifiers like [[uuid|UuidEntityManager]], [[tag|TagManager]] or [[group|GroupManager]]. 
  * Don't refer to assets directly, but use an identifier for easy persistence. Use [[managers|Manager]] to serve assets to your systems.
* Strive for `Serializable` components. It will make a move to persistence or networking a lot easier.

### Performant Components

Components can be [[packed|Component-Types]] into memory, or [[pooled|Component-Types]], depending on your needs.

#### Code Examples

All components extend the Component class, which the framework relies on to differentiate them from other classes.

```java
public class Position extends Component implements Serializable {
    public float x;
    public float y;

    public Pos(float x, float y) {
        this.x = x;
        this.y = y;
    }
}
```

```java
public class Health extends Component implements Serializable {

    public int health;
    public int damage;

    public String[] deathSfxId;
    public String[] damageSfxId;
    public String woundParticle;

    public Health(int health) {
        this.health = health;
    }
}
```