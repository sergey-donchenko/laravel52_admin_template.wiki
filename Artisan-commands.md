# Create Controller

to create a controller using the artisan tool all you need to do is just execute the following command:

`# ./artisan make:controller HomeController --resource --only=index,show`

for more details, please refer to the https://laravel.com/docs/5.0/controllers


# Create Migration

`# ./artisan make:migration create_settings_table --create=settings`

# Run Migration

`# ./artisan migrate`

for more information, please read the following: https://laravel.com/docs/5.2/migrations

# Create Seeder
`./artisan make:seeder NewsTableSeeder`

# Run Seeder
`./artisan db:seed --class=NewsTableSeeder`


# Middleware

`# ./artisan make:middleware AdMiddleware`