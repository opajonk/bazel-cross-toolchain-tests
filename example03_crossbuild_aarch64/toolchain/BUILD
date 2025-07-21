load("@rules_cc//cc/toolchains:cc_toolchain.bzl", "cc_toolchain")
load(":cc_toolchain_config.bzl", "cc_toolchain_config")

cc_toolchain_config(name = "aarch64_toolchain_config")

filegroup(name = "empty") # this hack avoids specifying a real filegroup; it is used to satisfy the cc_toolchain requirements

toolchain(
    name = "cc_linux_aarch64_toolchain",
    toolchain = ":linux_aarch64_toolchain",
    toolchain_type = "@bazel_tools//tools/cpp:toolchain_type",
    exec_compatible_with = [
        "@platforms//cpu:x86_64",
        "@platforms//os:linux",
    ],
    target_compatible_with = [
        "@platforms//cpu:aarch64",
        "@platforms//os:linux",
    ],
)

cc_toolchain(
    name = "linux_aarch64_toolchain",
    toolchain_identifier = "linux_aarch64_toolchain",
    toolchain_config = ":aarch64_toolchain_config",
    all_files = ":empty",
    compiler_files = ":empty",
    dwp_files = ":empty",
    linker_files = ":empty",
    objcopy_files = ":empty",
    strip_files = ":empty",
    supports_param_files = 0,
)

