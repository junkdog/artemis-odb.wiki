Components are pure data classes, they do not have any logic in them other than that for setting/getting its data, and perhaps some helper methods. An example component would be Position, containing only X and Y coordinate values, and an allowed set method would be Position.setPosition(x,y), or even Position.getDistanceTo(Position).

All components extend the Component class, which the framework relies on to differentiate them from other classes.

Version `0.5.0` introduces additional component types, see [Component-Types](Component Types) for more info.
