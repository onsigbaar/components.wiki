### v0.6

<div class="callout-block callout-success">
    <div class="icon-holder">
        <i class="fa fa-thumbs-up"></i>
    </div><!--//icon-holder-->
    <div class="content">
        <h4 class="callout-title">Useful Tip:</h4>
        <p>You can use the following commands with the <code>--help</code> suffix to find its arguments and options.</p>
    </div><!--//content-->
</div>

__Note all the following commands use "Blog" as example module name, and example class/file names__

## Utility commands

### component:make

Generate a new component.

```bash
php artisan component:make Blog
```

### component:make

Generate multiple modules at once.

```bash
php artisan component:make Blog User Auth
```

### component:use

Use a given component. This allows you to not specify the component name on other commands requiring the component name as an argument.

```bash
php artisan component:use Blog
```

### component:unuse

This unsets the specified component that was set with the `component:use` command.

```bash
php artisan component:unuse
```

### component:list

List all available modules.

```bash
php artisan component:list
```

### component:migrate

Migrate the given component, or without a component an argument, migrate all modules.

```bash
php artisan component:migrate Blog
```

### component:migrate-rollback

Rollback the given component, or without an argument, rollback all modules.

```bash
php artisan component:migrate-rollback Blog
```

### component:migrate-refresh

Refresh the migration for the given component, or without a specified component refresh all modules migrations.

```bash
php artisan component:migrate-refresh Blog
```

### component:migrate-reset Blog

Reset the migration for the given component, or without a specified component reset all modules migrations.

```bash
php artisan component:migrate-reset Blog
```

### component:seed

Seed the given component, or without an argument, seed all modules

```bash
php artisan component:seed Blog
```

### component:publish-migration

Publish the migration files for the given component, or without an argument publish all modules migrations.

```bash
php artisan component:publish-migration Blog
```

### component:publish-config

Publish the given component configuration files, or without an argument publish all modules configuration files.

```bash
php artisan component:publish-config Blog
```

### component:publish-translation

Publish the translation files for the given component, or without a specified component publish all modules migrations.

```bash
php artisan component:publish-translation Blog
```

### component:enable

Enable the given component.

```bash
php artisan component:enable Blog
```

### component:disable

Disable the given component.

```bash
php artisan component:disable Blog
```

### component:update

Update the given component.

```bash
php artisan component:update Blog
```

## Generator commands

### component:make-command

Generate the given console command for the specified component.

```bash
php artisan component:make-command CreatePostCommand Blog
```

### component:make-migration

Generate a migration for specified component.

```bash
php artisan component:make-migration create_posts_table Blog
```

### component:make-seed

Generate the given seed name for the specified component.

```bash
php artisan component:make-seed seed_fake_blog_posts Blog
```

### component:make-controller

Generate a controller for the specified component.

```bash
php artisan component:make-controller PostsController Blog
```

### component:make-model

Generate the given model for the specified component.

```bash
php artisan component:make-model Post Blog
```

Optional options:

- `--fillable=field1,field2`: set the fillable fields on the generated model
- `--migration`, `-m`: create the migration file for the given model

### component:make-provider

Generate the given service provider name for the specified component.

```bash
php artisan component:make-provider BlogServiceProvider Blog
```

### component:make-middleware

Generate the given middleware name for the specified component.

```bash
php artisan component:make-middleware CanReadPostsMiddleware Blog
```

### component:make-mail

Generate the given mail class for the specified component.

```bash
php artisan component:make-mail SendWeeklyPostsEmail Blog
```

### component:make-notification

Generate the given notification class name for the specified component.

```bash
php artisan component:make-notification NotifyAdminOfNewComment Blog
```

### component:make-listener

Generate the given listener for the specified component. Optionally you can specify which event class it should listen to. It also accepts a `--queued` flag allowed queued event listeners.

```bash
php artisan component:make-listener NotifyUsersOfANewPost Blog
php artisan component:make-listener NotifyUsersOfANewPost Blog --event=PostWasCreated
php artisan component:make-listener NotifyUsersOfANewPost Blog --event=PostWasCreated --queued
```

### component:make-request

Generate the given request for the specified component.

```bash
php artisan component:make-request CreatePostRequest Blog
```

### component:make-event

Generate the given event for the specified component.

```bash
php artisan component:make-event BlogPostWasUpdated Blog
```

### component:make-job

Generate the given job for the specified component.

```bash
php artisan component:make-job JobName Blog

php artisan component:make-job JobName Blog --sync # A synchronous job class
```

### component:route-provider

Generate the given route service provider for the specified component.

```bash
php artisan component:route-provider Blog
```

### component:make-factory

Generate the given database factory for the specified component.

```bash
php artisan component:make-factory FactoryName Blog
```

### component:make-policy

Generate the given policy class for the specified component.

The `Policies` is not generated by default when creating a new component. Change the value of `paths.generator.policies` in `modules.php` to your desired location.

```bash
php artisan component:make-policy PolicyName Blog
```

### component:make-rule

Generate the given validation rule class for the specified component.

The `Rules` folder is not generated by default when creating a new component. Change the value of `paths.generator.rules` in `modules.php` to your desired location.

```bash
php artisan component:make-rule ValidationRule Blog
```

### component:make-resource

Generate the given resource class for the specified component. It can have an optional `--collection` argument to generate a resource collection.

The `Transformers` folder is not generated by default when creating a new component. Change the value of `paths.generator.resource` in `modules.php` to your desired location.

```bash
php artisan component:make-resource PostResource Blog
php artisan component:make-resource PostResource Blog --collection
```

### component:make-test

Generate the given test class for the specified component.

```bash
php artisan component:make-test EloquentPostRepositoryTest Blog
```
