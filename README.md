## BetaTesting Take-Home Challenge | Project Setup

This repository contains two separate projects: 
- [backend](./backend): A Laravel API that serves data to the frontend.
- [frontend](./frontend): A React application that consumes the API.

Please follow the instructions below to set up the project on your local machine.

### Setup
- We expect you to have the following installed on your machine to run this project:
  - PHP 8.2+, with Composer
  - Node 20+ (we recommend using NVM)
  - Mysql 8+ (you can use Postgres or other compatible SQL dbms if you want)
  
  Feel free to use docker containers if you're unable to install or use them.

#### Backend:
- Create a .env file and set your database credentials accordingly
- Run `composer install` to install dependencies
- Run `php artisan migrate --seed` to create and seed the database
- Run `php artisan serve` to start the server 


#### Frontend:
- Run `npm install` to install dependencies and then `npm run dev` to start the app


### Assignments
Follow the instructions provided by email to complete the tasks.
If you have any questions or need help with the setup, feel free to reach out.

We're excited to see what you'll build!
