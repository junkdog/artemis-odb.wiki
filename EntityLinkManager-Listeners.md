## Link Listeners

You can react to established and killed links, and changed or dead referenced entities using [per-field listeners](https://github.com/junkdog/artemis-odb/blob/master/artemis-core/artemis/src/main/java/com/artemis/link/LinkListener.java).

### Example

Remove component with dangling reference completely

```java
    world.getSystem(EntityLinkManager.class).register(Anchor.class, 
        new LinkAdapter() { 
           private ComponentMapper<Anchor> mAnchor;

           @Override
           public void onTargetDead(int sourceId, int deadTargetId) {
                // deadTargetId is the deleted entity currently referenced
                // by Anchor, belonging to entity with sourceId
                mAnchor.remove(sourceId);
           }
        });
```

```java
world.delete(targetId); 
world.process(); // fires onTargetDead
```
