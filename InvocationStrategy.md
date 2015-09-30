Responsible for handling invocation of systems. 

Maybe you want to more granular control over system invocations, feed certain systems different deltas, or completely rewrite processing in favor of events. Extending `SystemInvocationStrategy` allows you to write your own logic for processing system invocation. Register it with `WorldConfigurationBuilder.register(strategy)`.