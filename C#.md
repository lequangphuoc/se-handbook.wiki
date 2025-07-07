### Static
Here's a concise interview preparation note for discussing static usage, especially in ****singleton patterns**** and **multi-threaded environments**, in English — suitable for both .NET interviews and general system design/architecture questions.

### What is static in C#?
A static member belongs to the type itself, not to any instance.

It is shared across all instances and only initialized once in the application domain.

* Common use cases:

 * Utility/helper methods

 * Caches

 * Global counters or flags

 * Singletons

### Why is static potentially dangerous in multi-threaded applications?
* Because it's shared across threads, race conditions can occur.

Example: Two threads writing to the same static int without synchronization → inconsistent or corrupted state.

* Needs thread safety (e.g., lock, Interlocked, ConcurrentDictionary, Lazy<T>).
