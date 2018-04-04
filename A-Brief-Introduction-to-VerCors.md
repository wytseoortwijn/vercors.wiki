# Introduction

This document contains a brief introduction to static verification with the VerCors toolset, in the form of a tutorial. VerCors is a toolset that allows to reason about _data-race freedom_, _memory safety_ and _functional correctness_ of high-level parallel and concurrent languages, like Java, OpenCL and OpenMP. Moreover, VerCors is designed to be modular, in the sense that extensions to other input languages (like, for example, C#) with parallel and concurrent language constructs can be added without much difficulty. The aim for VerCors is therefore to allow reasoning over many different _general_ concurrency structures, like statically-scoped concurrency (e.g. GPU kernels, dynamically-scoped concurrency (e.g. fork/join parallelism), and automated parallelism (e.g. programs that are automatically parallelised using OpenMP).

VerCors is a toolset for _static verification_, which means that VerCors analyses the source code of the program that is given as input, and determines whether the input program satisfies a given formal description of its requirements, without executing the code (techniques that rely on executing a program to verify whether is satisfies its requirements fall in the spectrum of _dynamic verification_). The program requirements are specified in the style of JML and are annotated to the program code (sometimes via special comments, sometimes via specification-only language constructs). We will shortly see an example of an annotated program that can be verified using VerCors.

It is worth noting that VerCors is not the only tool that can perform static verification on annotated programs; there are actually many tools that can do a very similar job. Examples of such tools are: Dafny, OpenJML, KeY, VeriFast, and VCC. However, VerCors distinguishes by focussing on _different parallel and concurrent language constructs_ (e.g. Dafny, OpenJML, and KeY only allow verifying sequential programs) of _high-level programming languages_ (e.g. VCC only allows to verify C programs). Moreover, VerCors is not designed to be language-dependent, but instead focusses on verification techniques for _general_ concurrency patterns.

Reasoning about the concurrent interactions of programs involves establishing that the actions of one thread do not invalidate the properties and invariants maintained and observed by all the other threads. To deal with this, VerCors uses _concurrent separation logic (CSL)_ as its logical foundation. CSL is a program logic that has a very strong notion of _ownership_ in the form of _(fractional) permissions_. A thread can only read from, or write to, shared memory if it owns enough permission to do so. We often refer to the set of permissions maintained by the thread as the _resources_ of that thread. The specification language of VerCors has constructs to deal with resources and ownership in this way. An advantage of concurrent separation logic is that, due to the explicit handling of ownership, we get properties like data-race freedom and memory safety for free; these properties are consequences of the soundness argument of the logic. In the next section we will demonstrate how to deal with ownership.

Even though VerCors is able to reason about concurrent programs, the handling of ownership brings some overhead. Tools like OpenJML and KeY, which solely target sequential programs, do not have to deal with ownership in this way (since they do not use CSL as their logical foundation) and only focus on functional properties (e.g. do all functions compute the correct intended values?). Of course, VerCors allows you to verify sequential programs too, but also then you are required to explicitly handle ownership. Therefore, if you wish to verify sequential algorithms it may be worthwhile to look at alternative tools first, to prevent having the overhead from handling ownership.

This tutorial explains how to verify simple programs with different concurrency constructs in VerCors and shows how to deal with ownership in all these cases. More specifically, [Section 2](#Resources-and-Ownership) explains the basics of dealing with ownership. [Section 3](#Loops-and-Invariants) discusses loops and loop invariants. [Section 4]() shows how to verify programs with statically-scoped parallelism, in the style of GPU programs or automated parallelism with OpenMP. [Section 5]() shows how to verify programs with fork/join concurrency, like the threading mechanism used in e.g. Java. [Section 6]() discusses statically-scoped locking, using atomic blocks, and [Section 7]() discusses handling dynamically-scoped locking, like the 'lock' and 'unlock' mechanism of Java. Finally, [Section 8]() gives a short overview of other interesting verification features of VerCors not covered by this tutorial.

# 2. Resources and Ownership
This section discusses the basics of handling ownership using a simple toy example. Even though VerCors supports multiple high-level input languages, including Java and (a subset of) C, this tutorial considers programs written in PVL, the prototypal verification language of VerCors. PVL is mainly used to prototype new verification features, and is somewhat similar to Java; it supports basic object-orientation and fork/join threading, but also has language constructs for encoding parallel blocks in the fashion of GPU kernels. Nonetheless, every example discussed in this section also works with other input languages to VerCors.

We start by considering the following simple example program, written in PVL:
```java
class Counter {
  int val;

  void incr(int n) {
    this.val = this.val + n;
  }
}
```
Note that, even though PVL supports basic object-orientation, PVL does not have access level modifiers like `public`, `private` or `protected`. Instead, all class fields and methods are public, including the field `val` and the method `incr` of the `Counter` class presented above.

If you wish, you can store this file as, say, `counter.pvl`, and try to run VerCors on this file by running `vct --silicon counter.pvl` in a console (assuming you have VerCors installed). This program currently does not contain any annotations, but we will eventually annotate the program to verify the following simple property: after calling the `incr` function, the value of `val` has been increased by an amount `n`.

However, if you run VerCors on this example, as it is now, you will see that VerCors fails to verify the correctness of the program and report an 'AssignmentFailed' error, since the caller of the method has insufficient permission to access `this.val`. First observe that `this.val` is shared-memory; there may be other threads that also access the `val` field, since fields are always public in PVL. In order to prevent other threads from accessing `this.val` while the calling thread is executing `incr`, we need to specify that threads may only call `c.incr` (on any object `c` that is an instance of `Counter`) when they have _write permission_ for `c.val`:
```java
class Counter {
  int val;

  requires Perm(this.val, 1);
  ensures Perm(this.val, 1);
  ensures this.val == \old(this.val) + n;
  void incr(int n) {
    this.val = this.val + n;
  }
}
```
We added three things to the counter program. The first is a `requires` clause, which is a _precondition_ expressing that `incr` can only be called when the calling thread has permission to write to `val`. The second is an `ensures` clause, which is a _postcondition_ expressing that, given that the `incr` function terminates (which is trivial in the above example), the function ensures write permission for `val` to the thread that made the call to `incr`. The third is a postcondition that states that after `incr` has terminated, the value of `this.val` has indeed been increased by `n`. We refer to the set of pre- and postconditions of a method as the _method contract_. If you run this annotated program with VerCors, you will see that it now passes. The remainder of this section mostly focuses on how to use the `Perm` ownership predicates.

Observe that the clause `Perm(this.val, 1)` expresses write permission for `this.val`. Recall that VerCors has a very explicit notion of ownership, and that ownership is expressed via fractional permissions. The second argument to the `Perm` predicate is a _fractional permission_; a rational number `q` in the range `0 < q <= 1`. The ownership system in VerCors enforces that all permissions for a shared memory location together can not exceed `1`. This implies that, if some thread has permission `1` for a shared-memory location, than no other thread can have any permission predicate for that location, for otherwise the total amount of permissions for that location exceeds `1` (since fractional permissions are strictly larger than `0`). For this reason, we refer to permission predicates of the form `Perm(o.f, 1)` as _write permissions_, and `Perm(o.f, q)` with `q < 1` as _read permissions_. Thread are only allowed to read from shared memory if they have read permission for that shared memory, and may only write to shared memory if they have write permission. In the above example, the function `incr` both reads and writes `this.val`, which is fine: having write permission for a field implies having read permission for that field.

Let us now go a bit deeper into the ownership system of VerCors. If one has a permission predicate `Perm(o.f, q)`, then this predicate can be _split_ into `Perm(o.f, q/2) ** Perm(o.f, q/2)`. Moreover, a formula of the form `Perm(o.f, q1) ** Perm(o.f, q2)` can be _merged_ back into `Perm(o.f, q1 + q2)`. For example, if we change the program annotations as shown below, the program still verifies successfully:
```java
requires Perm(this.val, 1/2) ** Perm(this.val, 1/2);
ensures Perm(this.val, 1/2) ** Perm(this.val, 1/2);
ensures this.val == \old(this.val) + n;
void incr(int n) {
  this.val = this.val + n;
}
```
For splitting and merging we use the `**` operator, which is known as the _separating conjunction_, a connective from separation logic. A formula of the form `P ** Q` can be read as: "_`P`, and separately `Q`_", and comes somewhat close to the standard logical conjunction. In essence, `P ** Q` expresses that the subformulas `P` and `Q` both hold, and in addition, that all ownership resources in `P` and `Q` are together _disjoint_, meaning that all the permission components together do not exceed `1` for any field.

One may also try to verify the following alteration, which obviously does not pass, since write permission for `this.val` is needed, but only read permission is obtained via the precondition. VerCors will again give an 'InsufficientPermission' failure on this example.
```java
requires Perm(this.val, 1/2);
ensures Perm(this.val, 1/2);
ensures this.val == \old(this.val) + n;
void incr(int n) {
  this.val = this.val + n;
}
```
Moreover, if you replace both ownership predicates for `Perm(this.val, 3/2)`, then surprisingly, the program still verifies. However, observe that the precondition can then never by satisfied by any caller, since no thread can have permission greater than `1` for any shared-memory location. VerCors is a verification tool for _partial correctness_; it establishes that a method is correct if, for any program state satisfying the methods' precondition, if from that state the program terminates, then the postcondition holds in the terminated state. The implication of this is that, if the precondition of a method can not be satisfied because it is absurd, then the program trivially verifies. To illustrate this, try to change the precondition into `requires false` and see what happens when running VerCors. So one has to be a bit careful about the assumptions made on the program as preconditions.

So what about the following change? Can VerCors successfully verify the following program?
```java
requires Perm(this.val, 1);
ensures Perm(this.val, 1/2);
ensures this.val == \old(this.val) + n;
void incr(int n) {
  this.val = this.val + n;
}
```

VerCors is able to verify the example program given above. However, less permission for `this.val` is ensured then is required, meaning that any thread that calls `c.incr` will need to give up write permission for `c.val`, but only receives read permission back in return, after `incr` has terminated. So this example has a _permission leak_. Recall that threads need full permission in order to write to shared heap locations, so essentially, calling `c.incr` has the effect of losing the ability to ever write to `c.val` again. In some cases this can be problematic, while in other cases this can be helpful, as losing permissions in such a way causes shared-memory to become read-only, specification-wise. However, in the scenario given below the permission leak will prevent successful verification:
```java
requires Perm(this.val, 1);
ensures Perm(this.val, 1/2);
ensures this.val == \old(this.val) + n;
void incr(int n) {
  this.val = this.val + n;
}

requires Perm(this.val, 1);
void incr2(int n) {
  incr(n);
  incr(n);
}
```

In the `incr2` method, the first call `incr(n)` will consume write permission for `this.val`, but only produce read permission in return. Therefore, the requirements of the second call `incr(n)` can not be satisfied, which causes the verification to be unsuccessful.

As a side note, from a logical perspective, VerCors is based on an _intuitionistic_ separation logic, rather than a classical separation logic. In classical separation logic permissions can not leak or become lost; the exact ownership resources of all shared memory needs to be defined precisely. Intuitionistic separation logic allows to lose resources, like what happens in our last example, and thereby comes closer to the way garbage-collecting languages like Java handle memory.

Let us consider one last variant on the counter program before moving to the next topic. Consider the following variant on our program. Would this verify?
```java
requires Perm(this.val, 1);
ensures this.val == \old(this.val) + n;
void incr(int n) {
  this.val = this.val + n;
}
```

This program does not verify and gives an 'InsufficientPermission' failure when given to VerCors. The reason is that, also in the specifications one can not read from shared-memory without the required permissions. In this program, the `ensures` clause accesses `this.val`, however no ownership for `this.val` is ensured by the `incr` method. Note that, without a notion of ownership, one can not establish the postcondition: perhaps some other thread changed the contents of `this.val` while evaluating the postcondition. By having a notion of ownership, no other thread can change the contents of `this.val` while we evaluate the postcondition of the call, since no other threads can have resources to do so.

Moreover, the order of specifying permissions and functional properties does matter. For example, the following program also does not verify, even though it ensures enough permissions to establish the postcondition:
```java
requires Perm(this.val, 1);
ensures this.val == \old(this.val) + n;
ensures Perm(this.val, 1);
void incr(int n) {
  this.val = this.val + n;
}
```

VerCors enforces that shared-memory accesses are _framed_ by ownership resources. Before accessing `this.val` in the first `ensures` clause, the permissions for `this.val` must already be known! In the program given above, the access to `this.val` in the postcondition is _not_ framed by the ownership predicate: it comes too late.

We end the section by mentioning some notational enhancements for handling with permissions. Instead of writing `Perm(o.f, 1)`, one may also write `Perm(o.f, write)`, which is perhaps a more readable way to express write permission for `o.f`. Also, instead of `Perm(o.f, q)`, one may write `Value(o.f)` to express read permission to `o.f`, where the value of the fractional permission does not matter. Consequently, `Value` ownership predicates can be split indefinitely. Moreover, one may use the `context` keyword to abbreviate both `requires` and `ensures`. For example, the following program uses `context Perm(this.val, 1)` as an abbreviation for `requires Perm(this.val, 1); ensures Perm(this.val, 1)`.
```java
context Perm(this.val, 1);
ensures this.val == \old(this.val) + n;
void incr(int n) {
  this.val = this.val + n;
}
```

# 3. Loops and Invariants