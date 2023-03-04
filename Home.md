Application
===========

TinyDI is suitable for medium-small projects which are taking into advantage the Inversion of Control (IoC) principle and Dependency Injection (DI) in particular without bringing the complexity and the advanced functionality of technologies like CDI, Spring Boot, etc. The library is deliberately not following the naming conventions of those well established technologies, although while using it similarities can be spotted.

Specifics
=========

The only supported technique to accomplish DI implemented by the library is via constructors - i.e. it will search for constructor to which will pass (a.k.a. inject) parameters (a.k.a. dependencies). This is deliberate limitation which enforces clarity with less reflection "magic".

The only dependency TinyDI is relying on is [ClassGraph](https://github.com/classgraph/classgraph), used to perform component scanning at run or build time. The latter approach can be used to achieve DI on platforms with limited reflection capabilities - Android, GraalVM native images, etc.
If your project is relying on JPMS you may need to open the scanned modules for reflection operations both to ClassGraph and TinyDI.

TinyDI is compiled under Java 11, hence it is compatible with the JVMs from that and the later versions. Projects explicitly using the JPMS have open themselves for reflection to the TinyDI's module - for e.g. `opens my.app.helloworld to com.github.zhgzhg.tinydi.tinydi;`.

Modus Operandi
==============

For the User
------------

### Annotations

TinyDI provides 4 annotations, via which the developer marks the application classes which provide or require components for dependency injection.

* `@Registrar` - placed on the classes intended only to provide methods which return values for DI.
  * Such classes will be instantiated first.
  * Example:
    ```
    @Registrar
    public class MyRegistar {
      // some code to follow
    }
    ```
* `@Recorded` - placed on the methods of the classes annotated with `@Registrar`, which return non-null instances that will become eligible for DI
  * Such method have to be with non-void return type, and also not accepting any parameters.
  * The `@Recorded` method will be attempted to be called immediately after their containing class has been instantiated.
  * Any primitive return types will be automatically converted to their wrappers
  * Example:
    ```
    @Recorded
    public String myAppName() {
      return "ABC";
    }

    @Recorded
    public Integer myAppVersion() {
      return 1;
    }
    ```
* `@Supervised` - placed on the classes which will be injected with dependencies
  * Such classes will be attempted for instantiation when the processing of the components with the above annotations is done.
  * Example:
  ```
  @Supervised
  public class AppInfo {
    public AppInfo(String appName, Integer appVersion) {
      // some initialization code to follow...
    }
    // some business logic code to follow...
  }
  ```

* `@KnownAs` - placed on the constructor parameters of the DI-ed classes to specify the exact component name in case several with the same data type have been registered
  * Example:
  ```
  @Supervised
  public class AppInfo2 {
    public AppInfo2(@KnownAs("myAppVersion") Integer appVer) {
      // some initialization code to follow...
    }
  }
  ```

### Registered by TinyDI Components

The following are suitable for injection into any `@Supervised` or `@Registrar` instance:

* `TinyDI` - the dependency injection context (a.k.a. the current instance) where all of the found components eligible for DI are registered
  * Can be used for programmatic manipulation of the DI-ed components
* `Environment` - provides the CLI parameters passed to the application, the OS' and JVM's variables
  * An additional config method has to be called so the `Environment` instance can properly know the passed CLI params

### Instantiation Strategy (Scope)

TinyDI supports the following instantiation strategies:

* `ScopeDI.SINGLETON` - a particular component will be instantiated only once for the current TinyDI context. The same instance will be given to all components which require it
* `ScopeDI.PROTOTYPE` - every time a new instance of the component will be created, and given to the elements requiring it.

The default instantiation strategy for the aforementioned annotations (not applicable for `@KnownAs`) is singleton. The `@Registrar` annotation is always instantiated as `SINGLETON`.

### Naming Strategy

Every annotated component is registered by TinyDI with name which uniquely identifies it. Via this name the component may be requested later for injection by hand, or automatically by TinyDI. The default naming approach used by the library if no name has been specified explicitly is _simple_, and depends on the annotation:

* `@Registrar` and `@Supervised` - the simple class name will be used
* `@Recorded` - the method name will be used

### Special Interfaces

* `EntryPoint` - when TinyDI is done scanning and initialising DI-eligible components any of those classes which implement this interface will be executed immediately. The execution order in case more than 1 exist is undefined. For more information refer to TinyDI's javadocs.




