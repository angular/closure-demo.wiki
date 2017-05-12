# Debugging issues

You can pass additional flags to Closure compiler: `--debug --formatting PRETTY_PRINT`. The example uses a `closure-debug` script in the [package.json](https://github.com/alexeagle/closure-compiler-angular-bundling/blob/master/package.json). This will make the file much larger, but the output will be readable and the renamed properties and variables are not mangled. First, check if your issue is still reproducible with these flags.

1. If the issue is reproducible, you can set breakpoints and debug inside the generated bundle.

2. If the issue is not reproducible with these flags, that means you'll have to debug the minified code instead. Use the files produced by the `--variable_renaming_report` and `--property_renaming_report` options as the "decoder ring" to understand what a minified identifier was originally named.