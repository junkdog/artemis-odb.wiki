
## How to use weave faux structs with `@PackedWeaver`

#### Component requirements

- Only primitive types are permitted for fields. Objects aren't welcome.
- Zero-argument/default constructor.
- Must be added to entities with `Entity#createComponent(Class<Component>)`.

#### Begin weaving

Assuming `artemis-odb-maven-plugin` is properly configured, simply annotate
the component with `@PackedWeaver`:


```java
    @PackedWeaver
    public class ExampleComponent extends Component {
        public float x;
        public float y;

        public void set(Vec2f vec) {
            this.x,= vec.x;
            this.y = vec.y;
        }
    }
```

Direct field access is permitted - even encouraged. By not using getters/setters for
accessing component values, one can write `exampleComponent.x += 4` instead of 
`exampleComponent.setX(exampleComponent.getX() + 4)`.

During compilation, each class accessing woven components are rewritten to act on the
generated methods. Ergo, getters/setters are still invoked, it's just happening behind
the scenes.


### Internal representation reference

The above class looks something like this after it's been compiled:

```java
    public class ExampleComponent extends PackedComponent {

        private int $stride;
        private static final int $_SIZE_OF = 8; // float + float = 8 bytes
        private static ByteBuffer $data = ByteBuffer.allocateDirect(128 * $_SIZE_OF);


        @Override
        protected PackedComponent forEntity(Entity e) {
            this.$stride = $_SIZE_OF * e.getId();
            if (($data.capacity() - $_SIZE_OF) <= $stride) $grow();
            return this;
        }

        @Override
        protected void reset() {
            $data.putFloat($stride + 0, 0);
            $data.putFloat($stride + 4, 0);
        }

        private static void $grow() {
            ByteBuffer newBuffer = ByteBuffer.allocateDirect($data.capacity() * 2);
            newBuffer.put($data);
            $data = newBuffer;
        }

        public float x() {
            return $data.getFloat($stride + 0);
        }

        public float y() {
            return $data.getFloat($stride + 4);
        }

        public void x(float value) {
            $data.putFloat($stride + 0, value);
        }

        public void y(float value) {
            $data.putFloat($stride + 4, value);
        }

        public void set(Vec2f vec) {
            $data.putFloat($stride + 0, v.x);
            $data.putFloat($stride + 4, v.y);
        }
    }
```
