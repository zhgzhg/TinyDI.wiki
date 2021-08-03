Synopsis
========

A programmatic alternative to the annotation based registration of components (`@Registrar` + `@Recorded`) is offered by the helper class `TinyDynamicDI`. The latter allows the creation of Java proxies bound to pseudo-instance of the `@Recorded` annotation. Using this approach instead of the traditional inheritance allows to DI even final classes.

Example
=======

For simplicity let's assume the following class has to be dynamically registered for DI.

```
public interface MyInterface {
  void sayHi();
}
public class MyComponent implements MyInterface {
  @Override public void sayHi() { System.out.println("Hi"); }
}
```

The dynamic registration will have to provide:
* An instance supplier of the object
* Class information about the registered component
* `@Recorded` annotation settings - registered component's name, and instantiation strategy

To turn `MyComponent` into DI component can be done like that:

```
Recorded myComponentProxy = TinyDynamicDI.attachRecordedAnnotation(
       () -> new MyComponent(), // new instance supplier
       MyComponent.class,       // the class object of the dynamically registered component
       new RecordedAnnotation("myComponent", ScopeDI.PROTOTYPE) // name and instantiation strategy
);

```

Registering the above variable into TinyDI can happen during its configuration:

```
TinyDI.config()
        .records(myComponentProxy)
        .basePackages("someFqdnRootPackageToScan")
        .configure();
```

The newly registered component can be injected into any class via its constructor, or via the additional component methods provided by `TinyDI`. An example of the second one is given below:

```
@Supervised
public class ComponentUser {
  public ComponentUser(TinyDI context) {
    MyInterface component = context.componentFor("myComponent");
    component.sayHi();
  }
}
```
