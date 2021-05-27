# Code Generation in Access Warden

Contrary to **[Lombok](https://projectlombok.org/)** that works as an [annotation processor](https://docs.oracle.com/javase/8/docs/api/javax/annotation/processing/Processor.html) and is based on a *bug* in the Java compiler that lets it modify the existing [AST (abstract syntax tree)](https://en.wikipedia.org/wiki/Abstract_syntax_tree) of your code *before* actual compilation (conversion of `.java` source to `.class` [bytecode](https://en.wikipedia.org/wiki/Java_bytecode)), **Access Warden** does *not* interfere with the compilation phase of your application. Instead, it uses [ASM](https://asm.ow2.io/) to *modify* the *existing*, already *compiled* [JVM bytecode](https://en.wikipedia.org/wiki/Java_bytecode).


# Workflow Explained

This is what the workflow of **[Access Warden Core](https://github.com/MeGysssTaa/access-warden/wiki/The-Core-module)** looks like:
1. Wait for an input application JAR to be passed (that is, you *first* build your application executable).
2. Create (basically, compile) a new class file in a special dedicated package, we'll refer to it as to *checker class*. This class is an utility-class — that is, it is `final` (cannot be inherited from) and has a `private` default constructor (cannot be instantiated).
2. Walk through all compiled classes (`.class` files) within the application executable archive (`.jar`). Analyze bytecode in each.

