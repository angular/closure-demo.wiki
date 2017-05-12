[Closure Compiler](https://developers.google.com/closure/compiler/) is a JavaScript optimizer written and used at Google. We compile most of our Angular apps with it, to produce the smallest JavaScript bundles.

This is part of the "ABC" effort (Angular, Bazel, and Closure). See [blog post](https://medium.com/@Jakeherringbone/what-angular-is-doing-with-bazel-and-closure-21f526f64a34).

> Closure compiler is an advanced tool. We do not recommend using it for most Angular applications, instead please use the [Angular CLI](https://github.com/angular/angular-cli/blob/master/README.md).

## Introduction

First, some basic principles:

1. Closure compiler is a global program analyzer and optimizer, and is too slow to run in development mode. You should only use it for production builds.
1. Optimizers do their best work with code that has not been down-leveled. We pass the highest language that Closure compiler understands (currently ES2015).
1. Closure compiler has several compilation levels. In this context, we always want to run with ADVANCED_OPTIMIZATION. Other levels are not an improvement over other tools.
1. Code that is bundled by Closure must conform to some extra rules. Right now, developers are responsible for doing this. (We hope to add some static analyses to help with this.)

## Known Issues

1. Closure compiler bug with files that have no export statements.
   https://github.com/google/closure-compiler/issues/2247
   This is known to affect files in rxjs. As a workaround, edit the file in `node_modules/rxjs/*.js` and 
   add the line
   ```exports.__CLOSURE_WORKAROUND__ = true;```
1. Closure compiler requires Java is installed: https://github.com/google/closure-compiler/issues/2412
   (Note that the closure-compiler-js version does not work)
1. Allow comments in the closure.conf file https://github.com/google/closure-compiler/issues/2413
1. Solve closure bug with rxjs files w/o exports https://github.com/google/closure-compiler/issues/2247

