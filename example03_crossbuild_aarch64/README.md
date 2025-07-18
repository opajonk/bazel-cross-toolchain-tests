# Example 02

Cross-build using a GCC-based cross-build-toolchain.
This toolchain is GCC-13, and it builds for aarch64/arm.
`bazel run` does not work yet due to some `binfmt` problem, hence we use qemu directly.

````bash
bazel build --platforms "//:aarch64_linux" -s //src:main

qemu-aarch64 -L /usr/aarch64-linux-gnu bazel-bin/src/main
````
