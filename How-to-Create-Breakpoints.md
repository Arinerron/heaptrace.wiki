## About

You can create breakpoints to replace the tracer with the GNU Debugger (gdb) automatically when specified conditions are satisfied.

Please [create a GitHub Issue](https://github.com/Arinerron/heaptrace/issues/new/choose) if you have any questions or would like a feature implemented.

## Usage

Use `--break` (`-b`) or `--break-after` (`-B`) with a required argument in the following format:

* `3` - breaks at operation number 3
* `oid=3` - same as above. breaks at operation number (oid) 3
* `addr=bin+0x1234` - breaks the first time the address equals binary base + 0x1234
* `address=bin+0x1234` - same thing as above ^
* `address=bin+0x1234:10` - breaks when address has equaled binary base + 0x1234, 10 times
* `address=libc+0x1337:2` - breaks when address has equaled libc base + 0x1337, 2 times
* `address=get_input+0x34` - breaks when address equals symbol `get_input` + 0x34
* `segfault` - breaks if the process segfaults (you can also use `abort`, `sigsegv`)
* `main` - breaks at _entry (you can also use `_entry`, `entry`, and `start`)

Whitespace (` \t\n`) is ignored.

When specifying operation IDs, using `--break-after` (`-B`) will launch gdb after the heap operation function returns only. Using `--break` (`-b`) will launch gdb at the start of the heap operation function. Both arguments are equivalent for all of the other options.