In addition to the requirements around build the process set up and third-party library use, the aggressive optimizations performed by Closure Compiler require application code to meet various additional requirements. These are described in depth in the [Closure Documentation](https://developers.google.com/closure/compiler/docs/limitations), and more specifically for Angular applications on this page.

With Closure's dialect of JavaScript (and therefore TypeScript), the following are handled differently:

```
someObject.someProperty
```

```
someObject['someProperty']
```

The former case will be subject to aggressive Closure renaming, and the latter will not.

## Example: reactive forms

The difference between strings and bare-words also comes into play when using Angular reactive forms. Without Closure, code like this works:

```
  constructor(fb: FormBuilder) {
    this.searchForm = fb.group({
      size: ['large'],
      queryText: ['']
    });
```

When using Closure, the form control names must be coded as strings:

```
  constructor(fb: FormBuilder) {
    this.searchForm = fb.group({
      'size': ['large'],
      'queryText': ['']
    });
```


(more explanation and examples coming soon)

