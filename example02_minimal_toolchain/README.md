# Example 02

Native build using a custom, host-based toolchain.
This toolchain is clang-20, and it also introduces the required include directories and links to the LLVM `libc++`.

````bash
bazel run -s //src:main
````
