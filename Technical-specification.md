
***

# Plan
## 1. Purpose
## 2. Definitions, acronyms and abbreviations
## 3. References
## 4. Overview


***

# INTRODUCTION
###  Purpose

The goal was to create the most complete cryptographic library with implementation in the Java language, to improve existing encryption algorithms in Java, to speed up their performance by introducing new tools of the latest editions of the programming language.

To achieve this goal you need:

• Analyze existing crypto algorithms.

• Select the most optimal of them from the point of view of cryptostability and relevance at the present time.

• If possible, improve algorithms to increase performance in encryption / decryption modes.

• Implement the selected cryptographic algorithms in the programming language, collecting everything in a single library.

• Create detailed documentation.

• Make the interface of the written library interact with different input data

# Definitions, acronyms and abbreviations

**Information protection** is a complex of technical, organizational and legal measures aimed at ensuring the integrity of information, ensuring the ability to transfer information, the realization of the right to access to information and many other purposes.

**Coding** - transfer from one alphabet to another in order to ensure convenient transfer, storage or processing of information. Coding does not change the message, does not make it difficult to read, on the contrary it facilitates the processing of the message (translation of the message from the Russian text into the Morse code or the telegraph code).

**Encryption** - preparation of a message in such a way that the intermediate illegal participant could not read it.

**Clear text** is the text before the conversion.

**Ciphertext** - text after encryption.

**Shiftrogram** is an encrypted text suitable for transmission over a communication channel.

**The encryption function** is a function that converts open text into encrypted text.

**The encryption key** is an optional function argument (using different keys we get different ciphertext at the output).
The decryption key is the key that the legitimate user should use, in order to recover the text.

**A ring** is a set with two binary operations: addition and multiplication.

**A field** is a commutative additive ring with identity.

**A finite field or a _Galois field_** is a field with a finite number of elements.

**The generator of the multiplicative group** is an element, which, in all its aspects, can be used to obtain all elements of the group.

**Classical cryptography (with a secret key)** is a symmetric cryptosystem in which we encrypt and decrypt with one key (𝑍1 = 𝑍2). Or if it's easy to get one from the other.

**Public key cryptography (on public keys)**: An asymmetric cryptosystem is a cryptosystem in which the encryption and decryption key is linked to each other by complex mathematical operations

**A random number generator** is an algorithm (or a physical process) that reproduces random numbers. Currently, for cryptography purposes, there is as yet no cheap, fast and high-quality generator. Therefore, it is necessary to use so-called **pseudorandom generators (pseudo-random sequence generators)**. They differ from the random sequence generator in that they are an algorithm, that is, you can write the mathematical law of obtaining the next random number based on the previous random number and some state of the computer complex.

**Examples of algorithms for generating pseudo-simple numbers:**

• _Eratosthenes sieve_

_• Fermat Algorithm_

_• Miller's Algorithm_

_• The Miller-Rabin algorithm_

_• AKS test_

**Hashing** - converting an array of input data of arbitrary length into an (output) bit string of fixed length, performed by a certain algorithm. The function that implements the algorithm and performs the conversion is called a "hash function" or "fold function". The input data are called the input array, the "key" or the "message". The conversion result (output data) is called a "hash", "hash code", "hash sum", and "message summary".

**A hash table** is a data structure that implements the interface of an associative array, namely, it allows you to store pairs (key, value) and perform three operations: the addition of a new pair operation, the search operation, and the key deletion operation.

**Electronic signature** - the props of the electronic document obtained as a result of cryptographic information conversion using a private signature key and allowing to verify the absence of distortion of information in the electronic document from the moment of signature formation (integrity), the signature holder's ownership of the signature key certificate (authorship), and in case of successful verification to confirm the fact of signing an electronic document (non-repudiation).

**Cryptographic system with public key (a kind of asymmetric encryption, asymmetric cipher)** is an encryption and / or electronic signature (EP) system, in which the public key is transmitted over an open (i.e., unprotected, viewable) channel and is used for checking the EEP and for encryption message. To generate the EP and to decode the message, the private key [1] is used. (Examples: The Diffie-Hellman Algorithm, RSA Algorithm)

**The Elgamal scheme** is a public key cryptosystem based on the difficulty of calculating discrete logarithms in a finite field. The cryptosystem includes an encryption algorithm and a digital signature algorithm. The El-Gamal scheme underlies the former standards of electronic digital signatures in the USA (DSA) and Russia (GOST R 34.10-94).

# References
**Specification of software requirements IEEE STD 830-1998:**

[http://standards.ieee.org/findstds/standard/830-1998.html](http://standards.ieee.org/findstds/standard/830-1998.html)

**Examples of implemented crypto libraries:**

[https://github.com/apache/shiro](https://github.com/apache/shiro)

[https://github.com/openssl/openssl](https://github.com/openssl/openssl)

## Project participants:

**Kanzeparov Ruslan** _(implementation of the code)_ - [https://github.com/kanzeparov](https://github.com/kanzeparov)

**Khvostyuk Sergey** _(implementation of the code)_ - [https://github.com/Kamitonishe](https://github.com/Kamitonishe)

**Berenkov Nikita** _(unit tests and validation algorithms, performance testing)_ - [https://github.com/Nikita19960809](https://github.com/Nikita19960809)

**Pushilin Vadim** _(documentation, performance testing)_ - [https://github.com/vadpush](https://github.com/vadpush)

## Link to the project repository

[https://github.com/kanzeparov/CyberSecurity](https://github.com/kanzeparov/CyberSecurity)

# Overview

Our library will implement the following algorithms:

_1) Deffie-Hellman_

_2) ElGamal_

_3) GOST (Grasshopper) Р 34.12 - 2015_

_4) PKCS 15_

The following libraries will be used in the project:

`• java.util.crypto`

`• java.util.security`

`• apache.shiro (github.com/apache/shiro)`


The main interface will be the implementation of classes that are inherited from the `DefaultBlockCipherService` with the `CipherService` implementation.

# **Detailed requirements**

_**Requirements for external interfaces**_

## • User interfaces

![Image 1](https://cdn1.savepice.ru/uploads/2017/11/25/db9594ccfcaa502b372a8b902649fe14-full.jpg)

## • Hardware Interfaces

![Image 2](https://cdn1.savepice.ru/uploads/2017/11/25/578650df760a61b6aff53e1f40eba635-full.jpg)

![Image 3](https://cdn1.savepice.ru/uploads/2017/11/25/0a027f02d29e4789274ac53e64e0fbc5-full.jpg)