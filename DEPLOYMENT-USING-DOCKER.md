
| :warning: WARNING          |
|:---------------------------|
| I only tested this deployment in **debian** based operating system      |

1.  Clone this project to your system
2.  **[OPTIONAL]** Create Dockerfile with following
    [tutorial](https://www.digitalocean.com/community/tutorials/how-to-set-up-laravel-nginx-and-mysql-with-docker-compose).\
    Because we already have configuration, we can continue.
3. Edit MySQL configuration in docker-compose.yml file
   [link](https://github.com/zarszz/cd-rent-project/blob/c4efaaa60c2d8da9b08b6163535f04336a096f80/docker-compose.yml#L35-L52)
4. Go to project directory and enter following command (in **guest** shell):\
    ```console 
    $~ docker-compose up -d
    ```
5. Enter db inside container :
    ```console
    $~ docker-compose exec db bash
    ```
    now, we are inside container and get the following shell like:
    ```console
    root@dfb759c40a21:/#  
    ```
    
    then, running command below to enter MySQL
    ```console
    root@dfb759c40a21:/# mysql -u root -p
    ```
    
    then, we are in MySQL inside container and get following MySQL shell :
    ```console
    mysql> 
    ```
    
6. Enter php inside container : 
    enter the following command

    ```console
    $~ docker-compose exec app bash
    ```
    
    now, we are in app container shell
    ```console
    www@ec972515b562:/var/www$
    ```
    
    1. Update composer to create vendor folder:
        ```console
         $~ composer update --no-scripts
        ```
    2. Create jwt secret with following command :
        ```console 
         $~ php artisan jwt:secret
        ```
    3. Create seeder and migrate with following command :
        ```console
         $~ php artisan migrate --seed 
        ```
    4. Running unit test with followong command :
        ```console
         $~ ./vendor/bin/phpunit
        ```
    