# LRU Cache in Modern C++

A generic, thread-safe **Least Recently Used (LRU) Cache** implemented from scratch in C++17 — no external dependencies, header-only, with unit tests and CI.

Built as a portfolio project to demonstrate STL internals, RAII, templates, and multithreading in modern C++.

## Features

- **Generic** — works with any hashable `Key` and copyable `Value` via templates
- **O(1) average time** for `get()`, `put()`, and `erase()`
- **Thread-safe** — all operations are protected by a single mutex
- **Eviction callback hook** — get notified when an entry is evicted
- **Hit/miss tracking** via `hitRate()`, `hitCount()`, `missCount()`
- **Header-only** — just drop `lru_cache.hpp` into any project
- **Unit tests** covering correctness and a concurrency smoke test
- **GitHub Actions CI** — builds and runs the test suite on every push

## How it works

The cache combines two STL containers:

- `std::list<Node>` — keeps entries ordered by recency (front = most recently used, back = least recently used)
- `std::unordered_map<Key, list_iterator>` — maps each key directly to its node in the list

On `get()`/`put()`, the accessed node is spliced to the front of the list in O(1) (no copying, no reallocation — `std::list::splice` just relinks pointers). When the cache is full, the node at the back of the list is evicted.

## Build & run

Requires CMake 3.14+ and a C++17 compiler.

```bash
git clone <your-repo-url>
cd lru-cache-cpp

cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build

./build/demo                              # run the demo
ctest --test-dir build --output-on-failure  # run the tests
```

## Usage example

```cpp
#include "lru_cache.hpp"
#include <iostream>

int main() {
    lru::LRUCache<int, std::string> cache(100);

    cache.put(1, "hello");
    if (auto value = cache.get(1)) {
        std::cout << *value << '\n';   // "hello"
    }

    cache.setEvictionCallback([](const int& key, const std::string& value) {
        std::cout << "evicted " << key << " -> " << value << '\n';
    });
}
```

## API

| Method | Description |
|---|---|
| `get(key)` | Returns `std::optional<Value>`, marks entry as most recently used |
| `put(key, value)` | Insert or update; evicts LRU entry if at capacity |
| `erase(key)` | Remove a key; returns whether it existed |
| `contains(key)` | Check presence without affecting recency order |
| `size()` / `capacity()` | Current entry count / max entries |
| `clear()` | Remove all entries |
| `setEvictionCallback(fn)` | Fires as `fn(key, value)` on every eviction |
| `hitRate()` / `hitCount()` / `missCount()` | Access statistics |

## Design decisions

- **`std::list` + `std::unordered_map<Key, iterator>`** was chosen over alternatives (e.g. a custom doubly linked list with raw pointers) because `std::list::splice` reorders nodes in O(1) without invalidating iterators — the hash map's stored iterators stay valid for the node's entire lifetime.
- **A single mutex** protects the whole cache. This keeps the implementation simple and correct, but means all threads serialize on any operation. For very high-contention workloads, sharding the cache across multiple locks (hash key → shard) would be the natural next step.
- **`std::optional<Value>`** is used for `get()` instead of exceptions or a sentinel value, giving a clean, allocation-free way to represent "key not found."

## Possible extensions

- TTL-based expiry for entries
- Sharded locking for higher concurrency
- Alternate eviction policies (LFU, ARC) for comparison
- Optional persistence to disk

## License

MIT — see [LICENSE](LICENSE).
