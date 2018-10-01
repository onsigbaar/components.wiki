### v0.6

Get an entity from a specific component.

```php
$component = Component::find('blog');
```

Get component name.

```
$component->getName();
```

Get component name in lowercase.

```
$component->getLowerName();
```

Get component name in studlycase.

```
$component->getStudlyName();
```

Get component path.

```
$component->getPath();
```

Get extra path.

```
$component->getExtraPath('Assets');
```

Disable the specified component.

```
$component->disable();
```

Enable the specified component.

```
$component->enable();
```

Delete the specified component.

```
$component->delete();
```

Get an array of component requirements. Note: these should be aliases of the component.

```
$component->getRequires();