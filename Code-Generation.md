# Code Generation in Access Warden

Contrary to **[Lombok](https://projectlombok.org/)** that works as an [annotation processor](https://docs.oracle.com/javase/8/docs/api/javax/annotation/processing/Processor.html) and is based on a *bug* in the Java compiler that lets it modify the existing [AST (abstract syntax tree)](https://en.wikipedia.org/wiki/Abstract_syntax_tree) of your code *before* actual compilation (conversion of `.java` source to `.class` bytecode), **Access Warden** does *not* interfere with the compilation phase of your application. Instead, it uses [ASM](https://asm.ow2.io/) to *modify* the *existing*, already *compiled* [JVM (Java Virtual Machine) bytecode](https://en.wikipedia.org/wiki/Java_bytecode).

Let's discover how it all works under the hood on the example of the [**`@RestrictedAccess`**](https://github.com/MeGysssTaa/access-warden/wiki/RestrictedAccess) annotation.


# Workflow Explained

This is what the workflow of **[Access Warden Core](https://github.com/MeGysssTaa/access-warden/wiki/The-Core-module)** looks like:
1. Wait for an input application JAR to be passed (that is, you *first* build your application executable).
2. Create (basically, compile) a new class file in a special dedicated package, we'll refer to it as to *checker class*. This class is an utility-class — that is, it is `final` (cannot be inherited from) and has a `private` default constructor (cannot be instantiated).
3. Walk through all compiled classes (`.class` files) within the application executable archive (`.jar`).
4. Analyze bytecode in each compiled class (that is, in each *already existing* class of your application, *including* all of the library classes shaded in your JAR).
5. For each method in the analyzed class:
    1. If the method is annotated with `@RestrictedAccess`, proceed to **step 5.ii**, else continue to the next method (**step 5**).
    2. Attempt to form a `RestrictedAccess.Configuration` object based on the annotation parameters.
    3. If an `UnexpectedSetupException` is caught, it is logged, and the method is not transformed (continue to **step 5**). Otherwise (if the configuration seems to be valid), proceed to **step 5.iv**.
    4. Delete the annotation from the method (if the `preserveAnnotation` parameter is set to `false`). 
    5. Generate a new method with a random name in the *checker class*, with access flags `public`, `static`, and `synthetic` (to outline the fact the method is generated and should never be manually called). We'll refer to this method as to *checker method*.
    6. Generate bytecode instructions in the *checker method* that will resolve the current context at runtime, remove the *checker class* from this context, and check if the context matches the `RestrictedAccess.Configuration` object created earlier from the annotation parameters.
    7. Insert bytecode instructions in the *beginning* of the currently analyzed method that will call the *checker method*. That is, now, whenever this (analyzed) method will be invoked, the special *checker method* dedicated to this particular method located in the *checker class* will be called to check if the current call stack and environment are valid (otherwise a `java.lang.SecurityException` will be thrown).
    8. Continue to the next method (**step 5**), if there are still any, or to the next class (**step 4**), if there are still any, or to **step 6** otherwise.
6. Insert the generated *checker class* with all the generated special *checker methods* in the input JAR.
7. Replace all changed classes (classes with at least one transformed method) in the input JAR (delete old `.class` files, insert new `.class` files).
8. Save the updated input JAR.
9. Now the build JAR you provided that previously contained "hint" to **Access Warden** (annotations and other stuff) is working and runnable. And it is now *protected against arbitrary unwanted access to critical parts.*


# Optimizations

**Access Warden** attempts to generate as minimal code as possible. For example, it will omit configuration builder methods with empty lists (keeping them `null` internally implies `Collections.emptyList()` already). Another example is `int` generation on stack: for a few smallest values, elementary instructions `iconst_0`, `iconst_1`, ..., `iconst_5` are used; for values in range [Byte.MIN_VALUE; Byte.MAX_VALUE] `bipush` is used; for values in range [Short.MIN_VALUE; Short.MAX_VALUE] `sipush` is used; finally, for all other values, `ldc` is used.
