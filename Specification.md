# ActionScript 3 Language Specification

Version 0.0

March 2016

<br/>

The as3lang community is making this specification available as an open working document.

The [original specification is provided by Adobe](http://help.adobe.com/livedocs/specs/actionscript/3/wwhelp/wwhimpl/js/html/wwhelp.htm)  
Copyright © 2006 Adobe Systems Incorporated  
All rights reserved.

ActionScript is a trademark of Adobe Systems.

**Acknowledgments**

**Editing**: Jeff Dyer

**Co-editors**: Edwin Smith, Gary Grossman, Francis Cheng

**First Edition**: January 2006

Adobe Systems Incorporated  
601 Townsend St.  
San Francisco, CA 94103

<br/>

## Table of Contents

* [1 Tutorial introduction](#1)
  * [1.1 Hello world](#1.1)
  * [1.2 Expressions](#1.2)
  * [1.3 Statements](#1.3)
  * [1.4 Variables](#1.4)
  * [1.5 Functions](#1.5)
  * [1.6 Classes](#1.6)
  * [1.7 Interfaces](#1.7)
  * [1.8 Packages](#1.8)
  * [1.9 Namespaces](#1.9)
* [2 Design perspective](#2)
  * [2.1 Compatibility with existing programs](#2.1)
  * [2.2 Compatibility with existing object models](#2.2)
  * [2.3 Controlling the visibility of names](#2.3)
  * [2.4 Choosing between reliability and flexibility](#2.4)
* [3 Phases and dialect interpretation](#3)
  * [3.1 Parsing](#3.1)
  * [3.2 Verifying](#3.2)
    * [3.2.1 Compile time constant expressions](#3.2.1)
  * [3.3 Evaluating](#3.3)
  * [3.4 Strict verification](#3.4)
    * [3.4.1 Type errors](#3.4.1)
    * [3.4.2 Strict errors](#3.4.2)
* [4 Definitions](#4)
  * [4.1 Bound method](#4.1)
  * [4.2 Class](#4.2)
  * [4.3 Class method](#4.3)
  * [4.4 Class variable](#4.4)
  * [4.5 Delegate](#4.5)
  * [4.6 Final](#4.6)
  * [4.7 Function](#4.7)
  * [4.8 Function Closure](#4.8)
  * [4.9 Instance](#4.9)
  * [4.10 Instance method](#4.10)
  * [4.11 Instance variable](#4.11)
  * [4.12 Method](#4.12)
  * [4.13 Object](#4.13)
  * [4.14 Property](#4.14)
  * [4.15 Prototype](#4.15)
  * [4.16 Sealed](#4.16)
  * [4.17 Slots](#4.17)
  * [4.18 Trait](#4.18)
* [5 Names](#5)
  * [5.1 Definition names](#5.1)
  * [5.2 Reference names](#5.2)
  * [5.3 Name lookup](#5.3)
    * [5.3.1 Object references](#5.3.1)
      * [5.3.1.1 Unqualified object references](#5.3.1.1)
    * [5.3.2 Lexical references](#5.3.2)
* [6 Types](#6)
* [7 Variables](#7)
* [8 Functions](#8)
* [9 Classes](#9)
* [10 Interfaces](#10)
* [11 Packages](#11)
* [12 Namespaces](#12)
* [13 Lexical Structure](#13)
* [14 Expressions](#14)
* [15 Statements](#15)
* [16 Directives](#16)
* [17 Definitions](#17)
* [18 Errors](#18)
* [19 Native objects](#19)
* [20 Compatibility with the static profile](#20)
* [21 Compatibility with ECMAScript edition 3](#21)
* [22 Compatibility with E4X](#22)

<br/>

# <a name="1"/>1 Tutorial introduction

An ActionScript program consists of zero or more package definitions followed by zero or more directives, which includes non-package definitions and statements. Statements inside and outside of package definitions are evaluated in order, independent of their nesting inside a package.

## <a name="1.1"/>1.1 Hello world

The following sections show various ways to implement simple programs such as the familiar 'hello, world' program in ActionScript 3.0:

```ActionScript3
trace("hello, world");
```

This is a single expression statement that calls a function named `trace()` with the argument that is a literal string `"hello, world"`. An expression statement does nothing but execute an expression.

## <a name="1.2"/>1.2 Expressions

Here are some examples of expressions:

```ActionScript3
x = 1 + 2
x = y()
x = y..z
x = o.ns::id
```

Expressions evaluate to values:

  - `1+2` evaluates to `3`.
  - `y()` evaluates to the result of calling the function `y` with no arguments.
  - `y..z` evaluates to the set of all properties identified by `z` in the value of `y` and the descendants of `y`. The descendants accessor operator `(..)` is part of the ActionScript 3.0 implementation of ECMAScript for XML (E4X).
  - `o.ns::id` evaluates to the value of the property `ns::id` of the value of `o`, where `o` represents an object, `ns` represents a namespace, and `id` represents an identifier.


## <a name="1.3"/>1.3 Statements

Statements are executed in the order that they appear in a block. Some statements change control flow by abrupt completion, such as `break` and `continue`, or by iteration, such as `while` and `do`. An example of a statement follows:

```ActionScript3
for (var i:int = 0; i < 5; i++) {
    trace(i);
}
```

## <a name="1.4"/>1.4 Variables

Variables define properties whose values can change at runtime. They can be defined with either the `var` keyword or the `const` keyword. A variable that is defined with the `var` keyword may be assigned by any code that can access it. A variable that is defined with the `const` keyword may only be set by its initializer, or its class's instance constructor if it is an instance variable. An example of variables follows:

```ActionScript3
var x = 10
const PI = 3.1415
```

## <a name="1.5"/>1.5 Functions

Functions define properties whose values can be called. An example of a function follows:

```ActionScript3
function hello() {
    trace("hello, world")
}
hello()
```

Depending on where a function is defined, it results in a property whose value is a function closure or a method. A function closure is a first class object that can be treated as a collection of properties or a callable object. A method is tightly bound to the object that it is associated with. The `this` reference of a function is bound to the base object of the call expression, or the global object if none is specified.

```ActionScript3
function hello() {
    trace("hello, world")
    trace(this) // this refers to global object
}
hello()
```

A method is a function that is tightly bound to an object. A method can be extracted from its instance, but, unlike function closures, the value of `this` always refers to the instance it is extracted from.

## <a name="1.6"/>1.6 Classes

A class is an object that can be used as a constructor of instances that share the same type and properties. An example of a class follows:

```ActionScript3
class Greeter {
    var saying = "hello, world"
    function hello() { 
        trace(saying)
    }
}
var greeter : Greeter = new Greeter
greeter.hello()
```

Class definitions are used to define the fixed properties of a class object. Property definitions that are marked with the `static` attribute become properties of the class object, and those that are not become properties of instances of the class.

Class and instance properties are either methods or slots. A method is defined by a function definition inside a class definition. A method has a definition (called a method trait) that is shared among all instances of the same type. Unlike an ordinary function object, a method is tightly bound to the object it is associated with. Whenever and however it gets invoked, the meaning of the expression `this` is always the same. In fact, methods can be extracted from their instance and treated as first class objects (called bound methods), much like function objects can be. There is one important difference between a function closure and a bound method. With a bound method, the `this` reference is bound into the object so that whenever it is invoked the original `this` reference is used. With a function closure, `this` is generic and refers to any object the function happens to be associated with when it is invoked.

Slots are defined by variable definitions inside a class definition. An instance variable has a definition (called a slot trait) that is shared among all instances of the same type, but a unique location in each object.

## <a name="1.7"/>1.7 Interfaces

An interface defines a contract between an instance and code that uses that instance. When a class implements an interface, it guarantees that it will provide the methods declared in that interface. An implementing method must be declared `public`, in which case it will implement all unimplemented interface methods with the same identifier. An example of an interface follows:

```ActionScript3
interface Greetings {
    function hello()
    function goodmorning()
}

class Greeter implements Greetings {
    public function hello() { 
        trace("hello, world")
    }
    public function goodmorning() { 
        trace("goodmorning, world")
    }
}
var greeter : Greetings = new Greeter()
greeter.hello()
```

## <a name="1.8"/>1.8 Packages

Packages in ActionScript are very similar to packages in Java and namespaces in C# and C++. Packages are useful for organizing frameworks (or toolkits, or APIs) into sets of related definitions: classes, namespaces, interfaces, functions, and variables.

Client code can import all or parts of a package to access the functionality it provides without cluttering its global namespace with unneeded names. In the following example, the `import` directive makes the class `Greeter` visible to the global code that contains the import directive.

```ActionScript3
package actors {
    public class Greeter {
        public function hello() { 
            trace("hello, world")
        }
    }
}
import actors.Greeter
var greeter : Greeter = new Greeter
greeter.hello()
```

## <a name="1.9"/>1.9 Namespaces

Namespaces are useful for controlling the visibility of a set of properties independent of the major structure of the program. Packages, classes and interfaces, along with their implicitly defined access control namespaces, allow authors to control the visibility of names in parallel with the organization of those packages, classes and interfaces. But it is sometimes necessary to control the names independent of the lexical structure of a program. Examples of this include the following:

  - Making the public interface of a set of classes look different to different client modules
  - Evolving a class over time without changing the behavior of existing programs
  - Providing privileged access to a limited set of clients

Use packages to give or gain access to a set of features. Use namespaces to give or gain access to a particular facet, version, or privilege independent of the structure of a program. An example that uses namespaces follows:

```ActionScript3
// ActionScript file: actors/English.as
package actors{
    public namespace English = "http://www.adobe.com/2007/Examples/English";
}

// ActionScript file: actors/French.as
package actors {
    public namespace French = "http://www.adobe.com/2007/Examples/French";
}

// ActionScript file: actors/BilingualGreeter.as
package actors {
    public class BilingualGreeter {
        English function hello():void { 
            trace("hello, world");
        }
        French function hello():void { 
            trace("bonjour, le monde");
        }
    }
}

// ActionScript file: Test.as
package {
    import flash.display.Sprite;
   
    public class Test extends Sprite
    {
        public function Test()
        {
        }
    }
}

import actors.*;
var greeter : BilingualGreeter = new BilingualGreeter();
use namespace English;    // Make all identifiers in the English namespace
                          // visible
greeter.hello();          // Invoke the English version
greeter.French::hello();  // Invoke the French version
```

<br/>

# <a name="2"/>2 Design perspective

It is sometimes difficult to understand design decisions without understanding the perspective of the designers. Here are the major viewpoints that have grounded the design changes introduced in ActionScript 3.0 and ECMA-262 edition 4.

## <a name="2.1"/>2.1 Compatibility with existing programs

ECMAScript was originally designed for and used by consumers of host object models. Because ECMAScript is one of the most widely used programming languages, it is important that existing ECMAScript-compliant programs continue to work in systems that are updated to support the new definition of the language.

Therefore, programs written for ECMA-262 edition 3, compact profile, or ECMAScript for XML (ECMA-357 edition 2, also known as E4X) must continue to behave the same way in both ActionScript 3.0 and ECMA-262 edition 4.

## <a name="2.2"/>2.2 Compatibility with existing object models

Through 10 years of use, ECMAScript has come under great pressure to become a language for creating object models. This is a natural consequence of the need for application and tool developers to extend and override the functionality of the built-in objects provided by host environments. A few examples of this include HTML, Flash, Acrobat, and VoiceXML.

These embeddings contain host objects with behaviors that can only be approximated with the features of ECMA-262 edition 3, and as such are implemented in a way that is inefficient and fragile.

Therefore, one of the mandates of edition 4 is to make it possible to create object models, such as the ECMA-262 edition 3 built-ins, HTML DOM and ActionScript API, in a way that not only makes it natural to give these object models behavior like the existing object models, but that also makes them robust and efficient.

## <a name="2.3"/>2.3 Controlling the visibility of names

It is a well-known problem that naming conflicts arise when independently created libraries are used by a single application. It is also common that the meaning of a name must be different for different uses of a single component.

Therefore, edition 4 strives to minimize the occurrence of naming conflicts when independently created libraries are used by a single application and make it possible to resolve those conflicts when they do occur. Furthermore, edition 4 strives to make it possible for users to select the meaning of names between versions and uses.

## <a name="2.4"/>2.4 Choosing between reliability and flexibility

Whereas the original purpose of ECMAScript was to provide a scripting language for automating web pages and other hosted applications where lenient runtime behavior is preferred and scripts are small enough that performance is often not a concern, libraries written in ECMAScript can be very large and complex, and be constrained by aggressive performance requirements. These libraries are often created ahead of time using IDEs and stand-alone compilers. In this case, developers are willing to give up some flexibility to be guaranteed that certain kinds of errors will not occur at runtime, and that their code will run as efficiently as possible.

Also, it is desirable when targeting low-powered platforms to minimize the amount of processing that must occur to execute programs on the client.

Therefore, edition 4 allows developers to trade flexibility and compatibility for reliability and efficiency by choosing a well-defined subset of ECMAScript that can be compiled ahead-of-time for more aggressive compile-time semantic analysis and optimization.

<br/>

# <a name="3"/>3 Phases and dialect interpretation

There are three phases of execution: parsing, verification and evaluation. Invalid programs will terminate during one of these three phases, before the program runs to completion.

There are two dialects of the language described by this specification, one a subset of the other. These languages differ only in that one has additional verification rules. The more permissive language is called the standard dialect, and the more restrictive language is called the strict dialect.

## <a name="3.1"/>3.1 Parsing

The parsing phase translates the source code of a program into an internal format suitable for verification. The syntax rules of the language are described using grammar productions throughout this specification.

## <a name="3.2"/>3.2 Verifying

The verification phase ensures that the program obeys the static semantics of the language. In the standard dialect, verification may be done anytime before a construct is first evaluated. In the strict dialect, verification must happen before any part of the program is evaluated.

The differences in the verification rules of the standard dialect and the strict dialect mean that some programs that would verify in the standard language will not verify in the strict language. However, all programs that verify in the strict language will verify and run with the same behavior in the standard language.

### <a name="3.2.1"/>3.2.1 Compile time constant expressions

A compile time constant expression is an expression whose value can be determined at compile time (during verification), before any part of the program has been executed. Compile time constant expressions consist of the following sub-expressions:

  - Literals such as null, Number, Boolean and String literals
  - References to properties whose values are compile-time constants
  - Operators whose results can be computed at compile time

Expressions in certain contexts are required to be compile time constant expressions:

  - Type annotations
  - Inheritance clauses references
  - Attributes
  - Pragma arguments (for example, use namespace ns2)

Of these, inheritance clause references and attributes must not have forward references.

## <a name="3.3"/>3.3 Evaluating

The evaluation phase takes the parsed, verified program and evaluates it to produce side effects in its host environment and a final value. The semantics of evaluation are the same for both dialects of the language.

## <a name="3.4"/>3.4 Strict verification

The goal of strict mode is reliability of new programs. The strict language is a subset of the standard language and has three kinds of constraints:

  - Expressions have static types and type errors are verification errors
  - Common programming errors are caught by additional verification rules
  - Verification errors are reported ahead-of-time

### <a name="3.4.1"/>3.4.1 Type errors

Here is an example of a program that is valid in the standard dialect but not valid in the strict dialect:

```ActionScript3
class A {}
class B extends A {}
var a : A = new B
var b : B = a        // type error, static type of 'a' is A,
                     // which is incompatible with B
```

In the standard dialect this program has no error, since type errors are runtime errors and the runtime value of a is an instance of B, which is clearly a member of the type B.

### <a name="3.4.2"/>3.4.2 Strict errors

The strict dialect adds various semantic errors to catch common programming mistakes that are allowed in the standard dialect for the sake of compatibility and flexibility.

Verification errors of strict mode fall into these categories:

  - Function call signature matching
  - Duplicate definition conflicts
  - Unbound references
  - Dynamic addition of properties on sealed objects
  - Writing to const variables
  - Deleting fixed properties
  - Comparison expressions with incompatible types
  - Unfound packages

<br/>

# <a name="4"/>4 Definitions

This section defines terms used elsewhere in this specification.

## <a name="4.1"/>4.1 Bound method

A bound method is a method that is extracted from the instance to which it is attached. This typically occurs when a method is passed as an argument to a function. Such a method is bound to the original instance in that the `this` reference continues to refer to that instance.

## <a name="4.2"/>4.2 Class

Every class definition is represented by a special class object that stores information about the class. Among the constituents of the class object are two traits objects and a prototype object. One traits object stores information about the static properties of the class. The other traits object stores information about the instance properties of the class and serves as the primary mechanism for class inheritance. The prototype object is a special object that can be used to share state among all instances of a class.

## <a name="4.3"/>4.3 Class method

A class method, also called a static method, is a method that is attached to an entire class, rather than to an instance of a class. Class methods, unlike instance methods, can only be accessed through the class, and cannot be accessed through a class instance.

## <a name="4.4"/>4.4 Class variable

A class variable, also called a static variable, is a variable that is attached to a class object rather than to an instance of the class. Class variables, unlike instance variables, can only be accessed through the class, and cannot be accessed through a class instance.

## <a name="4.5"/>4.5 Delegate

Delegates are objects that can substitute for other objects during property name lookup. Every object has a delegate, which is either of the same type as that object or of type Object. An instance of a class is an example of an object that has a delegate of the same type. Class instances all share the same delegate &mdash; the defining class's prototype object. A class's prototype object is a special instance of that class that provides a mechanism for sharing state across all instances of a class.

At runtime, when a property is not found on a class instance, the delegate, which is the class prototype object, is checked for that property. If the prototype object does not contain the property, the process continues with the prototype object's delegate. A prototype object is an example of an object that has a delegate of type Object. All class prototype objects share the same delegate &mdash; a special static property of the Object class named `Object.prototype`.

## <a name="4.6"/>4.6 Final

A class declared as final cannot be extended. A method declared as final cannot be overridden.

## <a name="4.7"/>4.7 Function

A function is a callable object. A function can be either a function closure or a method, depending on how the function is defined.

## <a name="4.8"/>4.8 Function Closure

A function closure is a function that is neither attached to another object nor defined as part of a class. Function closures are first-class objects that can be treated as a collection of properties or as callable objects. Contrast function closures with methods, which are functions that are attached to an object or an instance of a class.

## <a name="4.9"/>4.9 Instance

An instance is an object that is created using a class definition.

## <a name="4.10"/>4.10 Instance method

An instance method is a method defined without the `static` attribute. Instance methods attach to a class instance instead of to the class as a whole.

## <a name="4.11"/>4.11 Instance variable

An instance variable is a variable defined without the `static` attribute. Instance variables attach to a class instance instead of to the class as a whole.

## <a name="4.12"/>4.12 Method

A method is a function that is attached to an object or an instance of a class. Contrast with function closures, which are functions not attached to an object or an instance of a class.

## <a name="4.13"/>4.13 Object

Every value visible in a program is an object. An object is a collection of properties.

## <a name="4.14"/>4.14 Property

A property associates a name with a value or method. A method can be either a get or set accessor or an ordinary method. Fixed properties cannot be redefined or deleted. Dynamic properties are created at runtime and can be redefined and deleted. Internally, fixed properties are expressed as traits. Dynamic properties are expressed as a map between names and values.

## <a name="4.15"/>4.15 Prototype

A prototype object is a special class instance that is stored internally by a class object. It is an object that becomes the implicit delegate shared by all instances of a particular class or function. A class prototype is an instance of that class, while the prototype's delegate is an instance of Object.

## <a name="4.16"/>4.16 Sealed

An object is sealed if properties cannot be added to it at runtime. By default, class definitions create sealed class instances. To define a class that creates instances that are not sealed, use the `dynamic` attribute when declaring the class.

## <a name="4.17"/>4.17 Slots

A slot is a location inside an instance used to store the value of a variable property. A slot is allocated for each variable declaration.

## <a name="4.18"/>4.18 Trait

A trait is a fixed property shared by all instances of the same type. The collection of traits defines the invariants of the object's type. For this reason, use the traits object to describe the type of an object. Traits are declared in the definition of the class used to create an object.

```ActionScript3
class A 
{
    var x
    function m() { }
    function get y() { return 10 }
    function set y(v) { }
}
```

Each member of this class definition causes a trait to be added to the traits object for instances of `A`. When an instance is created by class `A`, the resulting object has the properties `x`, `m`, and `y`, implemented by traits for var `x`, function `m`, function `get y` and function `set y`.

Traits express the type of an instance. All traits are copied down to the derived traits objects. All traits must be implemented. Interface members are abstract and so their traits must be implemented in any class that inherits them.

<br/>

# <a name="5"/>5 Names

A name consists of a string and a namespace. Names are introduced into a particular scope by a definition. Those definitions are referred to by names that result from expressions.

The qualified forms result in a single name consisting of the given qualifier and identifier. The unqualified forms result in a set of names consisting of strings qualified by the open namespaces.

The visibility of an identifier is controlled by the set of open namespaces. The set of open namespaces includes all of the implicitly opened namespaces and the namespaces opened by the user. The implicitly opened namespaces are as follows:

  - Public namespace
  - Internal namespace for the current package
  - Private namespace for the current class
  - Protected namespaces for the current class

The namespaces opened by the user are controlled by the use namespace directives that are in scope. For example:

```ActionScript3
namespace mx = "http://macromedia.com/mx"
use namespace(mx)
o.m()
```

In this example, the reference to `o.m()` will involve the names qualified by the namespace `mx` as well as the implicitly opened namespaces: `public`, `internal`, etc.

The terms namespace and qualifier are used interchangeably when talking about qualified names.

## <a name="5.1"/>5.1 Definition names

A name introduced by a definition might get its qualifier from one of various sources:

  - Top-level definitions in a package have the package name as their qualifier
  - Top-level definitions outside of a package are placed into an anonymous namespace that is unique to the source code file that contains the definitions, which means that such definitions are visible only within that file.
  - Interface members have the interface name as their qualifier
  - Dynamic property names have the public namespace as their qualifier
  - Definitions inside a class have the internal namespace of the current package as their qualifier, unless a namespace attribute is specified
  - A definition with a namespace attribute has its corresponding namespace as its qualifier
  - A definition with an access control attribute has the implicitly defined namespace for that access specifier as its qualifier

It is an error to introduce a name with an identifier that has already been defined in an open namespace in the same scope, but with a different qualifier.

## <a name="5.2"/>5.2 Reference names

Reference names result from various forms of expressions. The two main distinctions in these forms are whether the name is qualified or unqualified, and whether the identifier is a literal identifier or an expression.

The following table shows the kinds of references that include qualified and unqualified, literal and expression names.

|              | Literal | Expression |
|:-------------|:--------|:-----------|
| Unqualified  | `o.id, id` | `o[expr]` |
| Qualified    | `o.q::id`, `q::id` | `o.q::[expr]`, `q::[expr]` |

  - A qualified or unqualified literal identifier is equivalent to the dynamic form with its expression operand replaced by a string literal representing the literal identifier
  - An unqualified expression reference results in multiple names (called a multiname), one for every open namespace combined with the string value of the expression `expr`
  - A qualified expression reference results in a qualified name that consists of the value of the qualifier `q` combined with the string value of the expression `expr`

## <a name="5.3"/>5.3 Name lookup

An expression involving a name results in an internal reference value used by certain operators to perform actions. To describe name lookup, we distinguish between two types of references: those that include a base object (object references), and those that do not (lexical references.)

Looking up a reference involves determining its ultimate qualified name (in the case of unqualified references) and its base object.

### <a name="5.3.1"/>5.3.1 Object references

Object references result from expressions involving the dot or bracket operators. They may be qualified or unqualified. The following table shows various forms of object references.

|             | Literal   | Expression |
|:------------|:----------|:-----------|
| Unqualified | `o.id`	  | `o[expr]`  |
| Qualified   | `o.q::id` | `o.q::[expr]` |

We use the expression form of references to describe the name lookup semantics. However, every literal name can be rewritten as an expression name through the following steps:

  - If the expression is an unqualified literal name, then replace the dot operation `o.id` with a bracket operations of the form `o['id']`
  - Otherwise, the expression is a qualified literal name, so replace the operand of the dot operation with the dot operation `o.q::['id']`

#### <a name="5.3.1.1"/>5.3.1.1 Unqualified object references

The unqualified expression `o[expr]` is a reference to a property of the value of the expression `o` that has a name that matches one of the names of the set of names (multiname) composed in the following way:

  - Let `id` be the string value of the expression `expr`
  - Let `m` be an empty set of names
  - For each namespace `q` in the set of open namespaces:
    - Let `n` be a name with the qualifier `q` and the identifier `id`
    - Add `n` to the set of names `m`
  - Return `m`

The single name of a multiname reference `r` is determined by the following steps:

  - Let `t` be the least derived type of `x` that contains at least one of the names in the multiname set `m` of the reference `r`
  - Let `m'` be the intersection of the set of names `m` and the property names in `t`
  - Let `n` be the set of names in the most derived type of `x` and in `m'`
  - If `n` is empty, return the name in `m` that is qualified by the `public` namespace
  - If `n` contains one name, then return that name
  - Report an ambiguous reference error

The base object of this reference is the value of the expression `o`.

#### Qualified object references

```ActionScript3
o.q::[expr]
```

This is a reference to a property inside the value of `o` that matches a single name. Because the qualifier is explicit, the qualified name is straightforward to compute:

  - Let `ns` be the value of the expression `q`
  - Let `id` be the string value of the expression `expr`
  - Return the qualified name consisting of the namespace `ns` and the identifier `id`

The base object of this reference is the value of the expression `o`.

### <a name="5.3.2"/>5.3.2 Lexical references

```ActionScript3
q::[expr]
q::id
id
```

Lexical references result from expressions involving a name but no base object. Whether a lexical reference is qualified or unqualified, with a literal identifier or expression, it results in a search of the scope chain of the lexical environment until either a match is found or the last scope is searched.

The scope chain might include the following kinds of scopes:

  - Code inside a `with` statement will have a `with` frame as the inner most scope on the scope chain.
  - Code inside a function definition will have an activation object on its scope chain.
  - Code inside an instance method will have the instance `this` object on its scope chain.
  - Code inside of a class definition, including in instance and static methods, will have the class objects of its base classes and the current class on the scope chain. The inner most class object corresponds to the most derived class, and the outermost class object corresponds to the Object class.
  - Code everywhere has the global object as the outer most object on its scope chain.

The base object of a lexical reference is computed through the following steps:

  - Let `s` be the list of scopes enclosing the reference being evaluated.
  - Let `n` be the qualified name or set of qualified names that result from the operation described in section [5.3.1.1 Unqualified object references](#5.3.1.1).
  - Search the scopes in `s` starting from the innermost scope and continuing outwards until a scope is found that contains a property that matches `n`, or all scopes have been searched.
  - If a match is found, return the scope that contains the matching property.
  - Report a property not found error.

<br/>

# <a name="6"/>6 Types

![test](https://raw.githubusercontent.com/as3lang/ActionScript3/master/as3_specificationa.jpg)

TODO

<br/>

# <a name="7"/>7 Variables

TODO

<br/>

# <a name="8"/>8 Functions

TODO

<br/>

# <a name="9"/>9 Classes

TODO

<br/>

# <a name="10"/>10 Interfaces

TODO

<br/>

# <a name="11"/>11 Packages

TODO

<br/>

# <a name="12"/>12 Namespaces

TODO

<br/>

# <a name="13"/>13 Lexical Structure

TODO

<br/>


# <a name="14"/>14 Expressions

TODO

<br/>


# <a name="15"/>15 Statements

TODO

<br/>


# <a name="16"/>16 Directives

TODO

<br/>


# <a name="17"/>17 Definitions

TODO

<br/>


# <a name="18"/>18 Errors

TODO

<br/>


# <a name="19"/>19 Native objects

TODO

<br/>


# <a name="20"/>20 Compatibility with the static profile

TODO

<br/>


# <a name="21"/>21 Compatibility with ECMAScript edition 3

TODO

<br/>


# <a name="22"/>22 Compatibility with E4X

TODO

<br/>