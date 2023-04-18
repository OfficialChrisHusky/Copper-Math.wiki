# Overview
Here you can find a short overview of the Copper Math library

## What is Copper Math
Copper Math is a math library, inspired by glm, written in C++. The plan for this Math library is to wrap everything regarding math (Vectors, Trigonometry, etc) into a singular library and namespace. It is no case supposed to be the best math library, it is just an experiment mostly designed for the Copper Engine. The reason why you should use Copper Math over glm or other math libraries is, None, it depends on your personal preference. Copper Math is in a lot of cases very similar to other math libraries, or in some cases (trigonometry, random number generation, etc) just a wrapper over the standard library. The only reason why you should use Copper math is if you are like me (Chris Husky) and like this sort of syntax, that other math libraries don't have.

## How Copper Math works
### Header Only
Copper Math is, as of writing this page, a header only library. Which means you do not have to compile and link anything, you only need to include all of the headers in your project. This might change in the future though.

### Single Namespace
The entire library is in a single namespace called `CMath`. This includes all of the functions, structs, and variables.

### Single Include
If you want to use the entire library and not just a specific part of it, you have to include the `CMath.h` header. This header includes all of the other headers (so you don't have to include 20 files just for it to work) and Can potentially hold some general stuff related to the entire Library. However, if you want to use just a singular part of the library (e.g. just the Random number Generation) you should only include the necessary headers (e.g. `Random.h`)