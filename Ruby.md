excluindo do git
find . | grep .git | xargs rm -rf

Command

mkdir /path/to/your/project
cd /path/to/your/project
git init
git remote add origin https://adrianofalcao@bitbucket.org/adrianofalcao/saas-project-app.gi

git push -u origin master



# Instalações e atualzações

<p>gem install sqlite3
<p>bundle update
<p>bundle install
<p>

# Sites interessantes
> http://pryrepl.org/<p>
> http://www.jmonteiro.com/aprendaaprogramar/<p>
> http://apidock.com/ruby<p>
> http://ruby-doc.org/<p>
> http://guides.rubyonrails.org/active_support_core_extensions.html<p>
> http://api.rubyonrails.org/<p>
> http://guides.rubyonrails.org/<p>
> https://rubygems.org/gems/rails/versions/4.2.5.1?locale=pt-BR<p>

###Adicionando uma coluna
> rails generate migration AddPasswordToUsers

* Após editar em migrate
> class AddPasswordToUsers < ActiveRecord::Migration<p>
>   def change<p>
>     add_column :users, :password, :string<p>
>   end<p>
> end<p>

* http://edgeguides.rubyonrails.org/active_record_migrations.html
## Devise
* https://github.com/plataformatec/devise

* Gemfile
> gem 'devise'

* Bundle
> bundle install

* Rodar Rails generate
> rails generete devise:install

* Adicione o device ao Model
> rails generate devise User

* Rode o migrate
> rake db:migrate

* Ajuste o ambiente para envio dos e-mails
> config/enviroments:
> development: config.action_controller.default_url_options = { host: 'localhost', port: 3000 }

* Colocando nos controller que devem ser autenticados
> before_action :authenticate_user!

* verificar as rotas
> https://sistemas-adrianofmatos.c9users.io/rails/info/routes

* Customizar as Views
> vá em: /config/initializers/devise.rb
> procure e descomente: config.scoped_views = true
> rails generate devise:views users

##Controle de acesso
* Vamos criar um crontoller para os controles o grupo admin e usuário_normal
> rails g controller ControlUsers index

###Usando o Active Record Enum
> http://edgeapi.rubyonrails.org/classes/ActiveRecord/Enum.html

##Adicionando um Campo (parar o servidor)
> rails g migration AddRoleToUsers

##Pundit
> gem 'pundit'

* Acrescentar no ApplicationController

> class ApplicationController < ActionController::Base<p>
> include Pundit<p>

* Criando alguns formulários
> rails g pundit:install

* Criando a política para o model User
> rails g pundit:policy user

##Criando References

* Criando junto com o model
> rails generate scaffold Product name AdminUser:references <p>

