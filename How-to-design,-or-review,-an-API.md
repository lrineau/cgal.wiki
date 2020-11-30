<!--TOC-->

# Table of Contents
* [Functions](#functions)
  * [Inputs, outputs, and side-effects](#inputs-outputs-and-side-effects)
    * [Categories of parameters](#categories-of-parameters)
  * [Member functions](#member-functions)
  * [Pure functions](#pure-functions)
  * [Review of a function signature](#review-of-a-function-signature)
  * [Recommendations](#recommendations)

<!--TOC-->

I want to write my ideas I have about the review and the design of an API (_application programming interface_). The design of an API should tend to promote interfaces that are easy to review and to understand. That is not only important for people trying to understand or review your code, but also for yourself, when you will try to understand and maintain your own code, a few weeks or months after it was first written.

# Functions

A function takes inputs as parameters and returns a result.

Quoted from the [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#S-functions):
> It should be possible to name a function meaningfully, to specify the requirements of its argument, and clearly state the relationship between the arguments and the result.

## Inputs, outputs, and side-effects

During a review of code, we need to identify from the signature of the function what are the inputs, and the outputs. A function may also have side-effects, like modifying global variables or data members of an object.

### Categories of parameters

There are three categories of parameters:
- **input** parameters, that must be set by the caller of a function, and will be read by the body of the functions,
- **output** parameters, that maybe be left uninitialized, or empty, by the caller, and the body of the function set or fill them to pass back information to the caller, and
- **input/output** parameters, that will be read by the body of the function, and then set to pass back information to the caller.

In C++, [there are various ways to implement these categories](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rf-conventional) but mainly:
- input parameters are passed by value, or by reference to `const`,
- output and input/output parameters are passed by reference to non-`const`.

| :raised_hand: Notes
|:--
| In C++ output and input/output parameters are passed the same way. They cannot be distinguished without a documentation or a look at the implementation of the function. That is why input/output parameters should be avoided.
| Output parameters should also be avoided: [prefer return values](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rf-out).

## Member functions

Member functions of a class implicitly take `*this` as the implicit object argument. In `const`-qualified member functions, `*this` is `const` as well, meaning that `*this` is an input of the function. In non-`const` member functions, `*this` is an input/output.

Exception: member functions prefixed with `static` are _static member functions_. They do not have the implicit object argument.


## Pure functions

A function without output parameter and no side-effects is named a "pure function". Pure functions [should be preferred](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rf-pure) because they _are easier to reason about_.

## Review of a function signature

While reading the code, the return type and the type of the arguments of functions or member functions should be sufficient to understand what are the inputs and outputs of a function. That means functions with side-effects should be limited to non-`const` member functions with clear and documented semantic.

## Recommendations

- By default, [make member functions `const`](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rconst-fct).
- Qualify member functions with `static` if they do not read or modify the object when possible.
- Avoid side-effects: it should be limited to non-`const` member functions with a clear and documented semantic.
- Avoid input/output parameters, so that the reader of the code can assume any reference to non-`const` is an output parameters.
- Avoid output parameters, and prefer a return value.
