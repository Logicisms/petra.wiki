To begin, download Petra's [configs (archive)](https://github.com/Logicisms/petra-config/archive/master.zip) from the [petra-config](https://github.com/Logicisms/petra-config/) repository and add them to your project.

If using the layered import method for Petra, these modules can be imported at any point before Petra's tools layer in the cascade, e.g:

```scss
@import
    './node_modules/petra-sass/petra/00-resources',
    './node_modules/petra-sass/petra/01-settings',

    '01-settings/petra.debugging',
    '01-settings/petra.features',
    '01-settings/petra.layout',
    '01-settings/petra.namespacing',
    '01-settings/petra.typography',
    '01-settings/petra.utilities',

    './node_modules/petra-sass/petra/02-tools',
    // ...
```

If using the single import method, these modules must be imported before Petra, e.g:

```scss
@import
    '01-settings/petra.debugging',
    '01-settings/petra.features',
    '01-settings/petra.layout',
    '01-settings/petra.namespacing',
    '01-settings/petra.typography',
    '01-settings/petra.utilities',

    './node_modules/petra-sass/petra/petra';
```


## Config sections

- [Configuring Debugging](https://github.com/Logicisms/petra/wiki/Configuring-Debugging)
- [Configuring Features](https://github.com/Logicisms/petra/wiki/Configuring-Features)
- [Configuring Layout](https://github.com/Logicisms/petra/wiki/Configuring-Layout)
- [Configuring Namespacing](https://github.com/Logicisms/petra/wiki/Configuring-Namespacing)
- [Configuring Typography](https://github.com/Logicisms/petra/wiki/Configuring-Typography)
- [Configuring Utilities](https://github.com/Logicisms/petra/wiki/Configuring-Utilities)
