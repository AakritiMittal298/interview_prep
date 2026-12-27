# Java Quick Revision — SDE-2

## Core Java / OOP
- Encapsulation: protect object state; expose controlled operations.
- Inheritance: reuse/extend behaviour for a true is-a relationship.
- Polymorphism: overridden instance method dispatches using the runtime object.
- Abstraction: expose what an object does, hide implementation details.
- Object \`==\`: reference identity. \`equals()\`: logical equality when overridden.

## equals() / hashCode()
- \`a.equals(b) == true\` ⇒ \`a.hashCode() == b.hashCode()\`.
- Same hash does **not** imply equality.
- Override both methods together.
- HashMap lookup: hash → bucket → compare hash/key equality.
- hashCode is not a guaranteed memory address.

## HashMap
- Bucket array + collision handling; heavy collision bins can treeify when capacity conditions allow.
- Default load factor: 0.75.
- Allows one null key and null values.
- Not safe for unsynchronised concurrent writes.

## Java 8 functional interfaces
| Type | Method | Meaning |
|---|---|---|
| Predicate<T> | boolean test(T) | condition |
| Function<T,R> | R apply(T) | transform |
| Consumer<T> | void accept(T) | consume |
| Supplier<T> | T get() | supply |

Predicate has test/composition semantics (\`and\`, \`or\`, \`negate\`); Function is a general transformation.

## Stream API
- Intermediate (lazy): \`filter\`, \`map\`, \`flatMap\`, \`sorted\`.
- Terminal: \`collect\`, \`forEach\`, \`count\`, \`findFirst\`, \`reduce\`.
- Terminal op triggers pipeline.
- \`map\`: one element → one result.
- \`flatMap\`: one element → stream; flatten streams.
- \`sorted()\`: natural order (Integer ascending).
- Sequential streams process elements through the pipeline stage by stage.

## Optional
- \`of(x)\`: x must be non-null.
- \`ofNullable(x)\`: null becomes empty.
- \`orElse(value)\`: fallback expression evaluated eagerly.
- \`orElseGet(() -> value)\`: Supplier evaluated only when empty.
- \`findFirst()\` returns Optional because a match may not exist.

## Method references
- Static: \`Class::staticMethod\`
- Existing object: \`object::method\`
- Arbitrary object of type: \`Class::instanceMethod\`
- Constructor: \`Class::new\`

## Comparable vs Comparator
- Comparable: \`compareTo(T)\`, natural ordering inside the class.
- Comparator: \`compare(T,T)\`, external/custom ordering.
- Multiple sort orders? Prefer Comparator.
- Chain: \`Comparator.comparing(...).thenComparing(...)\`.

## Generics
- Raw \`List\`: unsafe; no generic compile-time checks.
- \`List<Object>\`: intentionally accepts different object types.
- \`List<String>\`: accepts only Strings.
- Generics are invariant: \`List<String>\` is not a \`List<Object>\`.
- PECS: Producer Extends, Consumer Super.
- \`? extends T\`: safely read as T; generally don't add.
- \`? super T\`: safely add T; read as Object.

## ConcurrentHashMap
- Supports concurrent access; Java 8+ uses CAS and bin-level synchronization techniques.
- No null keys or values.
- Individual get/put/remove are thread-safe; a sequence of calls is not automatically atomic.
- Iterators are weakly consistent, not snapshots.
- Use \`merge()\` / \`compute()\` for atomic per-key updates.

## Must-revise interview traps
1. equals true ⇒ same hashCode; reverse is not guaranteed.
2. hashCode is not a memory-address API.
3. Predicate is not interchangeable in intent/API with Function<T, Boolean>.
4. orElse is eager; orElseGet is lazy.
5. Comparator is chosen for alternate sort strategies, not because it has “more precedence”.
6. List<String> cannot be assigned to List<Object>.
7. ConcurrentHashMap get-then-put can lose updates; use merge/compute.
8. Stream intermediate operations do not run until a terminal operation.
