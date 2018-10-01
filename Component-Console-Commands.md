### v0.6

Your component may contain console commands. You can generate these commands manually, or with the following helper:

```bash
php artisan component:make-command CreatePostCommand Blog
```

This will create a `CreatePostCommand` inside the Blog component. By default this will be `App/Components/Blog/Console/CreatePostCommand`.

Please refer to the [laravel documentation on artisan commands](https://laravel.com/docs/5.7/artisan) to learn all about them.

## Registering the command

You can register the command with the laravel method called `commands` that is available inside a service provider class.

``` php
$this->commands([
    \App\Components\Blog\Console\CreatePostCommand::class,
]);
```

You can now access your command via `php artisan` in the console.