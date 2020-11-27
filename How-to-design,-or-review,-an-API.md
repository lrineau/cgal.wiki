I want to write thoughts or ideas I have about the review or the design of an API.

# Functions

A function takes inputs as parameters and returns a result.

Quoted from the [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#S-functions):
> It should be possible to name a function meaningfully, to specify the requirements of its argument, and clearly state the relationship between the arguments and the result.

In addition to that, I add that we should clearly see from the signature of the function what are the inputs, and the outputs. A function may also have side-effects (like modifying global variables or data members of an object). A function without output parameter and no side-effects is named a "pure function". Pure functions [should be preferred](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rf-pure) because they _are easier to reason about_.

## Categories of parameters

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

Member functions of a class implicitly take `*this` as the implicit object argument. In `const`-qualified member functions, `*this` is `const` as well, meaning that `*this` is an output of the function. In non-`const` member functions, `*this` is an input/output.

Exception: member functions prefixed with `static` are _static member functions_. They do not have the implicit object argument.

## Review of a function signature

While reading the code, the return type and the type of the arguments of functions or member functions should be sufficient to understand what are the inputs and outputs of a function. That means functions with side-effects should be limited to non-`const` member functions with clear semantic.

## Recommendations

- By default, [make member functions `const`](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rconst-fct).
- Qualify member functions with `static` if they do not read or modify the object.
- Avoid side-effects: it should be limited to non-`const` member functions with a clear semantic.
- Avoid input/output parameter, so that the reader of the code can assume that non-`const` parameters are output parameters.
- Avoid output parameters, and prefer a return value.
