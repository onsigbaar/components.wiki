### v0.6.*

## Create component.

``` bash
php artisan component:make <name>
```

## Create multiple component

``` bash
php artisan component:make Blog User Auth
```

By default when you create a new component, the command will add some resources like a controller, seed class, service provider, etc. automatically. If you don't want these, you can add `--plain` flag, to generate a plain component.

``` bash
php artisan component:make Blog --plain
# or
php artisan component:make Blog -p
```

## Naming convention

Because we are autoloading the components using [psr-4](http://www.php-fig.org/psr/psr-4/), we strongly recommend using StudlyCase convention.
