Description

A simple algorithm that reads a sentence character by character, ending with a dot (.), and calculates:

The total number of characters in the sentence
The number of words in the sentence
The number of vowels in the sentence


Problem Statement

Read a sentence ending with a period . and determine:

- The length of the sentence
- The number of words
- The number of vowels in the sentence


Algorithm Approach

The sentence is processed one character at a time
A loop runs until the dot(.) character is encountered
Three counters are used:
length counts all characters
words counts words using a flag
vowels counts vowel letters

A boolean flag inWord is used to detect word boundaries.