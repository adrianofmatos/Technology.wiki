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

------------------

#Ver depois
>5 && 6
>5 || 6