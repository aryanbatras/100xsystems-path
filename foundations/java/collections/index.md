---
title: "Java Collections Framework"
description: "Learn about Lists, Sets, Maps, and other collection interfaces for efficient data management"
subfolders: []
---

# Java Collections Framework

The Java Collections Framework provides a unified architecture for representing and manipulating collections, enabling them to be manipulated independently of implementation details.

## Collection Hierarchy

```
Collection Interface
├── List Interface (Ordered, allows duplicates)
├── Set Interface (Unique elements)
└── Queue Interface (FIFO processing)

Map Interface (Key-value pairs) - Separate hierarchy
```

## List Interface

### ArrayList
```java
List<String> names = new ArrayList<>();
names.add("Alice");
names.add("Bob");
names.add("Charlie");

// Access by index
String first = names.get(0);  // "Alice"

// Remove by index
names.remove(1);  // Removes "Bob"

// Size
int size = names.size();  // 2
```

**Characteristics:**
- Dynamic array implementation
- Fast random access (O(1))
- Slow insertion/deletion in middle (O(n))
- Allows null elements

### LinkedList
```java
List<Integer> numbers = new LinkedList<>();
numbers.add(10);
numbers.add(20);
numbers.addFirst(5);   // Add at beginning
numbers.addLast(30);   // Add at end

// Access first and last elements
int first = numbers.getFirst();  // 5
int last = numbers.getLast();    // 30
```

**Characteristics:**
- Doubly-linked list implementation
- Fast insertion/deletion (O(1))
- Slow random access (O(n))
- Implements both List and Deque interfaces

## Set Interface

### HashSet
```java
Set<String> uniqueNames = new HashSet<>();
uniqueNames.add("Alice");
uniqueNames.add("Bob");
uniqueNames.add("Alice");  // Duplicate ignored

// Check existence
boolean hasAlice = uniqueNames.contains("Alice");  // true

// Size
int size = uniqueNames.size();  // 2
```

**Characteristics:**
- Hash table implementation
- No ordering guarantee
- Fast operations (O(1) average)
- Allows one null element

### TreeSet
```java
Set<Integer> sortedNumbers = new TreeSet<>();
sortedNumbers.add(30);
sortedNumbers.add(10);
sortedNumbers.add(20);

// Automatically sorted
System.out.println(sortedNumbers);  // [10, 20, 30]

// Range operations
Integer higher = sortedNumbers.higher(20);  // 30
Integer lower = sortedNumbers.lower(20);    // 10
```

**Characteristics:**
- Red-black tree implementation
- Sorted natural ordering
- Slower operations (O(log n))
- No null elements

## Map Interface

### HashMap
```java
Map<String, Integer> ages = new HashMap<>();
ages.put("Alice", 25);
ages.put("Bob", 30);
ages.put("Charlie", 35);

// Access values
int aliceAge = ages.get("Alice");  // 25

// Check key existence
boolean hasBob = ages.containsKey("Bob");  // true

// Get all keys
Set<String> names = ages.keySet();
```

**Characteristics:**
- Hash table implementation
- No ordering guarantee
- Fast operations (O(1) average)
- Allows one null key and multiple null values

### TreeMap
```java
Map<String, Integer> sortedAges = new TreeMap<>();
sortedAges.put("Charlie", 35);
sortedAges.put("Alice", 25);
sortedAges.put("Bob", 30);

// Automatically sorted by key
System.out.println(sortedAges);  // {Alice=25, Bob=30, Charlie=35}

// Range operations
Map<String, Integer> subMap = sortedAges.headMap("Bob");  // {Alice=25}
```

**Characteristics:**
- Red-black tree implementation
- Sorted by keys
- Slower operations (O(log n))
- No null keys

## Queue Interface

### PriorityQueue
```java
Queue<Integer> priorityQueue = new PriorityQueue<>();
priorityQueue.add(30);
priorityQueue.add(10);
priorityQueue.add(20);

// Retrieves smallest element first
int smallest = priorityQueue.peek();  // 10
int removed = priorityQueue.poll();   // 10
```

### ArrayDeque (Stack replacement)
```java
Deque<Integer> stack = new ArrayDeque<>();
stack.push(10);   // Push to top
stack.push(20);
stack.push(30);

int top = stack.peek();  // 30
int popped = stack.pop(); // 30
```

## Iterating Collections

### For-each loop
```java
List<String> names = Arrays.asList("Alice", "Bob", "Charlie");
for (String name : names) {
    System.out.println(name);
}
```

### Iterator
```java
Iterator<String> iterator = names.iterator();
while (iterator.hasNext()) {
    String name = iterator.next();
    if (name.equals("Bob")) {
        iterator.remove();  // Safe removal
    }
}
```

### Java 8 Streams
```java
List<String> filtered = names.stream()
    .filter(name -> name.startsWith("A"))
    .collect(Collectors.toList());

List<Integer> lengths = names.stream()
    .map(String::length)
    .collect(Collectors.toList());
```

## Utility Methods

### Collections Class
```java
List<Integer> numbers = Arrays.asList(3, 1, 4, 1, 5);

// Sort
Collections.sort(numbers);

// Binary search (requires sorted list)
int index = Collections.binarySearch(numbers, 4);

// Shuffle
Collections.shuffle(numbers);

// Unmodifiable view
List<Integer> unmodifiable = Collections.unmodifiableList(numbers);

// Synchronized view
List<Integer> synchronized = Collections.synchronizedList(numbers);
```

## Choosing the Right Collection

| Use Case | Recommended Collection |
|----------|----------------------|
| Fast random access | ArrayList |
| Frequent insertion/deletion | LinkedList |
| Unique elements | HashSet |
| Sorted unique elements | TreeSet |
| Key-value mapping | HashMap |
| Sorted key-value mapping | TreeMap |
| Priority processing | PriorityQueue |
| Stack operations | ArrayDeque |

## Performance Considerations

### Time Complexity Summary
| Operation | ArrayList | LinkedList | HashSet | HashMap |
|-----------|-----------|------------|---------|---------|
| Add (end) | O(1)* | O(1) | O(1) | O(1) |
| Add (middle) | O(n) | O(1) | N/A | N/A |
| Remove (end) | O(1) | O(1) | O(1) | O(1) |
| Remove (middle) | O(n) | O(1) | O(1) | O(1) |
| Get by index | O(1) | O(n) | N/A | N/A |
| Contains | O(n) | O(n) | O(1) | O(1) |

*Amortized O(1) for ArrayList

## Best Practices

1. **Program to interfaces**: Use List, Set, Map as variable types
2. **Choose appropriate implementation**: Based on performance needs
3. **Initialize with proper capacity**: To avoid resizing
4. **Use generics**: For type safety
5. **Consider immutable collections**: For thread safety
6. **Use streams**: For functional-style operations
7. **Be aware of concurrency**: Use concurrent collections in multi-threaded code

The Collections Framework is essential for effective Java programming, providing powerful tools for data manipulation and storage.
