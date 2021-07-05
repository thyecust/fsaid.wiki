# Overview

structure of xv6 file system

```
┌-----------┬-----------┬----------┬-----------┬------------┐
| boot      | super     | inodes   | bit map   | data ...   |
└-----------┴-----------┴----------┴-----------┴----------- ┘
```

# Buffer Layer

The buffer cache has two jobs

1. synchronize access to disk blocks
2. ensure that only one copy of a block is in memory, and that only one kernel thread at
a time uses that copy

main interface: `bread` and `bwrite`.

* `bread`, obtains a buf containing a copy of a block which can be read or modified in memory
* `bwrite`, writes a modified buf to the appropriate block of the disk
* `bread` returns a locked buf and `brelse` releases the lock

# Logging Layer

An xv6 system call doesn't directly write the on-disk file system data structures. 
Instead, it places a description of all of its writes it wishes to make in a log in
the disk.

# Inode Layer

# Directory Layer

# File Descriptor Layer