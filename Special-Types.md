## Sequences

VerCors uses `seq<T>` to denote the type of sequences with elements of type `T`. 

#### Sequence construction
Sequences of type `T` can be constructed using the syntax `seq<T> { E_0, ..., E_n }`, where `E_i` is of type `T` for every `i`. For example, `seq<int> { 1, 2, 3 }` is the constant sequence of three consecutive elements: 1, 2, and 3. To construct this sequence one could for example write:

```java
seq<int> s = seq<int> { 1, 2, 3 };
```

#### Sequence concatenation
Two sequences `s1` and `s2` of the same type can be concatenated using the plus operator: `s1 + s2`. For example in PVL one could write:

```java
seq<int> s1 = seq<int> { 1, 2 };
seq<int> s2 = seq<int> { 3, 4 };
assert s1 + s2 == seq<int> { 1, 2, 3, 4 };
```