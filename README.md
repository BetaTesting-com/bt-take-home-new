## BetaTesting Take-Home Challenge

This repository contains two separate projects: 
- [backend](./backend): A Laravel API that serves data to the frontend.
- [frontend](./frontend): A React application that consumes the API.

Please use the instructions below to have it up and running locally, and follow the instructions provided by email
to complete the tasks.


### Setup
- We expect you to have the following installed on your machine to run this project:
  - PHP 8.2+, with Composer
  - Node 20+ (we recommend using NVM)
  - Mysql 8+ (you can use Postgres or other compatible SQL dbms if you want)
  
  Feel free to use docker containers if you're unable to install or use them.

#### Backend:
- Create a .env file and set your database credentials accordingly. 
- Run `php artisan migrate --seed` to seed the database
- Run `composer install` to install dependencies and then `php artisan serve` to start the server 


#### Frontend:
- Run `npm install` to install dependencies and then `npm run dev` to start the app
