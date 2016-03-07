#1 Teste
curl -H "Accept: application/json" -u qa-adapter-oxenhubqa:@Cc0@YI3@@ https://adapter.waldev.com.br/ws/seller/307696/catalog/offers
<p>
###Atualizando o console
> rails c
> reload!
<p>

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

* Criar o arquivo app/views/index.html e acrencentar essa informação no arquivo de rota em: config/routes.rb

> <p>get "[o nome que queremos para a URL]" => "[nome do Controller]#[nome da página]"

* Porém, ainda não é o suficiente para a URL funcionar. O navegador acusará que não existe ProdutosController. Não basta mapear a rota, devemos dizer para o Rails que "produtos" é um Controller. Voltando ao terminal devemos gerá-lo fazendo:

* Antes de gerar o controle pode ver as rots disoníveis com o comando: rake routes

> <p>rails generate controller produtos

* Será criada mais uma série de diretórios, sendo um deles o diretório "produtos" dentro de "views". Como a página "index" será controlada pelo "produtos", a movemos para esta pasta.
![Rotas e controller](https://s3.amazonaws.com/caelum-online-public/Ruby+on+rails+4/ror4_3_1.png)

#Capítulo 4 - Migrations

##rake - Infraestrutura do banco

* Criar o banco 1 - Coisa

> <p>rake db:create

* Criar a tabela (como estamos tratando do modelo deverá ser informado no singular e em minusculo)

> <p>rails generate model produto nome descricao:text quantidade:integer preco:decimal

* Depois só chamar o migrate para refletir no banco

> <p>rake db:migrate

* Logar no banco para verificar

> <p>rails dbconsole
> <p>.tables #verifica todos os nomes das tabelas na base
> <p>.schema produtos #ver o schema dos produtos

* Console. Abre com as classes do projetos carregadas (melhor);

> <p>rails console
Parei em 12:59 

##Criado um modelo

* Criando um modelo de produto: --> No sińgular, pois representa um ínico produto.

> <p> rails generate model produto nome descricao:text quantidade:integer preco:decimal

* Após rodar o migrate.

> <p> rake db:migrate

* Verificando se aplicou no ambiente com o: rails dbconsole

> <p> .tables
> <p> .schema produtos

* Utilizando o "rails console", a diferença entre ele e o dbconsole é que ele sobe as classes da aplicação;
* Vamos inserir utilizando a classe "Produto", observar que a primeira letra em maíusco e no singular. Essa classe foi criada quando geramos o model

> <p> bigbang = Produto.new
> <p> bigbang.nome = "Camiseta do Big Bang Teory"
> <p> bigbang.descricao = "Camiseta super bacana do BBT"
> <p> bigbang.quantidade = 10
> <p> bigbang.preco = 70
> <p> p bigbang
> <p> bigbang
> <p> bigbang.save
> <p> gastronomia = Produto.create nome: 'Camiseta de Gastronomia', descricao: 'Camiseta super bacana gourmet', quantidade: 8, preco: 37.66
> <p> todos = Produto.all
> <p> todos.size
> <p> todos[0].nome
> <p> todos[1].nome

#5. Controller Order Limit

> <p> @todos = Produto.order :nome 

* O "@" serve para dizer que a variável é de instância e estará disponível para visualização em todo o site. No index ela deve ter o mesmo nome que no controller (mudamos para melhor especificar):

#7. Bootstrap e root url

* Instalar as gem's em gfile

> <p> gem 'twitter-bootstrap-rails'
> <p> buldle install
> <p> rails generate bootstrap:install static
> <p> rails s

#8. Layouts

* http://api.rubyonrails.org/
* http://getbootstrap.com/css/

##Permissões
* Do jeito que está, corremos o risco de alguma pessoa mal intencionada mudar o código do formulário e passar parâmetros que não deveriam existir. O problema está no permit! dentro do controller, que libera a inserção de quaisquer atributos. O que vamos fazer é uma whitelist:

> <p> def create
> <p>     valores = params.require(:produto).permit :nome, :preco, :descricao, :quantidade
> <p>     produto = Produto.create valores
> <p> end

<p>Agora só serão aceitos os parâmetros passados.

#13. Permit e Relacionamento

###Scaffold

> <p> rails g scaffold Departamento nome
> <p> rake db:migrate

* O departamento deve ter uma id que fará essa relação com o produto, ou seja, na tabela de produtos, o departamento deverá aparecer referenciado. Vamos gerar uma nova migração. Existe uma convenção para gerar o SQL da tabela já configurado:

> <p> rails generate migration add_departamento_id_to_produto departamento_id:integer
> <p> rake db:migrate
