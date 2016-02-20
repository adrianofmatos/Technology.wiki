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

###diferençs entre empty e nil
>"".empty?
>"".nil?
