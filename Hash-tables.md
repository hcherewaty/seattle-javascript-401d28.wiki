# Hash Table Basics

## How do we talk about hash tables and why are they used?

**Terminology:**
* Hash:  the result of an algorithm that takes a string and converts it into a value.  This value is sometimes used for security purposes, however, in regards to a hash table, it's used to find the index of an array.
* Buckets:  contains each index of the array of a hash table.  A bucket is the the indicie of the array which may contain multiple key/value pairs in the case of a collision.
* Collision:  when more than one key gets hashed to the same location within a hash table.

**Use cases **
* To hold unique values
* Dictionary
* Library

## So what are they?
Hash tables are a data structure that makes use of key/value pairs, therefore, every bucket has a key and a value.  The purpose behind this is so that a value can be retrieved from the table using it's key.  The key is first encoded, or hashed, which creates a map to the value at a specific location within the table.  This ease of lookup, give hash tables an O(1) time complexity.

## Internal methods
* ` Add() ` - For adding a key/value pair.
* ` Find() ` - accepts a key, gets the hash, and finds the location specified.
* ` Contains() ` - accepts a key and returns a bool of whether that key exists within the hash table.
* ` GetHash() ` - accepts a key as a string, runs the hash, returns the idnex of the array where the key/value pair should be placed.

