# Character Randomiser - Secret Message – C++ Programming Challenge

## Overview

**Character Randomiser – Secret Message** is a C++ program that demonstrates a simple character-substitution encryption technique. It takes a message entered by the user and generates an encrypted version using a randomly shuffled character mapping.

The program creates a character set consisting of all 26 uppercase and 26 lowercase letters (A–Z and a–z). These characters are then randomly rearranged to produce a substitution key, with each original character mapped to a corresponding character in the shuffled sequence.

Using this mapping, the program:
- **Generates a random character mapping** to serve as the encryption key.
- **Encrypts the user's message** by substituting each recognised alphabetical character with its corresponding randomly mapped character.
- **Preserves non-alphabetical characters**, leaving spaces, punctuation and other unsupported characters unchanged.
- **Decrypts the encrypted message** by reversing the character mapping, demonstrating that the original message can be recovered.

The program provides a practical introduction to C++ concepts, including strings, vectors, iteration, character encoding, random number generation and basic substitution ciphers.

*Note: This is an educational programming exercise rather than a secure encryption solution. The randomly generated substitution key is not retained between program executions, so encrypted messages cannot be reliably decrypted in a separate session.*



## Challenge Objectives

The primary objectives of this programming challenge were to:

- **User Input:** Accept a secret message from the user using standard input.
- **Character Encoding:** Explore ASCII character encoding and use character-to-integer conversions to establish a range of supported alphabetical characters.
- **Data Structures:** Implement a two-dimensional `std::vector` to store the original and randomised character sequences.
- **Random Number Generation:** Generate a random sequence of characters to create a unique substitution mapping.
- **Character Mapping:** Establish a correspondence between the original alphabetical sequence and its randomly shuffled equivalent, ensuring that each character is mapped only once.
- **Message Encryption:** Iterate through the user's input and substitute recognised alphabetical characters using the generated mapping.
- **Character Preservation:** Retain spaces, punctuation and other unsupported characters without modification.
- **Message Decryption:** Reverse the substitution process to reconstruct the original message from its encrypted counterpart.
- **Data Iteration:** Apply loops, conditional statements and vector indexing to manipulate and compare character sequences.
- **Output Verification:** Display the original message, generated character mapping, encrypted message and decrypted message to demonstrate the functionality of the program.

The overall objective was to develop a practical understanding of C++ strings, vectors, character manipulation, random number generation and fundamental encryption techniques.



## Example Output

The following is an example of the program running. As the character substitution mapping is randomly generated, the encrypted output will vary each time the program executes.

Please enter a secret message: Hello, World!


Here is the alphabet and key mapping
ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz
UIepWGhQaVwPqFDlCtsXOdomAMjZJLbNzTHxrifKkSnvYyugcBRE

You entered: Hello, World!
Encrypted message: Qbiik, okviL!
Decrypted message: Hello, World!



## Technologies Used

- **C++:** Core programming language used to develop the application.
- **Standard Template Library (STL):** Utilised standard library components for data handling and manipulation.
  - `iostream` – Console input and output.
  - `string` – Storage and manipulation of user input and messages.
  - `vector` – Storage of the original and randomised character sequences.
  - `cstdlib` – Random number generation using `rand()` and `srand()`.
  - `ctime` – Generation of a time-based random seed.
- **ASCII Character Encoding:** Used to establish and manipulate the alphabetical character range through integer character representations.
- **Random Number Generation:** Used to generate a randomised character substitution mapping for message encryption.



## Learning Outcomes

Through completing this programming challenge, I developed and strengthened my understanding of the following C++ concepts:

- **String Manipulation:** Gained experience working with `std::string` to capture, process and manipulate user input.
- **STL Containers:** Improved my understanding of `std::vector`, including the use of nested vectors to organise and manage character sequences.
- **Character Encoding:** Developed an understanding of ASCII character encoding and how characters can be represented and manipulated using their corresponding integer values.
- **Random Number Generation:** Gained practical experience using `rand()`, `srand()` and `time()` to generate randomised character sequences.
- **Iteration and Conditional Logic:** Strengthened my ability to use loops and conditional statements to search, compare and process data.
- **Character Mapping:** Learned how to establish and reverse a character-substitution mapping using corresponding vector indices.
- **Basic Encryption Techniques:** Developed a practical understanding of substitution ciphers and the fundamental principles of message encryption and decryption.
- **Problem Solving:** Applied logical thinking to ensure that each character was mapped uniquely and that the original message could be successfully reconstructed.
- **Code Organisation:** Practised breaking down a programming problem into smaller, logical stages, using comments to document implementation details.

This challenge provided an opportunity to apply fundamental C++ programming concepts to a practical problem, reinforcing my understanding of data structures, algorithms and character manipulation.



## Reflection

This project provided a valuable opportunity to apply fundamental C++ programming concepts to a practical problem. Developing a character-substitution encryption and decryption mechanism helped reinforce my understanding of strings, nested vectors, character manipulation, ASCII encoding and random number generation.

One of the more interesting aspects of the challenge was generating a randomised character mapping while ensuring that every alphabetical character was assigned a unique substitute. This required careful consideration of vector indexing, iteration and conditional logic to prevent duplicate character assignments.

Implementing the decryption functionality was particularly useful in understanding how a substitution cipher can be reversed using the same mapping. It also provided a straightforward way to verify that the encryption process was functioning as intended.

Overall, this challenge strengthened my understanding of how fundamental C++ concepts can be combined to solve a practical programming problem.

Although this is a relatively simple encryption exercise and is not intended for secure communication, it provided a useful foundation for exploring more advanced encryption techniques and modern C++ programming practices.



## Course

Beginning C++ Programming - From Beginner to Beyond
https://www.udemy.com/course/beginning-c-plus-plus-programming



## Additional Information

This Readme file was generated using OpenAI ChatGPT 6.
