#2. New Bundle Install
* Criando uma aplicação

> <p>rails new nome da aplicação

* Limpando o Gemfile (instalação minima)

> <p># Bundle edge Rails instead: gem 'rails', github: 'rails/rails'
> <p>gem 'rails', '4.2.5.1'
> <p># Use sqlite3 as the database for Active Record
> <p>gem 'sqlite3'
> <p># Use jquery as the JavaScript library
> <p>gem 'jquery-rails'
> <p># Turbolinks makes following links in your web application faster. Read more: https://github.com/rails/turbolinks
> <p>gem 'turbolinks'
> <p># Build JSON APIs with ease. Read more: https://github.com/rails/jbuilder

<p>--reinstala

> <p>
> <p>bundle install
> <p>

<p>--depois chama o: rails s e chama no navegador: localhost:3000

#Capítulo 3 - Rotas e Controller

* Criar a linha rota em: config/routes.rb

> <p>get "[o nome que queremos para a URL]" => "[nome do Controller]#[nome da página]"