### v0.5.*

``` bash
php artisan apic:setup

php artisan apic:make <ComponentName>
php artisan apic:make <ComponentName> <ComponentName> <ComponentName>

# do composer dump-autoload after apic:make

composer dump-autoload

php artisan apic:make <ComponentName> --plain
php artisan apic:make <ComponentName> -p

php artisan apic:use <ComponentName>

php artisan apic:list

php artisan apic:make-command CustomCommand <ComponentName>
php artisan apic:make-command CustomCommand --command=custom:command <ComponentName>
php artisan apic:make-command CustomCommand --namespace=Components\Name\Commands <ComponentName>

php artisan apic:make-migration create_users_table <ComponentName>
php artisan apic:make-migration create_users_table --fields="username:string, password:string" <ComponentName>
php artisan apic:make-migration add_email_to_users_table --fields="email:string:unique" <ComponentName>
php artisan apic:make-migration remove_email_from_users_table --fields="email:string:unique" <ComponentName>
php artisan apic:make-migration drop_users_table <ComponentName>

php artisan apic:migrate-rollback
php artisan apic:migrate-reset
php artisan apic:migrate-refresh

php artisan apic:migrate-rollback <ComponentName>
php artisan apic:migrate-reset <ComponentName>
php artisan apic:migrate-refresh <ComponentName>

php artisan apic:migrate <ComponentName>

php artisan apic:migrate

php artisan apic:make-seed <seed-name> <ComponentName>
php artisan apic:seed <ComponentName>

php artisan apic:seed

php artisan apic:make-controller <NameController> <ComponentName>

php artisan apic:publish-asset <ComponentName>

php artisan apic:publish-asset

php artisan apic:make-model <ModelName> <ComponentName>
php artisan apic:make-model <ModelName> <ComponentName> --fillable="username,email,password"

php artisan apic:make-provider <ServiceProviderName> <ComponentName>

php artisan apic:publish-migration <ComponentName>

php artisan apic:publish-migration

php artisan apic:publish-seed <ComponentName>

php artisan apic:publish-seed

php artisan apic:publish-config <ComponentName>
php artisan apic:publish-config
php artisan apic:publish-config <ComponentName> --force
php artisan apic:publish-config --force

php artisan apic:enable <ComponentName>

php artisan apic:disable <ComponentName>

php artisan apic:make-middleware <MiddlewareName> <ComponentName>

php artisan apic:make-mail <MailClassName> <ComponentName>

php artisan apic:make-notification <NotificationClassName> <ComponentName>

php artisan apic:update <ComponentName>

php artisan apic:update
```