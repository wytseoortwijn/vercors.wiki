# Introduction

This document contains a brief introduction to static verification with the VerCors toolset, in the form of a tutorial. VerCors is a toolset that allows to reason about _data-race freedom_, _memory safety_ and _functional correctness_ of high-level parallel and concurrent languages, like Java, OpenCL and OpenMP. Moreover, VerCors is designed to be modular, in the sense than extensions to other input languages (like, for example, C#) with parallel and concurrent language constructs can be added without much difficulty. The aim for VerCors is therefore to allow reasoning over many different _general_ concurrency structures, including statically-scoped concurrency (e.g. GPU kernels) or dynamically-scoped concurrency (e.g. fork/join parallelism).