* Seleção para dados valorados 
> http://api.rubyonrails.org/classes/ActionView/Helpers/FormOptionsHelper.html<p>
> select("post", "category", Post::CATEGORIES, {include_blank: true})<p>
> select("child", "sex", ['Masculino','Feminino'], {include_blank: true})<p>
> select("child", "sex", %w(Masculino Feminino)<p>
> select("child", "sex",
         options_for_select([["Masculino", "M"], ["Feminino", "F"]], @child.sex), 
         {include_blank: true})<p>
> f.select(:sex,
         options_for_select([["Masculino", "M"], ["Feminino", "F"]], @child.sex), 
         {include_blank: true})<p>

* Seleção dados pai (Dados que vem do banco)
> No controller<p>
> @fathers = Father.all<p>
> Na view<p>
> f.collection_select(:father_id, @fathers, :id, :name, include_blank: true)<p>

###Active Admin

> rails g active_admin:resource Product<p>
> rails generate active_admin:resource Address<p>

###dbconsole

> .tables

> PRAGMA table_info(eventos);

> .quit


<p>
gem install pry<p>
gem install pry-require_relative<p>
pry<p>


# Gerar alicerce da aplicação:

>  rails new colchonet

##Ambientes existentes no rails:

* development
* test
* production

##Variável de ambiente RAILS_ENV

* Determinar em qual ambiente o Rails irá executar:

>RAILS_ENV=production rake db:create

* Como saber em qual ambiente está sendo executado o rails (Console):

> Rails.env<p>
> Rails.env.production?<p>
> Rails.env.development?<p>

##Script Geração de Template

> rails generate scaffold room title location description:text<p>
> rake db:create<p>
> rake db:migrate<p>

> rake db:create db:migrate

* Caso seja necessário desfazer:

> rails d scaffold rooms<p>

* Todos os comandos do RAKE:
> <p>rake -T 

* Atalhos para o comando Rails: <p>

> rails c  = rails console <p>
> rails s  = rails server <p>
> rails g  = rails generate <p>
> rails db = rails dbconsole<p>
<p>

###Entrando em modo sandbox (rolback ao sair ctrl d ou exit no rails c)

> rails console --sandbox <p>
<p>
> User.create email: 'adrianofalcao@gmail.com'
<p>
* Criando o modelo de user:

> rails generate model user full_name email password location obs:text
<p>
<p>Get code into Bitbucket fast using the command line
<p>Command line
<p>I'm starting from scratch
<p>Set up your local directory

<p>Set up Git on your machine if you haven't already.

<p>mkdir /path/to/your/project
<p>cd /path/to/your/project
<p>git init
<p>git remote add origin https://adrianofalcao@bitbucket.org/adrianofalcao/lara-app.git

<p>Create your first file, commit, and push

<p>echo "Adriano Falcão de Matos" >> contributors.txt
<p>git add contributors.txt
<p>git commit -m 'Initial commit with contributors'
<p>git push -u origin master

<p>
subistituir no index<p>
td>
            <%= link_to edit_ed_curso_path(ed_curso) do %>
            <span class="glyphicon glyphicon glyphicon-pencil" aria-hidden="true"></span>
            <% end %>
          </td>
          <td>
            <%= link_to ed_curso, method: :delete, data: { confirm: 'Tem certeza?' }  do %>
            <span class="glyphicon glyphicon glyphicon glyphicon-trash" aria-hidden="true"></span>
            <% end %>
          </td>

Substituir _form
<%= simple_form_for(@ed_curso) do |f| %>

  <div class="form-inputs">
    <%= f.input :nome %>
    <%= f.input :ementa %>
    <%= f.association :ed_escola, :label_method => lambda { |owner| "#{owner.nome}" }  %>
  </div>

  <div class="form-actions">
    <%= f.button :submit, value: "Salvar" %>
    <%= link_to 'Cancelar', ed_cursos_path, class: "btn btn-default" %>
  </div>

<% end %>

------------------------------------
<p>
https://bitbucket.org/<p>
https://github.com/railsapps/rails-bootstrap<p>
git clone git://github.com/RailsApps/rails-bootstrap.git<p>
rails new admapp -m https://raw.github.com/RailsApps/rails-composer/master/composer.rb<p>
<p>
vai na pasta<p>
bundle install<p>
rake db:create<p>
rake db:migrate<p>

rails g scaffold EdEscola nome<p>
rake db:migrate<p>

rails g scaffold EdCurso nome ed_escola:references<p>
rake db:migrate<p>

rails g scaffold EdTurma nome ed_curso:references<p> 
rake db:migrate <p>
<p>

------------------------------------
<p>

Vamos usar:
* Nitrous or cloud9 or Koding
* Heroku
* Github
* Stripe

## Rbenv

###Descobrindo as versões disponiveis no rbenv
>rbenv versions

###Descobrindo as versões atual no rbenv
>rbenv version

###mudar global
>rbenv global 2.2.1

###startar o servidor
>rails s -b 0.0.0.0

###Apendendo mais sobre linux
>http://cli.learncodethehardway.org/book/

###Excluido pasta com arquivos dentro
>rm -rf ruby_projects
➜  code

###Exemplo de métodos

def hello(anything)
  puts anything
  puts "hello world!"
end

hello "My name is Adriano"

###Exemplo de método
def multiply (first_number, decond_number)
  first_number.to_f * decond_number.to_f
end

def divide (first_number, decond_number)
  first_number.to_f / decond_number.to_f
end

def subtract (first_number, decond_number)
  first_number.to_f - decond_number.to_f
end

def mod (first_number, decond_number)
  first_number.to_f % decond_number.to_f
end

puts "What do you wnt to do? ') Multiply 2) divide 3) subtract 4) find remanider"
prompt = gets.chomp

puts "Enter in your first number"
first_number = gets.chomp

puts "Enter in your second number"
second_number = gets.chomp

if prompt == '1'
  puts "you have chosen to multiply #{first_number} with #{second_number}"
  result = multiply(first_number,second_number)
elsif prompt == '2'
  puts "you have chosen to divide #{first_number} with #{second_number}"
  result = divide(first_number,second_number)
elsif prompt == '3'
  puts "you have chosen to subtract #{first_number} with #{second_number}"
  result = subtract(first_number,second_number)
elsif prompt == '4'
  puts "you have chosen find the remainder #{first_number} with #{second_number}"
  result = mod(first_number,second_number)
end

puts result

##irb

###interpolação

<p>só funciona em aspas dupla

<p>irb(main):001:0> first_name = "Mashir"
<p>=> "Mashir"

<p>irb(main):007:0> "My name is #{first_name}"
<p>=> "My name is Mashir"

>irb(main):010:0> first_name.length
>=> 6

###escape
>/ /

###impar e par

22.odd?

22.even?

###Casas decimasis

22.to_f

###Randômico
>rand
>ou
>rand(10)

###conversão para inteiro
>"12".to_i

###conversão para string
>12.to_s

###copia n vezes a string
>a = "Adriano"
>a * 2

###loop de execução bloco de código
20.times { puts 10}


###diferençs entre empty e nil
>"".empty?
>"".nil?

###Exemplos

`puts "Entre com seu primeiro nome!"`
`first_name = gets.chomp`

`puts "Entre com o seu segundo nome"`
`last_name = gets.chomp`
`puts "Welcome to the analyzr program #{first_name} #{last_name}"`
`puts "Yours first name has #{first_name.length} chacaracter in it"`
`puts "Your last name has #{last_name.length} character in it"`
`full_name = first_name + " " + last_name`
`puts "Your name in reverse reads #{full_name.reverse}"`

`ruby playground.rb`

###Vetor
#no irb
>a=[1,2,3,"bob",[0,1,2]]
>a.include?("bob")
>a.reverse
>a
>a.reverse! ##grava a ordem
>a
>a.shuffle #embaralha
>a.shuffle! #embaralha e mantem

>(0..25).to_a #cria um vetor com 26 elementos
>(0..99).to_a.shuffle!
>z= (0..10).to_a
>z
>z << 25
>z puch(45)
>z.unshift("Bom") # acrescenta no inicio do vetoe
>z[0]
>z.pop #remove do final
>z.uniq #retira as duplicidades
>z.uniq! #retira as duplicidades e mantêm
>
>y = (0..99).to_a.shuffle!
>y
>y.each {|i| puts i}
>
>for number in y
>puts "hi"+number.to_s
>end

irb(main):023:0> p = ["my","name","is","Mashur"]
=> ["my", "name", "is", "Mashur"]
irb(main):024:0> p.join
=> "mynameisMashur"
irb(main):025:0> p.join('-')
=> "my-name-is-Mashur"
irb(main):026:0> p.join(' ')
=> "my name is Mashur"
irb(main):027:0>

#Hashes
`irb(main):001:0> my_details = {'name' => 'mashur', 'favcor' => 'red'}`
`=> {"name"=>"mashur", "favcor"=>"red"}`
`irb(main):002:0> my_details`
`=> {"name"=>"mashur", "favcor"=>"red"}`
`irb(main):003:0> myhash = {a: 1, b: 2, c:3}`
`=> {:a=>1, :b=>2, :c=>3}`
`irb(main):004:0> myhash`
`=> {:a=>1, :b=>2, :c=>3}`
`irb(main):005:0> myhash[:c]`
`=> 3`
`irb(main):006:0> puts myhash[:c]`
`3`
`=> nil`
`irb(main):007:0> myhash[:d] = 7`
`=> 7`
`irb(main):008:0> myhash`
`=> {:a=>1, :b=>2, :c=>3, :d=>7}`
`irb(main):009:0> myhash[:name] = "manshur"`
`=> "manshur"`
`irb(main):010:0> myhash`
`=> {:a=>1, :b=>2, :c=>3, :d=>7, :name=>"manshur"}`
`irb(main):011:0> myhash.delete(:b)`
`=> 2`
`irb(main):012:0> myhash`
`=> {:a=>1, :c=>3, :d=>7, :name=>"manshur"}`
`irb(main):013:0>`

`irb(main):016:0> numbers = {a: 1, b:2, c:3, d:4, e:5, f:10}`
`=> {:a=>1, :b=>2, :c=>3, :d=>4, :e=>5, :f=>10}`
`irb(main):017:0> numbers.each {|k,v| puts v}`
`1`
`2`
`3`
`4`
`5`
`10`
`=> {:a=>1, :b=>2, :c=>3, :d=>4, :e=>5, :f=>10}`
`irb(main):018:0>`

`irb(main):018:0> numbers.each {|k,v| puts "The key #{k} and value is #{v}"}`
`The key a and value is 1`
`The key b and value is 2`
`The key c and value is 3`
`The key d and value is 4`
`The key e and value is 5`
`The key f and value is 10`
`=> {:a=>1, :b=>2, :c=>3, :d=>4, :e=>5, :f=>10}`
`irb(main):019:0>`
`irb(main):019:0> numbers.each {|k,v| numbers.delete(k) if v > 3}`
`=> {:a=>1, :b=>2, :c=>3}`
`irb(main):020:0> numbers`
`=> {:a=>1, :b=>2, :c=>3}`
`irb(main):021:0>`
`irb(main):025:0> numbers[:e] = 9`
`=> 9`
`irb(main):026:0> numbers[:d] = 5`
`=> 5`
`irb(main):027:0> numbers.select { |k,v| v.odd?}`
`=> {:a=>1, :c=>3, :d=>5, :e=>9}`
`irb(main):028:0> numbers`
`=> {:a=>1, :b=>2, :c=>3, :d=>5, :e=>9}`
`irb(main):029:0>`

#Style
>https://github.com/bbatsov/ruby-style-guide

###Exemple
> ruby homework_project.rb
> dial_book = {
>   'Rio de Janeiro' => '21',
>   'São Paulo' => '11',
>   'Curitiba' => '41',
>   'Salvador' => '71',
>   'Santos' => '13'
>   }

> def get_city_names(somehash)
>   somehash.each { |k,v| puts k}
> end

> def get_area_code(somehash, key)
>   somehash[key]
> end

> loop do

>   puts "do you want to lookup an area code baases on a city name? <y/n> "

>   answer = gets.chomp

>   if answer != "y"
>     break
>   end

>   puts "which city do you want a area code for?"
>   get_city_names(dial_book)

>   puts "enter your selection"
>   prompt = gets.chomp

>   if dial_book.include?(prompt)
>     puts "the area code for #{prompt} is #{get_area_code(dial_book,prompt)}"
>   else
>     puts "you entered a invalida city name"
>   end
> end

## Introduction Objects
###Exemplo 1

> class User

>   attr_accessor :name, :email
>   def initialize(name, email)
>     @name = name
>     @email = email
>   end

>   def run
>     puts "Hey I'm running"
>   end

>   def get_name
>     @name
>   end

>   def set_name=(name)
>     @name = name
>   end
> end

> user = User.new("Adriano", "adrianofalcao@hotmail.com")
> puts "My userś name is #{user.name} and his email is #{user.email}"
> user.name = "David"
> user.email = "david@gmail.com"
> puts "My user's new is #{user.name} and his email is #{user.email}"

##herança e classes

> module Destructable
>   def destroy(anyobject)
>     puts "Y wil destrou bject"
>   end
> end

> class User
>   include Destructable
>   attr_accessor :name, :email
>   def initialize(name, email)
>     @name = name
>     @email = email
>   end

>   def run
>     puts "Hey I'm running"
>   end

>   def self.identify_yourself
>     puts "I am a class of the method"
>   end

>   def get_name
>     @name
>   end

>   def set_name=(name)
>     @name = name
>   end
> end

> class Buyer < User
>   def run
>     puts "Hey I'm not nunniung"
>   end

> end

> class Seller < User

> end

> class Admin < User

> end

> user = User.new("mashow","mashur@gmail.com")
> user.destroy("myname")

> user = User.new("Adriano", "adrianofalcao@hotmail.com")
> puts "My userś name is #{user.name} and his email is #{user.email}"
> user.name = "David"
> user.email = "david@gmail.com"
> puts "My user's new is #{user.name} and his email is #{user.email}"

> buyer1 = Buyer.new("Jon ddd", "joao@gmail.com")
> buyer1.run

> seller1 = Seller.new("Pedro", "joao@gmail.com")
> seller1.run

> admin1 = Admin.new("Rodrigo Suzart", "rodrigo@gmail.com")
> admin1.run

> puts Buyer.ancestors

> User.identify_yourself

------------------

# Ver depois
> 5 && 6
> 5 || 6

# Rails

> devise
> bootstrap
> gem 'bootstrap-sass','~> 3.3.5'
> gem 'sass-rails', '>= 3.2'
> https://github.com/twbs/bootstrap-sass
> https://rubygems.org/


> Rails overview:
> guides.rubyonrails.org
> rubyonrails.org
> weblog.rubyonrails.org
> Creator of Rails: David Heinemeier Hansson
> david.heinemeierhansson.com
> Ruby meetups:
> ruby.meetup.com
> Code repository:
> github.com
> Devise gem code repository:
> github.com/plataformatec/devise
> Gems for ruby and ruby on rails:
> rubygems.org
> Bootstrap gem code repository:
> github.com/twbs/bootstrap-sass

##Criando uma aplicação em rails

> rails new teste_app
> Verificando se existe rotas
> rake routes
>
> dentro do arquivo config/routes.rb
> get 'welcome/home', to: 'welcome#home'
>

> rails server -b 0.0.0.0

##Seção: 3 - Introduction to Ruby on Rails

###Exercício aula 48

> Step 1: Ensure you are in the code/rails_projects directory and not in an existing rails application directory like code/rails_projects/test_app

> Step 2: Create a new rails application using the command ->

> rails new alpha-blog

> Step 3: Change directory into the new application using ->

> cd alpha-blog

> Step 4: Run the rails server using the command ->

> rails s -b 0.0.0.0

> Step 5: Preview the application and ensure the Rails welcome page shows up by clicking on preview and then Port 3000 (Default) on the top menu of your nitrous IDE

> Step 6: Append a /pages/home to the URL and you'll receive a routing error

> Step 7: Go to config/routes.rb file and add the following two routes ->

> get 'pages/home', to: 'pages#home'

> get 'pages/about', to: 'pages#about'

> Step 8: Now if you reload the page after saving the routes file you'll receive uninitialized constant pages controller error

> Step 9: Under app/controllers create a pages_controller.rb file by right clicking on controllers folder and selecting the 'New File' option

> Step 10: Fill in the pages_controller.rb file with the following code:

> class PagesController < ApplicationController

> def home

> end

> def about

> end

> end

> Step 11: Now if you reload any of the pages you'll get a missing template error, so create a folder under views called pages (right click on the views folder and select 'New Folder')

> Step 12: Under pages folder, create two files named home.html.erb and about.html.erb

> Step 13: Fill in these two files with HTML code

> Step 14: To upload an image to your app that you want to reference in your code, go to app/assets/images and right click on images, then select the upload files to images option. Select the image you want to upload. Once uploaded check the images folder and note the name of your file (for example profileimage.png). Then to show this image in your HTML page and to link it to another page, put in the following code (this is if the file you're referencing is profileimage.png) ->

> <%= link_to image_tag('profileimage.png'), 'www.mashrurhossain.com' %>

> The image tag is for the image, and the link_to turns the image to a link and then you provide the link you want it to go to after the comma

> If you simply want to display an image without a link, put in the following code ->

> <%= image_tag 'profileimage.png' %>

> Step 15: Now if you go to either the pages/home or pages/about link (appended to your nitrous preview page URL) you will get the home and/or about pages

> Step 16: Enter in the path to the about page in the home.html.erb and the homepage in the about.html.erb pages as below ->

> In the home.html.erb page

> <%= link_to 'About', pages_about_path %>

> In the about.html.erb page

> <%= link_to 'Home', pages_home_path %>

> Ensure you have the appropriate links by checking with rake routes

> Step 17: Click the links in the refreshed browser pages to ensure they work

###Aula 49: Root Rute, Git and version control

> <p>➜  alpha-blog  git --version
> <p>git version 1.9.1
> <p>➜  alpha-blog  git config --global user.name
> <p>➜  alpha-blog  git config --global user.name "Adriano Falcão"
> <p>➜  alpha-blog  git config --global user.email "adrianofalcao@gmail.com"
> <p>➜  alpha-blog

> <p>git config
> <p>git config --l
> <p>
> <p>git init
> <p>git add -A
> <p>git commit -m "Create Rails Application and setup home and about pages"
> <p>rm -rf config
> <p>rails server -b 0.0.0.0
> <p>git checkout -f


###Aula 51: Root Rute, Git and version control

> <p> cat ~/.ssh/id_rsa.pub
> <p> When creating github repo for application ensure you click the SSH button then push existing repo:
> <p> Selecionar SSH no github e depois seguir o passo a passo que ele coloca:
> <p> git remote add origin git@github.com:adrianofmatos/alpha-blog.git
> <p> git push -u origin master # Remember you only need to use this command the first time
> <p> To view remotes setup in your environment (from your app directory):
> <p> git remote -v
> <p> For future pushes to repository:
> <p> git push
> <p> To deploy app to production, we'll use heroku in this course, link to heroku:
> <p> www.heroku.com

###Aula 53: Product Deploy!

<p> `Prepartion for heroku deploy:`
<p> `- Remove sqlite3 gem from top of application to within group :development, :test do block`
<p>`- Create a group production ->`
<p>`group :production do`
<p>`gem 'pg'`
<p>`gem 'rails_12factor'`
<p>`end`
<p>`- Save Gemfile`
<p> # to update Gemfile.lock file -->
<p>`- Run bundle install --without production`
<p>`- Commit your changes to git repo ->`
<p>`git add -A`
<p>`git commit -m "Make app production ready"`
<p>`Command to install heroku toolbelt to your nitrous environment:`
<p>`wget -qO- https://toolbelt.heroku.com/install-ubuntu.sh | sh`
<p>`Check heroku:`
<p>`heroku -v`
<p>`heroku version`
<p>`heroku # for list of common heroku commands`
<p>`From your app directory:`
<p>`To login to your heroku account from your nitrous env ->`
<p>`heroku login`
<p>`To add your SSH key to your heroku account so you don't have to use username and password everytime ->`
<p>`heroku keys:add`
<p>`To create a new production version of your app hosted in heroku ->`
<p>`heroku create`
<p>`To push your application code to heroku (deploy your app) ->`
<p>`git push heroku master`
<p>`Ensure you have committed all your local changes to your git repo prior to pushing to heroku by checking git <p>status`
<p>`To change the name of your application ->`
<p>`heroku rename newnameofyourapp`
<p>`replace newnameofyourapp above with the name you'd like to give your app`
<p>`Your app will then be accessible from the following browser URL ->`
<p>`newnameofyourapp.herokuapp.com`

###Aula 55: scaffold
>
> <p>rails generate scaffold Article title:string description:text
> <p>rake db:migrate
> <p>rake routes
> <p>rails server -b 0.0.0.0
> <p>rake routes | grep articles

##Seção: 4 - CRUD Operations in Ruby on Rails

###Aula 58

> <p>Model name --> Singular, First letter Uppercase : Article
> <p>Table name --> Plural, lower case of model name : articles
> <p>Model name filename --> All lowercase but singular: article.rb
> <p>Controller name --> plural of model so: articles_controller.rb 

> <p>rails generate migration create_articles
> <p>vai em migration e cria um campo
> <p>rake db:migrate
> <p>rails generate migration add_description_to_articles

Model name: Article, class: Article -> Capitalized A and singular
File name: article.rb -> singular and all lowercase
Controller file name: articles_controller.rb, class: ArticlesController -> camel case class name, snake case file name both plural
Views folder: articles
Table name: articles -> plural of model
Model name: User, class: User -> Capitalized U and singular
File name: user.rb -> singular and all lowercase
Controller file name: users_controller.rb, class: UsersController -> camel case class name, snake case file name both plural
Views folder: users
Table name: users -> plural of model
To generate a migration to create a table (in this example articles):
rails generate migration create_articles
To add attributes for the table in the migration file, add the following inside create_table block:
t.string :title
t.text :description
t.timestamps
To run the migration file and create the articles table:
rake db:migrate
OR
bundle exec rake db:migrate
To rollback a migration (undo the last migration):
rake db:rollback
To add a column (example: created_at column) to the articles table:
rails generate migration add_created_at_to_articles
Then within the def change method in the migration file:
add_column :articles, :created_at, :datetime
To add a different column (example: name) to a users table:
rails generate migration add_name_to_users
Then within the def change method in the migration file:
add_column :users, :name, :string
In the above two adding column methods, the first argument is the name of the table, second is the attribute name and third is the type
To create a model file for Article:
- In the app/models folder create a file called article.rb
- Fill it in with the following ->
class Article < ActiveRecord::Base
end
To start the rails console:
rails console
To test connection to the articles table:
Article.all # classname.all will list all the articles in the articles table
Then simply type in Article (classname) to view the attributes
To create a new article with attributes title and description:
article = Article.new(title: "This is a test title", description: "This is a test description")
article.save
OR
article = Article.new
article.title = "This is a test title"
article.description = "This is a test description"
article.save
Another method to do the same:
article = Article.create(title: "This is a test title", description: "This is a test description") # This will hit the table right away without needing the article.save line

###Aula 60
To find an article with id 2 and edit it's title:
article = Article.find(2) # Here assumption is article with id of 2 was being looked for
article.title = "This is an edited title"
article.save
To delete an article, example with id 5:
article = Article.find(5)
article.destroy
To add validations presence and length validations to article model for title and description:
class Article < ActiveRecord::Base
validates :title, presence: true, length: {minimum: 3, maximum: 50}
validates :description, presence: true, length: {minimum: 10, maximum: 300}
end
To find errors in article object while saving (if it's rolled back):
article.errors.any?
article.errors.full_messages

###Aula 62

In the config/routes.rb file add the following line to add all the routes for articles:
resources :articles
This will add the following routes:
routes path HTTP verb link controller#action
articles index articles GET /articles articles#index
new article new_article GET /articles/new articles#new
create article POST /articles articles#create
edit article edit_article GET /articles/:id articles#edit
update article PATCH /articles/:id articles#update
show article article GET /articles/:id articles#show
delete article DELETE /articles/:id articles#destroy
To create articles controller with a new action, under app/controllers create a file named articles_controller.rb (snake case):
class ArticlesController < ApplicationController
def new
@article = Article.new
end
end
To create a view, under app/views create a folder named articles and within it create a file named new.html.erb then fill in the following:
<h1>Create an article</h1>
<%= form_for @article do |f| %>
<p>
<%= f.label :title %><br/>
<%= f.text_field :title %>
</p>
<p>
<%= f.label :description %><br/>
<%= f.text_area :description %>
</p>
<p>
<%= f.submit %>
</p>
<% end %>
Create action and private article_params method for string parameters in the articles controller (Note: This is not complete):
def create
@article = Article.new(article_params)
@article.save
redirect_to article_path(@article)
end
private
def article_params
params.require(:article).permit(:title, :description)
end

###Aula 64
Completed create action in articles controller:
def create
@article = Article.new(article_params)
if @article.save
flash[:notice] = "Article was successfully created"
redirect_to article_path(@article)
else
render 'new'
end
end
Flash message code added to application.html.erb under app/views/layouts folder (right under <body> and above <%= yield %>:
<% flash.each do |name, msg| %>
<ul>
<li><%= msg %></li>
</ul>
<% end %>
Code added to display errors in the new.html.erb template under app/views/articles folder:
<% if @article.errors.any? %>
<h2>The following errors prevented the article from getting created</h2>
<ul>
<% @article.errors.full_messages.each do |msg| %>
<li><%= msg %></li>
<% end %>
</ul>
<% end %>
To create the show action, add the following show method to articles_controller.rb file:
def show
@article = Article.find(params[:id])
end
To create the show view, add a show.html.erb file under the app/views/articles folder and fill in the code:
<h1>Showing selected article</h1>
<p>
Title: <%= @article.title %>
</p>
<p>
Description: <%= @article.description %>
</p>
###Aula 66
Route for editing articles takes the form ->
/articles/:id/edit
Edit action in the articles controller:
def edit
@article = Article.find(params[:id])
end
Update action in the articles controller:
def update
@article = Article.find(params[:id])
if @article.update(article_params)
flash[:notice] = "Article was successfully updated"
redirect_to article_path(@article)
else
render 'edit'
end
end
To create edit template, create a file named edit.html.erb under the app/views/articles folder and fill in the following code:
<h1>Edit existing article</h1>
<% if @article.errors.any? %>
<h2>The following errors prevented the article from getting created</h2>
<ul>
<% @article.errors.full_messages.each do |msg| %>
<li><%= msg %></li>
<% end %>
</ul>
<% end %>
<%= form_for @article do |f| %>
<p>
<%= f.label :title %><br/>
<%= f.text_field :title %>
</p>
<p>
<%= f.label :description %><br/>
<%= f.text_area :description %>
</p>
<p>
<%= f.submit %>
</p>
<% end %>

###Aula 68

To create listings index first add the index action to acticles controller:
def index
@articles = Article.all
end
Create the view file index.html.erb under app/views/articles folder:
<h1>Listing all articles</h1>
<p>
<%= link_to "Create new article", new_article_path %>
</p>
<table>
<tr>
<th>Title</th>
<th>Description</th>
</tr>
<% @articles.each do |article| %>
<tr>
<td><%= article.title %></td>
<td><%= article.description %></td>
<td><%= link_to 'Edit', edit_article_path(article) %></td>
<td><%= link_to 'Show', article_path(article) %></td>
</tr>
<% end %>
</table>
Then update the views with links ->
show.html.erb:
<h1>Showing selected article</h1>
<p>
Title: <%= @article.title %>
</p>
<p>
Description: <%= @article.description %>
</p>
<%= link_to "Edit this article", edit_article_path(@article) %> |
<%= link_to "Back to articles listing", articles_path %>
Add the back to articles listing path to the bottom of both new.html.erb and edit.html.erb pages:
<%= link_to "Back to articles listing", articles_path %>

###Página 70
Add this link to the homepage (root route) so you can access the blog from the homepage:
<%= link_to "Alpha Blog", articles_path %>
Under app/views/layouts folder create a _messages.html.erb file (messages partial) and remove the following code from application.html.erb to this file:
<% flash.each do |name, msg| %>
<ul>
<li><%= msg %></li>
</ul>
<% end %>
In place of this code in the application.html.erb add the following code:
<%= render 'layouts/messages' %>
Create a file under app/views/articles folder called _form.html.erb and fill it in with the following code (copied from the new or edit.html.erb page):
<% if @article.errors.any? %>
<h2>The following errors prevented the article from getting created</h2>
<ul>
<% @article.errors.full_messages.each do |msg| %>
<li><%= msg %></li>
<% end %>
</ul>
<% end %>
<%= form_for @article do |f| %>
<p>
<%= f.label :title %><br/>
<%= f.text_field :title %>
</p>
<p>
<%= f.label :description %><br/>
<%= f.text_area :description %>
</p>
<p>
<%= f.submit %>
</p>
<% end %>
<%= link_to "Back to articles listing", articles_path %>
Then remove the code above from both new.html.erb and edit.html.erb files and in it's place add the following code:
<%= render 'form' %>
To add the destroy method, first add the following to the articles controller:
def destroy
@article = Article.find(params[:id])
@article.destroy
flash[:notice] = "Article was successfully deleted"
redirect_to articles_path
end
Then in the index.html.erb (listings page) add the following link as one of the <td> items under the show article link:
<td><%= link_to 'Delete', article_path(article), method: :delete, data: {confirm: "Are you sure?"} %></td>