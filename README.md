# 📑 get_next_line
A memory-efficient line reading function for C

## Description

**get_next_line** is a robust C function designed to read content from a file descriptor line by line. It optimizes I/O operations by buffering reads, returning a single complete line ending with a newline character (`\n`) upon each execution.

A core feature of this implementation is its ability to handle **multiple file descriptors simultaneously**. By utilizing static memory to maintain the independent reading state of each descriptor, the function allows for interleaved reading from various sources (files, standard input, etc.) without losing data or the current position in any of them.

### Internal Logic
The function minimizes system calls by reading data in chunks defined by `BUFFER_SIZE` into a **static buffer**. Before performing a new read operation, it checks the static storage for any existing newline characters. If found, it 
extracts the line immediately; otherwise, it continues reading. After extraction, the buffer is effectively "split": the line is returned, and the remaining bytes are preserved in static memory for the next call.

When **End of File (EOF)** is reached, the function processes and returns any remaining data in the buffer as the final line. If the buffer is empty, it correctly frees the static memory and returns `NULL`.
