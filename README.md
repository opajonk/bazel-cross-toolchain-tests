# Bazel Cross-Toolchain Tests

This repository contains a bunch of examples of increasing complexity.
They work towards building C++ with cross-build-toolchains for embedded CPUs.

## [Example 01](example01_trivial_cpp_build/)

Native build using the default toolchain.

## [Example 02](example02_minimal_toolchain/)

Native build using a custom, host-based toolchain.

## [Example 03](example03_crossbuild_aarch64/)

Cross-build using a GCC-based cross-build-toolchain.
Running using QEMU.
