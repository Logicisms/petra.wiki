Much of Petra's content and functionality is mapped to feature flags, allowing for straightforward control over project output and scope. Feature flags are stored as booleans in a nested SCSS map.

```scss
$petra-config-features: (
    id: 'feature'

    // ...
);
```

### Features

#### `debug, health-check`

If set to `true`, Petra will outline all elements in the DOM using the options defined in the debug config module.

Defaults to `false`.


#### `debug, index-scopes`

If set to `true`, Petra will print an index of output class scopes to the console using `@debug` statements.

Defaults to `false`.


#### `debug, visual-debug`

If set to `true`, mixins that use Petra's debugger will be output with a red outline and print a `@warn` statement to the console when passed an invalid argument. If set to `false`, said mixins will halt the compilation and print an `@error` statement to the console.

Defaults to `true`.

---

#### `namespace, bem-nesting`

If set to `true`, element-level classes defined using Petra's BEM namespacing mixins will be nested to their parent blocks.

Defaults to `false`.

See: [Nesting Your BEM? | CSS Wizardry](https://csswizardry.com/2016/11/nesting-your-bem/).


#### `namespace, strict-nesting`

Related to `bem-nesting`. If set to `true`, block-level classes defined using Petra's BEM namespacing mixins will be chained with themselves.

Defaults to `false`.

See: [Nesting Your Bem? (Chaining the First Class) | CSS Wizardry](https://csswizardry.com/2016/11/nesting-your-bem/#chain-the-first-class).


#### `namespace, detached-modifiers`

If set to `true`, modifier-level classes defined using Petra's BEM namespacing mixins will be detached from their parent classes.

Defaults to `false`.

---

#### `reset, buttons`

If set to `true`, user-agent buttons styles will be completely unset. Buttons will be rendered as plain text.

Defaults to `true`.


#### `reset, focus`

If set to `true`, global focus styles will be set to `outline: 0`.

**Warning:**  to ensure accessibility, do not reset global focus styles without implementing new focus styles in their place.

Defaults to `false`.


#### `reset, lists`

If set to `true`, the list styles will be removed from ordered and unordered list elements.

Defaults to `true`.


#### `reset, quotes`

If set to `true`, the pseudo element content for quote and blockquote elements will be set to none.

Defaults to `true`.


#### `reset, semantic-type`

If set to `true`, user-agent styles for headings, `<em>`, and `<strong>` elements will be reset. Helpful when seeking to enforce purely semantic usage of these elements.

Defaults to `true`.


#### `reset, tables`

If set to `true`, table styles will be reset.

Defaults to `true`.

---

#### `layout, grid-system`

If set to `true`, Petra's grid system will be enabled.

Defaults to `true`.


#### `layout, grid, conditional-padding`

If set to `true`, only columns that are the direct children of rows will have padding applied to them.

Defaults to `true`.


#### `layout, grid, flexbox`

If set to `true`, the grid will use the flexbox layout module. If set to `false`, the grid will use clearfix/float hack for layout.

Defaults to `true`.


#### `layout, grid, responsive`

If set to `true`, the grid will be built with responsive modifiers corresponding to the project's breakpoints.

Example:
```css
.o-col-1 {}

@media only screen and (max-width: 64rem) {
    .o-col-1\@sm {}
}

@media only screen and (min-width: 64.1rem) {
    .o-col-1\@md {}
}
```

Defaults to `true`.


#### `layout, type-based-grid`

If set to `true`, the grid's gutter will be based on the project line-height.

Defaults to `true`.


#### `layout, vertical-flow`

If set to `true`, vertical margins based on the project line-height will be applied to certain block-level elements.

Defaults to `true`.

---

#### `typography, make-headings`

If set to `true`, Petra will generate h1-6 headings with their font sizes determined by the `heading-scale-factor` in the typography config.

Defaults to `true`.


#### `typography, heading, elements`

If set to `true` with `make-headings` enabled, the generated headings will be output as `<h1>`-`<h6>` element selectors.

Defaults to `true`.


#### `typography, heading, objects`

If set to `true` with `make-headings` enabled, the generated headings will be output as `.o-h1`-`.o-h6` object selectors. If set to `true` at the same time as `heading, elements`, both element and class selectors will be output.

Defaults to `false`.

---

#### `utilities, important`

If set to `true`, utilities will be output with the `!important` flag. Recommended in case `bem-nesting` is enabled, to ensure utilities behave as expected in any scope.

Defaults to `true`.


#### `utilities, responsive`

If set to `true`, responsive modifiers will be generated for utilities following the same pattern as the grid system.

Example:
```css
.u-null { display: none !important; }
@media only screen and (max-width: 64rem) {
    .u-null\@sm { display: none !important; }
}
@media only screen and (min-width: 64.1rem) {
    .u-null\@md { display: none !important; }
}
```

**Warning:**  this option may significantly bloat the compiled stylesheet. For this reason, among others, minification and compression are highly recommended for production projects.

Defaults to `false`.


#### `utilities, shorthand`

If set to `true`, Petra's utility class names will use shorthand syntax, where applicable.

Defaults to `false`.


#### `utilities, display`

Toggles whether or not Petra's display utilities will be output. `true` for yes, `false` for no.

Defaults to `true`.


#### `utilities, flexbox`

Toggles whether or not Petra's flexbox utilities will be output. `true` for yes, `false` for no.

Defaults to `true`.


#### `utilities, health-check`

Toggles whether or not Petra's health check utilities will be output. `true` for yes, `false` for no.

Defaults to `false`.


#### `utilities, single-responsibility`

Toggles whether or not Petra's single property utilities will be output. `true` for yes, `false` for no.

Defaults to `true`.


#### `utilities, transform`

Toggles whether or not Petra's transform utilities will be output. `true` for yes, `false` for no.

Defaults to `true`.


#### `utilities, typography`

Toggles whether or not Petra's typography utilities will be output. `true` for yes, `false` for no.

Defaults to `true`.

---

#### `print-media`

If set to `true`, Petra will output a print @media query based on the [HTML5 Boilerplate](https://github.com/h5bp/html5-boilerplate/blob/master/src/css/main.css).

Defaults to `true`.
