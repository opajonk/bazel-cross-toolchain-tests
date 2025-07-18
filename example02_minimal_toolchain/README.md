# Example 02

Native build using a custom, host-based toolchain.

````bash
bazel run -s //src:main
````

## Additional Information

Adding helpful noise to the output:

print the full command line for each command prior to executing it - [`-s`](https://bazel.build/docs/user-manual#subcommands), or even `--subcommands=pretty_print`
