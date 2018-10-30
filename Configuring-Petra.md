## Getting started

Download Petra's [configs (zip)](https://github.com/Logicisms/petra-config/archive/master.zip) and add them to your source directory.

Once added, import the config modules into your project. Modules can be imported at the top of your cascade, or at any point before Petra's _Tools_ layer, depending on which import method is being used:

```scss
// importing above Petra's Tools layer; layered import
@import
    './node_modules/petra-sass/petra/01-settings',

    '01-settings/petra.debugging',
    '01-settings/petra.features',
    // ...

    './node_modules/petra-sass/petra/02-tools',
```

```scss
// importing above Petra; single import
@import '01-settings/petra.debugging';
@import '01-settings/petra.features';
// ...
@import './node_modules/petra-sass/petra/petra';
```


## Customizing Petra

Petra reads its configs front to back; first reading the custom config maps, then reading the internal config maps. Because of this, only keys that differ from their default values need be included in the custom config maps.


## Config modules

- [Configuring Debugging](https://github.com/Logicisms/petra/wiki/Configuring-Debugging)
- [Configuring Features](https://github.com/Logicisms/petra/wiki/Configuring-Features)
- [Configuring Layout](https://github.com/Logicisms/petra/wiki/Configuring-Layout)
- [Configuring Namespacing](https://github.com/Logicisms/petra/wiki/Configuring-Namespacing)
- [Configuring Typography](https://github.com/Logicisms/petra/wiki/Configuring-Typography)
- [Configuring Utilities](https://github.com/Logicisms/petra/wiki/Configuring-Utilities)
