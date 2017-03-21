Progetto Completo Laravel.

- Va prima reinstallato Laravel con: composer install
- Va creato il .env copiando il .env.example e vanno cambiate le seguenti righe per usare il DB di mysql su XAMPP:
   DB_HOST=localhost
   DB_DATABASE=mysql
   DB_USERNAME=root
   DB_PASSWORD=
- Va generata la key con php artisan key:generate
- Va fatta la migration del db con php artisan migrate
- Vanno ripopolati i seed con php artisan db:seed
