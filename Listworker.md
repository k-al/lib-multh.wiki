Listworker is a class that iterates with multiple threads over a mutable set of objects and executes a predefined function on each of them.

- `Listworker<object O>`

The object must have two public visible member variables:
- `std::atomic<uint64_t> multh_del_it[1] = {0xFFFFFFFFFFFFFFFF};`
- `std::atomic<bool> multh_added[1] = {false}`

