### v0.5.*

``` bash
composer require onsigbaar/components
```

Add service provider.

``` bash
'providers' => [
  Onsigbaar\Components\ServiceProvider::class,
],
```

Add facade aliases.

``` bash
'aliases' => [
  'Component' => Onsigbaar\Components\Facades\Component::class),
],
```

Publish the package's configuration file.

``` bash
php artisan vendor:publish --provider="Onsigbaar\Components\ServiceProvider"
```