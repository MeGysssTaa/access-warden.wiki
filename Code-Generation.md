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
    5. f
