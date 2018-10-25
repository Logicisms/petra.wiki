```scss
$petra-config-features: (
    // ...
);
```

### Debug

#### `health-check`

If set to `true`, Petra will outline all elements in the DOM using the options defined in the debug config module.

Defaults to `false`.


#### `index-scopes`

If set to `true`, Petra will print an index of output class scopes to the console using `@debug` statements.

Defaults to `false`.


#### `visual-debug`

If set to `true`, mixins that use Petra's debugger will output a red outline and a `@warn` statement to the console when passed an invalid argument. If set to `false`, said mixins will halt the compilation and print an `@error` statement to the console.

Defaults to `true`.


### Namespace

#### `bem-nesting`

If set to `true`, element-level classes that use Petra's BEM namespacing mixins will be nested to their parent blocks.

Defaults to `false`.

See: [Nesting Your BEM? | CSS Wizardry](https://csswizardry.com/2016/11/nesting-your-bem/)
