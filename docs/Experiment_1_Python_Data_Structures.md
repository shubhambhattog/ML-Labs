# Experiment 1: Python Data Structures

**Date:** October 5, 2025

---

## 1. AIM

To implement and demonstrate different Python data structures including lists, tuples, sets, dictionaries, and collections module in Jupyter Notebook.

---

## 2. SOFTWARE REQUIREMENTS

### Hardware Requirements:
- Processor: Intel Core i3 or higher
- RAM: 4 GB or more
- Storage: 500 MB free space

### Software Requirements:
- **Operating System:** Windows 10/11, macOS, or Linux
- **Python:** Version 3.8 or higher
- **Jupyter Notebook:** Version 6.0 or higher
- **IDE:** VS Code, Anaconda Navigator, or Google Colab

### Python Libraries:
- `pandas` - For displaying comparison tables
- Built-in Python modules (no additional installation required for core data structures)

---

## 3. THEORY

### 3.1 Introduction to Data Structures

Data structures are fundamental concepts in computer science that allow us to organize, store, and manage data efficiently. Python provides several built-in data structures that are both powerful and easy to use. Understanding these structures is crucial for writing efficient and maintainable code.

### 3.2 Python Data Structures

#### **3.2.1 Lists**

Lists are ordered, mutable collections that can store elements of different data types. They are one of the most versatile data structures in Python.

**Key Characteristics:**
- Ordered: Elements maintain their insertion order
- Mutable: Can be modified after creation
- Allows duplicates: Same value can appear multiple times
- Dynamic size: Can grow or shrink as needed

**Common Operations:**
- Indexing and slicing to access elements
- Append, insert, extend for adding elements
- Remove, pop, clear for deleting elements
- Sort, reverse for reordering
- List comprehensions for efficient creation

**Use Cases:** Storing sequences of data, maintaining ordered collections, implementing stacks and queues.

#### **3.2.2 Tuples**

Tuples are ordered, immutable collections similar to lists but cannot be modified after creation.

**Key Characteristics:**
- Ordered: Elements maintain their position
- Immutable: Cannot be changed after creation
- Allows duplicates: Can contain repeated values
- Faster than lists: Due to immutability
- Hashable: Can be used as dictionary keys

**Common Operations:**
- Indexing and slicing
- Count and index methods
- Tuple unpacking for multiple assignments
- Concatenation and repetition

**Use Cases:** Storing fixed collections, returning multiple values from functions, dictionary keys, data integrity.

#### **3.2.3 Sets**

Sets are unordered collections of unique elements that support mathematical set operations.

**Key Characteristics:**
- Unordered: No index-based access
- Unique elements: Automatically removes duplicates
- Mutable: Can add or remove elements
- Fast membership testing: O(1) complexity

**Common Operations:**
- Union, intersection, difference operations
- Add and remove elements
- Subset and superset testing
- Symmetric difference

**Use Cases:** Removing duplicates, membership testing, mathematical set operations, unique value tracking.

#### **3.2.4 Dictionaries**

Dictionaries are unordered collections of key-value pairs that provide fast lookup based on keys.

**Key Characteristics:**
- Key-value pairs: Each element has a key and associated value
- Unordered: No guaranteed order (before Python 3.7)
- Mutable: Can modify, add, or remove pairs
- Unique keys: Keys must be unique and hashable
- Fast access: O(1) average case complexity

**Common Operations:**
- Get, set, update values
- Keys, values, items methods
- Dictionary comprehensions
- Merge and update operations

**Use Cases:** Storing related data, caching, counting occurrences, configuration settings, JSON-like data.

#### **3.2.5 Collections Module**

The collections module provides specialized container datatypes as alternatives to built-in containers.

**Key Types:**

**Counter:** 
- Subclass of dict for counting hashable objects
- Keeps track of element frequencies
- Supports arithmetic operations

**defaultdict:** 
- Dict subclass with default values
- Avoids KeyError exceptions
- Useful for grouping and counting

**deque (Double-ended queue):**
- Optimized for fast appends and pops from both ends
- Thread-safe, memory efficient
- Better than lists for queue operations

**namedtuple:**
- Creates tuple subclasses with named fields
- More readable than regular tuples
- Immutable like tuples

**Use Cases:** Frequency counting, graph algorithms, queue implementations, readable data structures.

### 3.3 Choosing the Right Data Structure

**Performance Considerations:**
- **Lists:** Best for ordered data with frequent modifications
- **Tuples:** Best for immutable data and performance
- **Sets:** Best for unique elements and fast lookup
- **Dictionaries:** Best for key-value associations and fast retrieval

**Memory Considerations:**
- Tuples use less memory than lists
- Sets use more memory due to hash tables
- Dictionaries have overhead for key storage

### 3.4 Time Complexity

| Operation | List | Tuple | Set | Dict |
|-----------|------|-------|-----|------|
| Access | O(1) | O(1) | N/A | O(1) |
| Search | O(n) | O(n) | O(1) | O(1) |
| Insert | O(n) | N/A | O(1) | O(1) |
| Delete | O(n) | N/A | O(1) | O(1) |

---

## 4. CONCLUSION

This experiment successfully demonstrated the implementation and usage of various Python data structures. We explored:

1. **Lists** - Versatile, mutable sequences suitable for most general-purpose use cases
2. **Tuples** - Immutable sequences providing data integrity and performance benefits
3. **Sets** - Unordered collections for unique elements and fast membership testing
4. **Dictionaries** - Key-value pairs for efficient data retrieval and storage
5. **Collections Module** - Specialized containers for advanced use cases

### Key Learnings:

- Each data structure has specific strengths and use cases
- Choosing the right data structure significantly impacts performance
- Immutability (tuples) provides safety but sacrifices flexibility
- Sets are ideal for mathematical operations and removing duplicates
- Dictionaries excel at fast lookups and representing structured data
- The collections module extends functionality for specialized needs

### Practical Applications:

- Data processing and transformation
- Algorithm implementation
- Database operations
- Configuration management
- Caching and memoization
- Graph and tree structures

Understanding these fundamental data structures is essential for writing efficient, maintainable, and pythonic code. The choice of data structure can significantly impact both the performance and readability of the program.

---

**Signature:**

Student Name: ___________________

Roll No: ___________________

Date: ___________________

Faculty Signature: ___________________
