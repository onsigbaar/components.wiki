### v0.4.3

``` bash
php artisan component:setup

php artisan component:make <ComponentName>
php artisan component:make <ComponentName> <ComponentName> <ComponentName>

# do composer dump-autoload after component:make

composer dump-autoload

php artisan component:make <ComponentName> --plain
php artisan component:make <ComponentName> -p

php artisan component:use <ComponentName>

php artisan component:list

php artisan component:make-command CustomCommand <ComponentName>
php artisan component:make-command CustomCommand --command=custom:command <ComponentName>
php artisan component:make-command CustomCommand --namespace=Components\Name\Commands <ComponentName>

php artisan component:make-migration create_users_table <ComponentName>
php artisan component:make-migration create_users_table --fields="username:string, password:string" <ComponentName>
php artisan component:make-migration add_email_to_users_table --fields="email:string:unique" <ComponentName>
php artisan component:make-migration remove_email_from_users_table --fields="email:string:unique" <ComponentName>
php artisan component:make-migration drop_users_table <ComponentName>

php artisan component:migrate-rollback
php artisan component:migrate-reset
php artisan component:migrate-refresh

php artisan component:migrate-rollback <ComponentName>
php artisan component:migrate-reset <ComponentName>
php artisan component:migrate-refresh <ComponentName>

php artisan component:migrate <ComponentName>

php artisan component:migrate

php artisan component:make-seed <seed-name> <ComponentName>
php artisan component:seed <ComponentName>

php artisan component:seed

php artisan component:make-controller <NameController> <ComponentName>

php artisan component:publish-asset <ComponentName>

php artisan component:publish-asset

php artisan component:make-model <ModelName> <ComponentName>
php artisan component:make-model <ModelName> <ComponentName> --fillable="username,email,password"

php artisan component:make-provider <ServiceProviderName> <ComponentName>

php artisan component:publish-migration <ComponentName>

php artisan component:publish-migration

php artisan component:publish-seed <ComponentName>

php artisan component:publish-seed

php artisan component:publish-config <ComponentName>
php artisan component:publish-config
php artisan component:publish-config <ComponentName> --force
php artisan component:publish-config --force

php artisan component:enable <ComponentName>

php artisan component:disable <ComponentName>

php artisan component:make-middleware <MiddlewareName> <ComponentName>

php artisan component:make-mail <MailClassName> <ComponentName>

php artisan component:make-notification <NotificationClassName> <ComponentName>

php artisan component:update <ComponentName>

php artisan component:update
```