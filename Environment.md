Environment represents a single Sceptre environment, a collection of stacks stored in the same directory on disk. The Environment object is the main point of entry into Sceptre code, and handles the instantiation of Config, Connection Manager and Stack objects.

Sceptre differentiates between `leaf` and `non-leaf` directories. Leaf directories only contain stacks, non-leaf directories only contain sub-environments.

When a leaf environment is instantiated, it instantiates its stacks, config and connection manager. When a non-leaf environment is instantiated, it recursively instantiates its sub-environments.

Environment implements methods for environment-level commands. Most of them simply invoke the relevant command for all sub-environments and stacks.

