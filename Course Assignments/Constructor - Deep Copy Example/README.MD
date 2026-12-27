# Constructor - Deep Copy Example

## Overview

This program demonstrates how to implement a **deep-copying copy constructor** in C++. It defines a custom `MyString` class that manages a character array using dynamically allocated memory.

The class stores its string in a `char*` member. When a `MyString` object is copied, the copy constructor allocates a separate character array and copies the contents of the source string into it. This gives the new object its own memory rather than sharing the source object's character array.

The program creates three `MyString` objects using different constructors:

- `a` uses the default constructor and starts with an empty string.
- `b` uses the character-string constructor to store `"Hello"`.
- `c` uses the copy constructor to make a deep copy of `b`.

Each object is then displayed alongside the length of its string.

## Challenge Objectives

- Implement a class that manages a dynamically allocated C-style character string.
- Create a default constructor that initialises an empty string.
- Create a constructor that accepts a C-style string (`const char*`).
- Implement a copy constructor that performs a **deep copy** of another `MyString` object.
- Allocate enough memory for the copied characters, including the terminating null character.
- Use `std::strcpy` to copy the string contents into the newly allocated memory.
- Implement a destructor that releases the dynamically allocated character array.
- Provide member functions to retrieve the string, calculate its length and display its contents.
- Demonstrate object construction and copying in `main()`.

## Technologies Used

- **C++** – The programming language used to implement the example.
- **Classes and objects** – Encapsulation of the string data and its related operations in `MyString`.
- **Constructors** – Default, parameterised and copy constructors.
- **Dynamic memory allocation** – `new[]` allocates storage for each character array.
- **Destructors** – `delete[]` releases the memory allocated for the string.
- **C-style strings** – Null-terminated character arrays managed through a `char*`.
- **C++ Standard Library** – `<iostream>` for console output and `<cstring>` for `std::strlen` and `std::strcpy`.
- **Header files** – `MyString.hpp` declares the class interface, while `MyString.cpp` contains its member-function definitions.

## Project Structure

```text
Constructor - Deep Copy Example/
└── src/
    ├── main.cpp
    ├── MyString.hpp
    └── MyString.cpp
```

## Example Output

Running the program produces output similar to the following:

```text
Copy Constructors - Deep Copy Example

: 0
Hello: 5
Hello: 5
```

The first object contains an empty string with a length of `0`. The second object contains `"Hello"`, and the third object contains its own copied string, also with a length of `5`.

## Learning Outcomes

This exercise demonstrates several important C++ concepts:

- **Copy constructors** – How a copy constructor is declared and implemented to initialise an object from another object of the same class.
- **Deep copying** – How to duplicate dynamically allocated data so that the source and destination objects have separate memory allocations.
- **Dynamic memory management** – How to allocate memory with `new[]` and release it with `delete[]`.
- **Object lifetime** – How constructors initialise objects and how the destructor releases resources when objects are destroyed.
- **C-style string handling** – How to use `std::strlen` to determine string length and `std::strcpy` to copy null-terminated character arrays.
- **Resource ownership** – Why a class that owns dynamically allocated memory needs to manage that resource carefully.

## Reflection

This example illustrates why a copy constructor must do more than copy a pointer when a class manages dynamically allocated memory.

A shallow copy would copy only the address held by `str`. Both objects would then refer to the same character array, rather than owning independent copies. This can lead to problems when one object is changed or when the objects are destroyed, including invalid memory access or attempting to release the same allocation more than once.

The `MyString` copy constructor avoids this by calculating the source string's length, allocating a new character array of the required size, and copying the characters into that allocation. The destructor then releases the memory owned by each object.

The exercise reinforces the relationship between copy construction, dynamic memory allocation and object lifetime in C++. It also provides a practical introduction to resource management in classes.

## Building and Running

From the project directory, compile the source files with a C++ compiler:

```bash
g++ -std=c++11 -Wall -Wextra -pedantic src/main.cpp src/MyString.cpp -o deep_copy_example
```

Run the resulting executable:

```bash
./deep_copy_example
```



## Course

Beginning C++ Programming - From Beginner to Beyond
https://www.udemy.com/course/beginning-c-plus-plus-programming



## Additional Information

This Readme file was generated using OpenAI ChatGPT 6.
