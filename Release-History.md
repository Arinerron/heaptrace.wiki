This file only includes changes that are noticeable to the end-user (i.e. no refactoring, code improvements, etc).

## 2.1
### 2.2.0 - 10/12/2021 (latest)

* adds a function identification feature that looks for heap function signatures in stripped binaries
* fixes SIGSEGV when reallocarray was passed a pointer to an untracked chunk

### 2.1.1 - 10/09/2021

* major stability and performance updates

### 2.1.0 - 10/08/2021

* adds support for `calloc`, `realloc`, and `reallocarray`

## 2.0

Rewritten to use ptrace

## 1.0

Original release written in a single C file. It was `LD_PRELOAD`-based.