### v0.6

Get all components.

```php
Component::all();
```

Get all cached components.

```php
Component::getCached()
```

Get ordered components. The components will be ordered by the `priority` key in `module.json` file.

```php
Component::getOrdered();
```

Get scanned components.

```php
Component::scan();
```

Find a specific component.

```php
Component::find('name');
// OR
Component::get('name');
```

Find a component, if there is one, return the `Component` instance, otherwise throw `Onsigbaar\Components\Exeptions\ModuleNotFoundException`.

```php
Component::findOrFail('component-name');
```

Get scanned paths.

```php
Component::getScanPaths();
```

Get all components as a collection instance.

```php
Component::toCollection();
```

Get components by the status. 1 for active and 0 for inactive.

```php
Component::getByStatus(1);
```

Check the specified component. If it exists, will return `true`, otherwise `false`.

```php
Component::has('blog');
```

Get all enabled components.

```php
Component::allEnabled();
```

Get all disabled components.

```php
Component::allDisabled();
```

Get count of all components.

```php
Component::count();
```

Get component path.

```php
Component::getPath();
```

Register the components.

```php
Component::register();
```

Boot all available components.

```php
Component::boot();
```

Get all enabled components as collection instance.

```php
Component::collections();
```

Get component path from the specified component.

```php
Component::getModulePath('name');
```

Get assets path from the specified component.

```php
Component::assetPath('name');
```

Get config value from this package.

```php
Component::config('composer.vendor');
```

Get used storage path.

```php
Component::getUsedStoragePath();
```

Get used component for cli session.

```php
Component::getUsedNow();
// OR
Component::getUsed();
```

Set used component for cli session.

```php
Component::setUsed('name');
```

Get components's assets path.

```php
Component::getAssetsPath();
```

Get asset url from specific component.

```php
Component::asset('blog:img/logo.img');
```

Install the specified component by given component name.

```php
Component::install('nwidart/hello');
```

Update dependencies for the specified component.

```php
Component::update('hello');
```

Add a macro to the component repository.

```php
Component::macro('hello', function() {
    echo "I'm a macro";
});
```

Call a macro from the component repository.

```php
Component::hello();
```

Get all required components of a component

```php
Component::getRequirements('component name');
```