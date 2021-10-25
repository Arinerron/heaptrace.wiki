Documentation by example:

* `--break 3` - breaks at operation number 3
* `--break 'oid=3'` - same as above. breaks at operation number (oid) 3
* `--break 'addr=bin+0x1234'` - breaks the first time the address equals binary base + 0x1234
* `--break 'address=bin+0x1234'` - same thing as above ^
* `--break 'address=bin+0x1234:10'` - breaks when address has equaled binary base + 0x1234, 10 times
* `--break 'address=libc+0x1337:2'` - breaks when address has equaled libc base + 0x1337, 2 times
* `--break 'address=get_input+0x34'` - breaks when address equals symbol `get_input` + 0x34
* `--break 'segfault'` - breaks if the process segfaults (you can also use `abort`, `sigsegv`)
* `--break 'main'` - breaks at _entry (you can also use `_entry`, `entry`, and `start`)

Please [create a GitHub Issue](https://github.com/Arinerron/heaptrace/issues/new/choose) if you have any questions or would like a feature implemented.