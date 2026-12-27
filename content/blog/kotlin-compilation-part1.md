---
title: "Kotlin Compiler Internals: Understanding the Compilation Process (Part 1)"
date: 2026-12-23
summary: "First article in the series about Kotlin compilation"
---

Recently, during an interview, I was asked: *"Could you explain what coroutines look like in code compiled for iOS?"*
To be honest, I was caught off guard, even though I've worked extensively with KMP and explored this topic before.
That got me thinking: I decided to dive deeper into Kotlin's internals and write a series of short articles dedicated to Kotlin Multiplatform (KMP).

In this first part, we'll start with the basics and take a look at how the compilation process works under the hood.

# Compilation Stages

The Kotlin compilation process can be divided into two main stages: **Frontend** and **Backend**.

- **Frontend** is responsible for analyzing the source code and building an intermediate representation (IR).
- **Backend** processes the IR further and generates the target representation for a specific platform.

Let's take a closer look at each stage.


## 1. Frontend

At this stage, the compiler analyzes the source code and prepares it for further processing.

The main steps are:

### **1. Building FIR.**

First, the compiler analyzes the source code and builds FIR (Frontend Intermediate Representation).
This intermediate representation contains all the information required for semantic analysis, including reference resolution, type checking, and other code validity checks.
You can learn more about all FIR phases [here](https://github.com/JetBrains/kotlin/blob/master/docs/fir/fir-basics.md).

### **2. Converting FIR to IR.**
After the analysis is complete, FIR is converted into IR - a common intermediate representation used in the subsequent compilation stages.
This process also includes replacing expect declarations with their corresponding actual declarations using the [IRActualizer](https://github.com/JetBrains/kotlin/blob/master/docs/fir/k2_kmp.md#iractualizer).

### **3. IR transformations.**
At this stage, high-level language constructs are transformed into lower-level IR constructs that are easier for the backend to process.
For example, coroutines, lambdas, delegates, and other language constructs are transformed.
The set and order of these transformations depend on the target platform.
### **4. Artifact generation.**

Next, the compiler determines how to proceed based on the target platform.
- If the target platform is JVM, JVM-specific optimizations are performed, and the IR goes through the Backend stage. The result is a .jar file.
- If the target platform is not JVM, the IR is serialized, producing a .klib file (the format used to store IR).
After that, the second stage - Backend - begins.

## 2. Backend
At this stage, the IR is processed by the backend corresponding to the target platform.
The process consists of the following steps:

### **1. Retrieving IR.**
The .klib file generated in the previous stage is deserialized, restoring the IR that the platform-specific backend will work with.

### **2. Optimization and platform-specific code generation.**
The backend performs the necessary platform-specific transformations on the IR, applies optimizations, and generates the target representation.
Depending on the platform, the output is:

- **Kotlin/JVM:** JVM bytecode (.class files), which can be packaged into a JAR.
- **Kotlin/JS:** JavaScript.
- **Kotlin/Wasm:** WebAssembly.
- **Kotlin/Native:** Machine code generated using LLVM.
Thus, the overall compiler architecture allows Kotlin to use a shared intermediate representation (IR) and different backends for different platforms.
## What's Next?

In the next article, we'll take a deeper look at IR, explore the differences between IR, FIR, and AST, and see how high-level Kotlin constructs are transformed into lower-level representations.

## Useful Resources
Here are the resources I used when writing this article:
- **Custom Compiler Plugins:** [https://kotlinlang.org/docs/custom-compiler-plugins.html](https://kotlinlang.org/docs/custom-compiler-plugins.html)
- **Compiler's High-Level Structure:** [https://github.com/JetBrains/kotlin/blob/master/docs/compiler/structure.md](https://github.com/JetBrains/kotlin/blob/master/docs/compiler/structure.md)
- **Short FIR Overview:** [https://github.com/JetBrains/kotlin/blob/master/docs/fir/fir-basics.md](https://github.com/JetBrains/kotlin/blob/master/docs/fir/fir-basics.md)
- **Frontend IR (FIR):** [https://deepwiki.com/JetBrains/kotlin/2.2-fir-(frontend-ir)#purpose-and-scope](https://github.com/JetBrains/kotlin/blob/master/docs/fir/fir-basics.md)
- **Actualization & Actualizer:** [https://github.com/JetBrains/kotlin/blob/master/docs/fir/k2_kmp.md#actualization](https://github.com/JetBrains/kotlin/blob/master/docs/fir/fir-basics.md)