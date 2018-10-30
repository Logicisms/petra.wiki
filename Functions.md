> This document is outdated.

### Map functions

#### `map-deep-get($map, $keys...)`

[Sass documentation for `map-get`](http://sass-lang.com/documentation/Sass/Script/Functions.html#map_get-instance_method)

[Conceived by Hugo Giraudel](https://css-tricks.com/snippets/sass/deep-getset-maps/), `map-deep-get` extends the `map-get` function built into Sass, and is used to retrieve values stored in nested maps. For exampple, in the sample below, `map-deep-get` is used to set the value of `$return` to `"value"`.

Example:  
```scss
$map: (
    nested-map: (
        key: "value"
    )
);

$return: map-deep-get($map, nested-map, key);
```

#### `map-deep-keys($map, $keys...)`

[Sass documentation for `map-keys`](http://sass-lang.com/documentation/Sass/Script/Functions.html#map_keys-instance_method)

Extends the Sass `map-keys` function to return the keys of nested maps as a list.

#### `deep-inspect($map, $keys...)`

[Sass documentation for `inspect`](http://sass-lang.com/documentation/Sass/Script/Functions.html#inspect-instance_method)

Extends the Sass `inspect` introspection function to return values from nested maps.


### List functions

#### `remove($list, $value, $separator, $recursive)`

[Sass documentation for `append`](http://sass-lang.com/documentation/Sass/Script/Functions.html#append-instance_method)

[Conceived by Hugo Giraudel](https://hugogiraudel.com/2013/08/08/advanced-sass-list-functions/#removing-values-from-list), `remove` returns a list stripped of the value passed in at the function call. `$separator` determines list item separation method, and is set to `auto` by default. `$recursive` determines whether the function should apply to nested lists, and is `false` by default.


### String functions

#### `str-replace($string, $search, $replace)`

[Conceived by Hugo Giraudel](https://css-tricks.com/snippets/sass/str-replace-function/), `str-replace` replaces the value of `$search` in the passed-in `$string` with the value of `$replace`.


### Number functions

#### `strip-unit($number)`

Accepts any number with a CSS unit and returns the number without the unit. If the number passed in is unitless, `strip-unit` returns the number as given.

#### `replace-unit($number, $unit)`

Extends the `strip-unit` function and replaces the stripped unit with the one passed at the function call.

#### `rem($pixels)`

[MDN documentation for CSS units](https://developer.mozilla.org/en-US/docs/Web/CSS/length#Units)

Accepts any number in pixels and returns the equivalent value in `rem`.

#### `em($pixels, $context)`

Accepts any number in pixels and returns the equivalent value in `em`.
Return value is calculated based on given $context, which default's to Petra's standard browser context (`16px`) if left blank.


### Color functions

#### `blacken($color, $amount)`

Darkens the passed-in color by mixing it with black, which returns a more predictable outcome.
Aliased by the `shade` function, which accepts the same arguments.

#### `whiten($color, $amount)`

Lightens the passed-in color by mixing it with white.
Aliased by the `tint` function, which accepts the same arguments.
