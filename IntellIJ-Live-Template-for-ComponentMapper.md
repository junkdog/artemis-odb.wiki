## Type less with IntellIJ IDEA 

If you are using IntellIJ you can avoid a lot of typing! Create a live template called 'cm' with the following contents:
```protected ComponentMapper<$ELEMENT_TYPE$> m$ELEMENT_TYPE$$END$;```
![image](https://cloud.githubusercontent.com/assets/6305602/3679464/952b9198-12a4-11e4-97eb-e123789a94a9.png)

To use it, type ```cm <tab>``` in your System class.

![image](https://cloud.githubusercontent.com/assets/6305602/3679512/13d07af4-12a5-11e4-9936-85944c052fb2.png)

Now you can simply type the component class and voila!

![image](https://cloud.githubusercontent.com/assets/6305602/3679496/e97fcade-12a4-11e4-9148-bf3a561ccd65.png)

#### Alternative template

If you prefer your mappers to be named `ComponentMapper<Type> <type>Mapper`, e.g. `ComponentMapper<Position> positionMapper`, use the following template:

- __Abbreviation:__ amap
- __Description:__ creates a component mapper field
- __Template Text:__ `private com.artemis.ComponentMapper<$COMPONENT$> $CAMEL_COMPONENT$Mapper;$END$`
- __With the following variable definitions:__
![variables](http://junkdog.github.io/images/variables.png)





