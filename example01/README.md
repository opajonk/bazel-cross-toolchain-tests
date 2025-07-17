# Example 01

Native build using the default toolchain.

````bash
bazel run -s //src:main
````

## Additional Information

Adding helpful noise to the output:

print the full command line for each command prior to executing it - [`-s`](https://bazel.build/docs/user-manual#subcommands), or even `--subcommands=pretty_print`
