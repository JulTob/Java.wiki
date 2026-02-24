# `java.lang`
</code>

The __core foundation__ of the Java language. This package is automatically imported in every Java program, which means you are already using it even if you never write an import statement.


It provides the fundamental building blocks of Java:
- Primitive wrappers (`Integer`, `Double`, `Boolean`)
- Core object model (`Object`, `Class`)
- Strings and text handling (`String`, `StringBuilder`)
- Math utilities (`Math`, `StrictMath`)
- Threading and concurrency basics (`Thread`, `Runnable`)
- Exceptions and error handling (`Exception`, `Error`, `Throwable`)

In short: __language semantics + runtime essentials__.

# `java.util`
A __utility toolbox__ for everyday programming tasks. If `java.lang` is the foundation, `java.util` is the Swiss army knife.

Core areas:
- Collections framework (lists, sets, maps, queues)
- Data structures and algorithms support
- Date and time utilities (legacy and some modern support)
- Random number generation
- Optional values and helper abstractions
- Configuration and resource bundles
- Iteration and functional utilities

This package enables __data manipulation, storage, and algorithmic workflows__.

# `java.net`

The package responsible for __network communication__. It allows programs to talk to other programs across machines, whether locally or over the internet.


Main capabilities:

- URL handling and resource access
- TCP and UDP socket communication
- Client-server networking primitives
- IP addressing and network configuration
- High-level HTTP connections

It facilitates __distributed systems, web communication, and network protocols__.

# `java.applet`


A historical package used to create __Java applets__: small programs embedded inside web pages and executed by a browser.

Key characteristics:

- GUI components embedded in browsers
- Sandboxed execution model
- Interaction with HTML pages

Important note:
Applets are now __deprecated and obsolete__ in modern Java development due to security and browser compatibility issues. They remain relevant mainly for historical understanding.

# java.awt

The __Abstract Window Toolkit (AWT)__ provides the first generation of Java graphical user interface (GUI) tools.

Core functionalities:
- Windows, frames, dialogs
- Buttons, labels, text fields
- Layout management systems
- Event handling (mouse, keyboard, actions)
- Graphics drawing primitives
- System-native UI integration

AWT acts as a bridge between Java and the operating system’s native windowing system, enabling __desktop applications with graphical interfaces__.


# javax.swing

A more advanced GUI toolkit built on top of AWT, designed to be __platform-independent and visually flexible__.

Main features:
- Rich set of widgets (tables, trees, menus, panels)
- Customizable look and feel
- MVC-inspired architecture
- Lightweight components (not OS-dependent)
- Advanced rendering and interaction models

Swing enables the creation of __complex desktop applications with sophisticated interfaces__, going far beyond what AWT alone can provide.


Overall perspective:

Package   | Domain        | Purpose
--------- | ------------- | --
java.lang | Language core | Fundamental runtime and object model
java.util | Utilities | Data structures and helpers
java.net | Networking | Communication between systems
java.applet | Legacy GUI | Browser-embedded programs (obsolete)
java.awt | GUI foundation | Native windowing toolkit
javax.swing | Advanced GUI | Rich desktop interfaces


These packages collectively illustrate Java’s philosophy:  __write once, run anywhere__, spanning from low-level language primitives to full graphical applications.