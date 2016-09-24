#### Creating a system

1. Pick a specialized [[System class|System types]] to extend. See each type for details and concrete examples. [[IteratingSystem]] is most commonly used.
2. Register an instance of your system with [[WorldConfigurationBuilder]]. See [[World]] for an example.

#### Order of operation

Your registered systems are called in the order added to [[WorldConfigurationBuilder]].

#### Skip processing

Override ```checkProcessing``` to return false if you want to skip the system during processing.