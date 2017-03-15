## Sequences

VerCors uses the notation `seq<T>` to denote sequence types: the type of sequences with elements of type `T`. Sequences  represent ordered lists and are immutable; once created they cannot be altered.

#### Construction
Sequences of type `T` can be constructed using the notation `seq<T> { E_0, ..., E_n }`, where `E_i` is of type `T` for every `i`. For example, `seq<int> { 1, 2, 3 }` is the constant sequence of three consecutive elements: 1, 2, and 3. In PVL this sequence can be constructed by writing:

```java
seq<int> s = seq<int> { 1, 2, 3 };
```

Currently there is no alternative notation, like `[1,2,3]`, to construct sequences from elements, but this would be a nice enhancement. The notation `|s|` is used to obtain the length of a sequence `s`. In PVL one could for example verify:

```java
assert |s| == 3;
assert |seq<int> { 1, 2, 3, 4 }| == 4;
```


#### Concatenation
Two sequences `s1` and `s2` of the same type can be concatenated using the plus operator: `s1 + s2`. For example in PVL one could write:

```java
seq<int> s1 = seq<int> { 1, 2 };
seq<int> s2 = seq<int> { 3, 4 };
assert s1 + s2 == seq<int> { 1, 2, 3, 4 };
```

#### Concatenation