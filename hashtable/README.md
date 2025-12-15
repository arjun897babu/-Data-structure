# Hash Table Implementation

This directory contains multiple implementations of Hash Tables, a fundamental data structure that maps keys to values. The implementations demonstrate different collision resolution techniques and optimization strategies.

## Overview

A **Hash Table** (or Hash Map) is a data structure that implements an associative array—a structure that maps keys to values using a **hash function** to compute an index into an array of buckets or slots.

### Key Concepts

- **Hash Function**: Converts a key into an array index
- **Collision**: Occurs when two keys hash to the same index
- **Load Factor**: Ratio of entries to bucket size (used to determine when to resize)
- **Collision Resolution**: Techniques to handle collisions:
  - Linear Probing (Open Addressing)
  - Separate Chaining

---

## Module Descriptions

### 1. **basic.js** - Simple Hash Table Implementation

A straightforward implementation of a Hash Table using simple hash collision handling.

**Features:**
- Basic hash function using character code summation
- Direct value storage (overwrites on collision)
- Core operations: `insert()`, `get()`, `delete()`

**Hash Function:**
```javascript
hashKey(key) {
  let total = 0;
  for (let char of key) {
    total += char.charCodeAt(0);
  }
  return total % this.size;
}
```

**Methods:**
- `insert(key, value)`: Store a key-value pair
- `get(key)`: Retrieve value by key
- `delete(key)`: Remove a key-value pair

**Use Case:** Educational purposes, understanding basic hash table fundamentals

**Time Complexity:**
- Average: O(1)
- Worst case: O(1) (overwrites on collision)

---

### 2. **seperate-chaining-array.js** - Hash Table with Array-based Chaining

Uses arrays to handle collisions by chaining key-value pairs at each index.

**Features:**
- Separate chaining collision resolution using arrays
- Each bucket stores an array of [key, value] pairs
- Update existing keys instead of creating duplicates

**Collision Handling:**
When a collision occurs, store multiple [key, value] pairs as an array in the same bucket.

**Methods:**
- `insert(key, value)`: Add or update a key-value pair
- `get(key)`: Retrieve value by key (incomplete in source)
- `delete(key)`: Remove a key-value pair (incomplete in source)

**Data Structure:**
```javascript
bucket: [
  null,
  [["key1", "value1"]],
  null,
  [["key2", "value2"], ["key3", "value3"]], // Chained pairs
  ...
]
```

**Use Case:** Handling collisions elegantly with simple data structures

**Time Complexity:**
- Average: O(1 + α) where α is load factor
- Worst case: O(n)

---

### 3. **seperate-chaining-linkedlist.js** - Hash Table with Linked List Chaining

Implements hash collision resolution using linked lists for better memory efficiency.

**Features:**
- Separate chaining using linked lists
- Node-based structure for collision chains
- Full implementation with `insert()`, `get()`, and `delete()`
- Handles key updates efficiently

**Node Structure:**
```javascript
class Node {
  constructor(key, value) {
    this.key = key;
    this.value = value;
    this.next = null; // Pointer to next node
  }
}
```

**Methods:**
- `insert(key, value)`: Add or update a key-value pair
  - Creates new linked list if bucket is empty
  - Updates value if key already exists
  - Appends new node at end of chain
  
- `get(key)`: Retrieve value by traversing the linked list
  - Returns null if key not found
  
- `delete(key)`: Remove a key-value pair
  - Handles deletion of head node
  - Removes node by updating pointers

**Advantages Over Array Chaining:**
- Better memory efficiency for sparse buckets
- More efficient deletion operations
- Cleaner pointer-based chain management

**Use Case:** Production-level hash table with good memory efficiency

**Time Complexity:**
- Average: O(1 + α) where α is load factor
- Worst case: O(n)

---

### 4. **hashTable-resizing.js** - Hash Table with Dynamic Resizing

Advanced implementation featuring automatic resizing when load factor exceeds a threshold.

**Features:**
- Linked list-based collision resolution
- Dynamic resizing (doubles size when load factor ≥ 0.7)
- Load factor tracking for automatic expansion
- Maintains element count for optimization

**Key Attributes:**
```javascript
this.loadFactor = 0.7;      // Threshold for resizing
this.elemCount = 0;         // Track number of elements
this.size = size;           // Current bucket count
this.bucket = new Array(size);
```

**Methods:**
- `insert(key, value)`: Add/update with automatic resizing
  - Updates load factor after insertion
  - Triggers `resize()` if threshold exceeded
  
- `getLoadFactor()`: Returns current load factor (elemCount / size)

- `resize()`: Doubles bucket size and rehashes all entries
  - Creates new bucket array
  - Rehashes all existing key-value pairs
  - Resets element count

**Advantages:**
- Maintains good time complexity by controlling load factor
- Automatic performance optimization
- Prevents hash table degradation

**Use Case:** Production systems requiring consistent performance

**Time Complexity:**
- Average: O(1) with amortized resizing
- Worst case: O(n) during resize operation

---
 

| Feature | basic.js | array.js | linkedlist.js | resizing.js |
|---------|----------|----------|---------------|-------------|
| Collision Handling | Overwrite | Array Chaining | Linked List | Linked List |
| insert() | O(1) | O(1+α) | O(1+α) | O(1) amortized |
| get() | O(1) | O(1+α) | O(1+α) | O(1) amortized |
| delete() | O(1) | O(1+α) | O(1+α) | O(1) amortized |
| Automatic Resizing | ❌ | ❌ | ❌ | ✅ |
| Memory Efficient | ⚠️ | ⚠️ | ✅ | ✅ |
| Production Ready | ❌ | ⚠️ | ✅ | ✅ |

---
 
