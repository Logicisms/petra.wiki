> This document is outdated.

Petra, by default, incorporates the [BEM](https://en.bem.info/methodology/quick-start/) namespacing and structuring methodology, and takes some notes from the expanded [BEMIT](https://csswizardry.com/2015/08/bemit-taking-the-bem-naming-convention-a-step-further/) (BEM / [ITCSS](http://www.creativebloq.com/web-design/manage-large-css-projects-itcss-101517528 "Inverted Triangle CSS")) naming convention.

These conventions are enforced and made accessible through configurable mixins and custom functions.


## Functional SCSS

[Sass documentation for SassScript](http://sass-lang.com/documentation/file.SASS_REFERENCE.html#SassScript__sassscript)

SassScript variables, maps, and functions are used to dynamically build the majority of Petra's style rules.

Petra's internal functions and variables are prefixed with an underscore (e.g. `$_petra`). These utilities may be aliased to make them more accessible outside of their modules, when useful. Aliases are nested 1 level and 1 line beneath their parent utilities, as shown below.

Example:  
```scss
$_breakpoint-get-keys:      map-deep-keys($_breakpoint-get-path);
    $breakpoints:           $_breakpoint-get-keys;

@function blacken($color, $amount) {
    @return mix(black, $color, $amount);
}
    @function shade($color, $amount) {
        @return blacken($color, $amount);
    }
```

### `$settings`

Petra's output is controlled by exhaustive variable blocks set in the user-configured `$settings` map. In cases where values required by Petra aren't found in the user's `$settings` map, an custom function will ensure a graceful fallback to an internal default.

### variables / maps

[Sass documentation for variables](http://sass-lang.com/documentation/file.SASS_REFERENCE.html#Variables_____variables_)  
[Sass documentation for maps](http://sass-lang.com/documentation/file.SASS_REFERENCE.html#Maps)

Variables declared in Petra pull from the configurations set in the user's project `$settings` map, with a custom function ensuring a gracefull fallback to their default values stored in Petra's default configuration map should they not be found.

Variable names should follow the pattern set by their corresponding keys in the configuration map.

### functions

[Sass documentation for functions](http://sass-lang.com/documentation/file.SASS_REFERENCE.html#Functions)  
[Sass::Script::Functions / full listing of Sass functions](http://sass-lang.com/documentation/Sass/Script/Functions.html)

Petra's custom functions are written in compact blocks and organized by area of effect. Variables for keyword arguments follow the example of built-in Sass functions, with names indicative of what type of argument is expected; for example, `$key` if the function is inspecting a map, `$num` or `$number` if evaluating a number or performing a mathematical operation. Abbreviation is typically reserved for sub-functions and other in-function operations.

Function groups are spaced with 1 empty line between each function. Verbosely or unconventionally named functions may be aliased to make them more accessible to other Petra modules or to users. Function aliases use the same argument variables as their parent functions.

Names for functions that derive their `@return` values from the `$settings` map should follow the patterns set by their corresponding maps/keys.

### mixins


# Formal CSS

The expectation is that Petra will be compiled into compact or minified CSS alongside project code, so the source SCSS is written verbosely and formatted in scannable, well-spaced blocks. The framework is written in SCSS over Sass to ensure accessibility to a wider base, as Sass is a greater syntactical departure from conventional CSS (see the code examples in the [Sass Basics guide](http://sass-lang.com/guide)).

### selectors

### properties

Properties within selector groups are organized (1) relationally, and (2) alphabetically\*; with 1 empty line between relational groups. 1 "Tab" is equal to 4 spaces. Values are indented to the same column depending on the property's nested level; e.g. for properties nested once within a single parent selector (to column 5) the values are indented to column 29 (generally 3-4 Tabs), plus 1 Tab per nested level.

Relational groups are [`display level` | `box style` | `type` | `content/interaction`]. **display level** groups the _invisible_ styling properties that determine element size, formatting, and spacing in the document flow (e.g. `box-sizing`, `float`, `height`, `margin`). **box style** groups the _visible_ styling properties that shape the element (`background`, `border`, `box-shadow`, `outline`). **type** groups font and text styles (`color`, `font-family`, `line-height`, `text-decoration`). **content/interaction** groups properties that affect user interaction and content insertion (`content`, `cursor`, `pointer-events`).

Namespaced properties may be [nested](http://sass-lang.com/documentation/file.SASS_REFERENCE.html#Nested_Properties "Sass documentation for nested properties") to keep rules explicit. The closing bracket of a nested property group trails the last property to keep relational groups compact.

Example:  
```scss
.c-example {
    // display level
    box-sizing:             border-box;
    display:                block;
    margin: {
        top:                0;
        right:              auto;
        bottom:             1em;
        left:               auto; }
    padding:                0.5rem;

    // box style
    background: {
        color:              $palette-primary; }
    border:                 0;

    // type
    color:                  $palette-foreground;
    font: {
        family:             $font-stack;
        size:               1em;
        weight:             inherit; }
    line-height:            1.125;

    // content/interaction
    pointer-events:         none;
}
```

\* Exceptions to this are cases wherein two properties could be considered so closely related that it makes practical sense to keep them together, such as `height` and `width`. In Petra, `width` is placed under `height`, in contrast with the alphabetical convention. In cases where a width is declared but a height is not, `width` is placed as though `height` were present in the block, for consistency.

### nested selectors

Nested selectors are sorted by type and relationship to the parent class, and inserted under the parent selector's property declarations; separated by 2 empty lines. Nested selectors abide by [Sass nesting rules](http://sass-lang.com/documentation/file.SASS_REFERENCE.html#Nested_Rules "Sass documentation for nested rules"), and follow the above listed property/value formatting standards, with a single empty line between nested selector type groups.

[Pseudo-classes](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes "MDN documentation for 'pseudo-classes'") are first. Their arrangement depends on their impact on and importance to their parent, and depends on context (e.g. a group of list items whose static styles are defined according to their placement within the list might prioritize `:nth-of-type` pseudo-classes over `:hover`).

State-modifying classes follow. These may be integrated into pseudo-class selectors, as they often perform the same functions; the class selectors typically being applied dynamically via a frontend framework.

Example:  
```scss
.c-example {
    // [...]
    pointer-events:         none;


    &:hover {
        background: {
            color:              $palette-secondary; }
    }
    &:focus,
    &.js-active {
        opacity:                0.75;
    }
}
```


# light reading

[Sass: Syntactically Awesome Style Sheets / Documentation](http://sass-lang.com/documentation/file.SASS_REFERENCE.html)

[BEM](https://en.bem.info/)  
[Manage large CSS projects with ITCSS](http://www.creativebloq.com/web-design/manage-large-css-projects-itcss-101517528)

[CSS Wizardry / MindBEMding – getting your head ’round BEM syntax](https://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/)  
[CSS Wizardry / BEMIT: Taking the BEM Naming Convention a Step Further](https://csswizardry.com/2015/08/bemit-taking-the-bem-naming-convention-a-step-further/)  
[stephenway / BEMIT Cheatsheet](https://gist.github.com/stephenway/a6145d9b4430e8c55a77)
