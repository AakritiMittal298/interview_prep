# Java Revision Notes — Backend / SDE-2

> Based on the Java topics we studied and the interview/mock questions we discussed. Java first pass is complete; use the weak-area checklist for revision.

## 1. OOP fundamentals

### Encapsulation
Keep an object's state private and expose controlled operations through methods. This protects invariants and prevents arbitrary callers from putting an object into an invalid state.

\`\`\`java
class BankAccount {
    private double balance;

    public void deposit(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("Amount must be positive");
        }
        balance += amount;
    }

    public double getBalance() {
        return balance;
    }
}
\`\`\`

The important point is not merely writing getters and setters. The class should control how its state changes.

### Inheritance
A class can reuse and extend the behaviour of a parent class using \`extends\`. Use it for a genuine **is-a** relationship; do not use inheritance only to reuse a few methods.

### Polymorphism
A parent reference can point to a child object. An overridden instance method is selected at runtime according to the actual object.

\`\`\`java
class Payment {
    void pay() { System.out.println("Generic payment"); }
}
class CardPayment extends Payment {
    @Override
    void pay() { System.out.println("Card payment"); }
}

Payment payment = new CardPayment();
payment.pay(); // Card payment
\`\`\`

### Abstraction
Expose what an object does while hiding how it does it. Interfaces and abstract classes are common tools for defining an abstraction.

**Interview reminder:** Be ready to distinguish encapsulation (controlled access to state) from abstraction (exposing essential behaviour and hiding implementation details).

---

## 2. \`==\`, \`equals()\` and \`hashCode()\`

### \`==\` vs \`equals()\`
- For primitive values, \`==\` compares values.
- For object references, \`==\` checks whether both references point to the same object.
- \`equals()\` checks logical equality when the class implements that meaning. The default implementation inherited from \`Object\` behaves like reference equality.

### The equals/hashCode contract
1. If \`a.equals(b)\` is \`true\`, then \`a.hashCode() == b.hashCode()\` must also be true.
2. If two objects have the same hash code, they are **not necessarily equal**. Hash collisions are allowed.
3. If \`equals()\` is overridden, \`hashCode()\` must be overridden consistently.
4. Equality should be consistent while the fields used for equality remain unchanged.

Example: two Employee objects with the same employee ID are logically equal.

\`\`\`java
import java.util.Objects;

class Employee {
    private final int id;
    private final String name;

    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }

    @Override
    public boolean equals(Object other) {
        if (this == other) return true;
        if (!(other instanceof Employee)) return false;
        Employee employee = (Employee) other;
        return id == employee.id;
    }

    @Override
    public int hashCode() {
        return Objects.hash(id);
    }
}
\`\`\`

### What happens in HashMap lookup?
At a high level:
1. HashMap obtains the key's hash (with an internal spread step).
2. It uses the hash to identify a bucket.
3. It checks candidate entries in that bucket using the hash and key equality.
4. A matching key returns its value; otherwise lookup returns \`null\`.

If a class overrides \`equals()\` but not \`hashCode()\`, two logically equal instances can produce different hash codes. They can then be directed to different buckets, so a lookup using the second instance may fail to find the value inserted with the first.

**Correction to remember:** \`hashCode()\` is not a promise to return a memory address. The contract is about consistent hash values for equal objects, not exposing an object's address.

---

## 3. Collections and HashMap internals

### Collection choices
- \`List\`: ordered collection; duplicates are allowed.
- \`Set\`: models uniqueness; duplicate elements are not added.
- \`Queue\`: commonly used for processing elements in an order such as FIFO.
- \`Map\`: key-value pairs; keys are unique.

### HashMap at a glance
- Stores entries in a bucket array.
- Uses the key's hash to choose a bucket.
- Collisions are handled within a bucket. In modern Java implementations, a heavily-collided bucket can be converted from a linked structure into a balanced tree, subject to capacity conditions.
- Default load factor is 0.75; crossing the resize threshold causes the table to grow.
- It is not designed for unsynchronised concurrent writes by multiple threads.
- It permits one \`null\` key and \`null\` values.

**Interview flow:** explain hash calculation → bucket selection → collision handling → equality check → resize/treeification at a high level.

---

## 4. Java 8 Lambdas and Functional Interfaces

A lambda is a compact way to provide an implementation of a functional interface. A functional interface has exactly one abstract method (default and static methods do not count towards that single abstract method).

\`\`\`java
Runnable task = () -> System.out.println("Running");
\`\`\`

Core functional interfaces from \`java.util.function\`:

| Interface | Main method | Purpose |
|---|---|---|
| \`Predicate<T>\` | \`boolean test(T)\` | Test a condition |
| \`Function<T, R>\` | \`R apply(T)\` | Transform T into R |
| \`Consumer<T>\` | \`void accept(T)\` | Consume a value; no result |
| \`Supplier<T>\` | \`T get()\` | Supply a value; takes no argument |

Example:

\`\`\`java
Predicate<Integer> isEven = n -> n % 2 == 0;
Function<Integer, Integer> doubleIt = n -> n * 2;
Consumer<String> print = System.out::println;
Supplier<String> greeting = () -> "Hello";
\`\`\`

### Predicate vs Function
Both can return a boolean-like result in some use cases, but their intended contracts differ:
- \`Predicate<T>\` represents a test and returns primitive \`boolean\`; it provides operations such as \`and()\`, \`or()\` and \`negate()\`.
- \`Function<T, Boolean>\` is a general transformation from T to a Boolean object. It does not express the predicate-specific contract.

---

## 5. Stream API

A Stream pipeline describes operations on a data source. A stream does not store the data itself.

### Intermediate vs terminal operations
- Intermediate operations return another stream: \`filter\`, \`map\`, \`flatMap\`, \`sorted\`.
- Terminal operations produce a result or side effect: \`collect\`, \`forEach\`, \`count\`, \`findFirst\`, \`reduce\`.

**Lazy evaluation:** intermediate operations are not executed just because they are written. A terminal operation triggers traversal and execution.

### Common operations
- \`filter\`: keep elements matching a predicate.
- \`map\`: transform each element into one output element.
- \`flatMap\`: transform each element into a stream and flatten the resulting streams into one stream.
- \`sorted\`: sort elements, optionally using a comparator.
- \`collect\`: accumulate stream elements into a collection or another result container.

Example — \`map\` vs \`flatMap\`:

\`\`\`java
List<List<Integer>> nested = Arrays.asList(
    Arrays.asList(1, 2),
    Arrays.asList(3, 4)
);

List<List<Integer>> unchangedShape =
    nested.stream()
          .map(list -> list)
          .collect(Collectors.toList());

List<Integer> flattened =
    nested.stream()
          .flatMap(List::stream)
          .collect(Collectors.toList()); // [1, 2, 3, 4]

// Java 8 imports: java.util.Arrays; java.util.stream.Collectors
\`\`\`

Example — filter, sort, transform:

\`\`\`java
List<Integer> result = Arrays.asList(2, 8, 4, 1).stream()
    .filter(n -> n % 2 == 0)
    .sorted(Comparator.reverseOrder())
    .map(n -> n * 10)
    .collect(Collectors.toList());

// [80, 40, 20]
\`\`\`

Without the reverse comparator, natural integer ordering is ascending, so the result would be \`[20, 40, 80]\`.

### Element-by-element execution
For a sequential stream, the pipeline generally processes one element through the stages before moving to the next element. Do not assume that all elements are filtered first and only then all elements are mapped.

### Stream + Optional example
\`\`\`java
String name = Arrays.asList("Mohit", "Rahul", "Manoj", "Amit", "Raj")
    .stream()
    .filter(n -> n.startsWith("M"))
    .map(String::toUpperCase)
    .sorted()
    .findFirst()
    .orElse("NOT FOUND");

// MANOJ
\`\`\`

\`findFirst()\` returns an \`Optional\` because a stream may contain no matching element. This makes the possibility of no result explicit.

---

## 6. Optional

Use \`Optional<T>\` to represent a value that may be absent and to make that absence explicit in an API.

- \`Optional.of(value)\`: use when value must be non-null; passing null throws \`NullPointerException\`.
- \`Optional.ofNullable(value)\`: creates an empty Optional for null, otherwise a present Optional.
- \`orElse(value)\`: returns the value when present, otherwise the fallback.
- \`orElseGet(supplier)\`: obtains the fallback from a Supplier only when empty.

### \`orElse\` vs \`orElseGet\`
\`orElse\` evaluates its argument before the call, even when the Optional is present. \`orElseGet\` invokes the Supplier only when the Optional is empty.

\`\`\`java
String a = Optional.of("Spring")
    .orElse(getDefault()); // getDefault() is evaluated

String b = Optional.of("Spring")
    .orElseGet(() -> getDefault()); // supplier is not invoked
\`\`\`

Use \`orElseGet\` when fallback creation is expensive or has a side effect.

---

## 7. Method References

A method reference is a shorter form of a lambda when the lambda simply calls an existing method.

Examples:
\`\`\`java
names.forEach(System.out::println); // instance method on a particular object
names.stream().map(String::toUpperCase); // instance method on an arbitrary String
Supplier<List<String>> factory = ArrayList::new; // constructor reference
\`\`\`

Common forms:
- Static method: \`ClassName::staticMethod\`
- Instance method on a particular object: \`object::instanceMethod\`
- Instance method on an arbitrary object of a type: \`ClassName::instanceMethod\`
- Constructor: \`ClassName::new\`

---

## 8. Comparable vs Comparator

| Comparable | Comparator |
|---|---|
| Defines a class's natural/default ordering | Defines an external/custom ordering |
| Implemented by the class being compared | Implemented separately |
| Method: \`compareTo(T other)\` | Method: \`compare(T a, T b)\` |
| Usually one natural order | Many different ordering strategies |

Example:
\`\`\`java
class Employee implements Comparable<Employee> {
    private final int id;

    Employee(int id) { this.id = id; }

    @Override
    public int compareTo(Employee other) {
        return Integer.compare(this.id, other.id);
    }
}
\`\`\`

External strategies can be composed:

\`\`\`java
Comparator<Employee> bySalary =
    Comparator.comparing(Employee::getSalary);

Comparator<Employee> bySalaryThenName =
    Comparator.comparing(Employee::getSalary)
              .thenComparing(Employee::getName);
\`\`\`

**Why choose Comparator?** Use it when you need multiple sorting strategies (salary, name, age, etc.) without changing the class's natural ordering.

---

## 9. Generics, invariance and PECS

Generics provide compile-time type safety and reduce unsafe casts.

\`\`\`java
List<String> names = new ArrayList<>();
names.add("Mohit");
// names.add(10); // compile-time error
\`\`\`

### Raw List vs List<Object> vs List<String>
- Raw \`List\`: skips generic type checks; mixed values can be inserted, and an unsafe cast may fail at runtime.
- \`List<Object>\`: explicitly allows different object types because every reference type is an Object.
- \`List<String>\`: accepts only Strings.

### Generics are invariant
A \`List<String>\` is **not** a subtype of \`List<Object>\`. If it were, someone could insert an Integer into a list that is supposed to contain only Strings.

\`\`\`java
List<String> strings = new ArrayList<>();
// List<Object> objects = strings; // compile-time error
\`\`\`

But this is allowed:

\`\`\`java
List<Object> objects = new ArrayList<>();
List<String> strings = Arrays.asList("A", "B");
objects.addAll(strings); // allowed by addAll(Collection<? extends E>)
\`\`\`

### PECS
- **Producer Extends:** use \`? extends T\` when a structure produces values you want to read as T.
- **Consumer Super:** use \`? super T\` when a structure consumes values of type T.

\`\`\`java
static double sum(List<? extends Number> numbers) {
    double total = 0;
    for (Number number : numbers) total += number.doubleValue();
    return total;
}

static void addDefaults(List<? super Integer> destination) {
    destination.add(1);
    destination.add(2);
}
\`\`\`

For \`List<? extends Number>\`, reading as Number is safe, but adding an Integer is not generally safe. For \`List<? super Integer>\`, adding Integers is safe; values are read as Object.

---

## 10. ConcurrentHashMap

\`HashMap\` is not safe for concurrent modifications without external coordination. \`ConcurrentHashMap\` is designed for concurrent access.

Key points from our discussion:
- Individual operations such as \`get\`, \`put\` and \`remove\` are thread-safe.
- In Java 8+, implementation techniques include CAS and synchronization at the relevant bin/bucket level; it does not use one global lock for every operation.
- Null keys and null values are not allowed.
- Iterators are weakly consistent: they can reflect some concurrent updates and are not a guaranteed point-in-time snapshot. They do not throw \`ConcurrentModificationException\` just because another thread updates the map.

### Thread-safe method does not make a multi-step action atomic
This pattern is not atomic as a whole:

\`\`\`java
Integer current = map.get("count");
map.put("count", current == null ? 1 : current + 1);
\`\`\`

Two threads can read the same old value and overwrite each other's increments (lost update).

Use an atomic per-key operation:

\`\`\`java
map.merge("count", 1, Integer::sum);
// or
map.compute("count", (key, value) -> value == null ? 1 : value + 1);
\`\`\`

**Interview takeaway:** thread-safe individual methods do not automatically make a sequence of methods atomic.

---

## 11. Questions and concepts we practised

These are concise revision prompts based on our study and mock discussion. Practise answering aloud before reading the reminder.

1. **When does a Stream pipeline execute?**  
   Intermediate operations are lazy; a terminal operation triggers execution.

2. **What is the difference between Predicate and Function?**  
   Predicate models a boolean test; Function models a transformation from T to R.

3. **What is the difference between map and flatMap?**  
   map transforms one element to one output; flatMap transforms to a stream and flattens it.

4. **What does sorted() do without a comparator?**  
   It uses natural ordering. For integers this is ascending.

5. **What is the difference between orElse and orElseGet?**  
   orElse evaluates its fallback eagerly; orElseGet calls the Supplier only when empty.

6. **When would you choose Comparator over Comparable?**  
   When you need multiple external sorting strategies rather than one natural order defined by the class.

7. **Can List<String> be assigned to List<Object>? Why?**  
   No. Generic types are invariant; otherwise callers could insert a non-String.

8. **Why can addAll(List<String>) work on a List<Object>?**  
   The addAll signature accepts a collection whose element type extends the destination element type.

9. **Is ConcurrentHashMap get-then-put atomic?**  
   No. Use compute or merge for an atomic per-key update.

10. **What happens if equals is overridden but hashCode is not?**  
    Equal objects may have different hash codes, breaking expected hash-based lookup behaviour.

11. **Why does findFirst return Optional?**  
    Because there may be no matching element.

12. **What is the difference between == and equals?**  
    For object references, == checks identity; equals checks logical equality when implemented by the class.

### Stream output tracing we discussed
For a sequential pipeline containing \`peek\` / mapping steps, follow one element through the pipeline before moving to the next. The study exercise output was:

\`\`\`text
START F1 F2 M2 F3 F4 M4 [20, 40]
\`\`\`

The lesson was the element-by-element traversal of a lazy sequential pipeline, not a separate eager pass for each intermediate operation.

---

## 12. Personal revision checklist

These were the weak areas identified during our Java mock. Revisit them before calling the topics interview-ready.

- [ ] Explain the \`equals()\` / \`hashCode()\` contract without mixing up identity and memory address.
- [ ] Trace HashMap lookup: hash → bucket → hash/equality check.
- [ ] Explain natural ordering vs multiple Comparator strategies; practise \`thenComparing()\`.
- [ ] Explain the eager evaluation of \`orElse\` vs lazy fallback of \`orElseGet\`.
- [ ] Explain generic invariance and PECS with a small code example.
- [ ] Explain why get-then-put is not atomic in ConcurrentHashMap and use \`merge()\` / \`compute()\`.
- [ ] Explain why Stream intermediate operations are lazy and trace a pipeline element by element.

**Status:** First pass completed; revision and interview-level fluency are still required.
