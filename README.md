[![My Skills](https://skillicons.dev/icons?i=php,laravel,mysql,docker,nginx,nodejs,vue,vuetify,nuxtjs)](https://skillicons.dev)

## Passo a passo para rodar o projeto
Clone o projeto e depois acesse a pasta
```sh
cd myAplicationApp/
```


Crie o Arquivo .env
```sh
cp .env.example .env
```


Atualize essas variáveis de ambiente no arquivo .env
```dosini
DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=mysql
DB_DATABASE=mysql
DB_USERNAME=mysql
DB_PASSWORD=mysql
```


Suba os containers do projeto
```sh
docker-compose up -d
```


Acesse o container
```sh
docker-compose exec my_aplication_php bash
```


Instale as dependências do projeto
```sh
composer install
```


Gere a key do projeto Laravel
```sh
php artisan key:generate
```

Rode a migração
```sh
php artisan migrate
```

Rode as seeders de inicialização
```sh
php artisan db:seed --class=DatabaseSeeder
```


Acesse o projeto
[http://localhost](http://localhost)
