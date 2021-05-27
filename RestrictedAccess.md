# `@RestrictedAccess`




Defines a set of rules that apply to calling this method. 

If some parts of the configuration are invalid or *contradictory* to each other, an `UnexpectedSetupException` will be thrown upon trying to `build()` a configuration object.








# Parameters




### `preserveThisAnnotation`

If `false`, the annotation will be removed after transforming the method. If `true`, the annotation will be kept for runtime use.




### `exactExpectedCallStack`

If an empty list or `null`, this parameter has no effect. Otherwise, it specifies exactly the only call stack the method should accept, in reverse-chronological order.

**Example:**
```java
@RestrictedAccess (
        exactExpectedCallStack = {
                                       // 3. (*) Then `Util#foo` invokes this, `bar`, method - but this must not be included here.
                "my.program.Util#bar"  // 2. Then the `main` method invokes the `foo` method of the `Util` class.
                "my.program.Main#main" // 1. The program starts here.
        }
)
private static void bar() {}
```

We can define such configuration as *"paranoid mode"*. When it's used, all other parameters (such as `prohibitNativeTraces`) are ignored, and must not be set (otherwise the configuration will be treated as *contradictory*).