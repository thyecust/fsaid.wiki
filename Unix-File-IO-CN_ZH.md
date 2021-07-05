# Unbuffered IO

Unix 中 最常用的文件 IO 是

* `open`
* `read`
* `write`
* `lseek`
* `close`

# Buffered IO

Also known as standard IO, defined in ISO C. 

The key concept of standard IO is stream. 

Use `fwide()` and `freopen()` to control a stream's orientation.

Use `setbuf()` and `setvbuf()` to control the buffer type.

## Temporary File

TBD.



# Other File IO

* `fio(3)`, 快速 IO, 避免了写入缓冲
* `sfio`, 流不仅可以表示文件也可以表示存储区
* Alloc Stream Interfacce, `mmap`, 使用指针减少数据复制 