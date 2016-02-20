
# Apache

<h2>Configurando o httpd.conf</h2>
<p>cd /opt/lampp/etc
<p>sudo gedit httpd.conf &
<p>
<![CDATA[
<p>Procurar por: # Alias /webpath /full/filesystem/path
<p>  inserir uma alinha abaixo:
<p>  Alias /scholar /home/adriano/educapps
<p>
<p>  Procurar por: <Directory "/opt/lampp/htdocs">
<p>  copiar todo o bloco alterando só o caminho.
<p>  Ficando:
<p><Directory "/home/adriano/educapps">
<p>    #
<p>    # Possible values for the Options directive are "None", "All",
<p>    # or any combination of:
<p>    #   Indexes Includes FollowSymLinks SymLinksifOwnerMatch ExecCGI MultiViews
<p>    #
<p>    # Note that "MultiViews" must be named *explicitly* --- "Options All"
<p>    # doesn't give it to you.
<p>    #
<p>    # The Options directive is both complicated and important.  Please see
<p>    # http://httpd.apache.org/docs/trunk/mod/core.html#options
<p>    # for more information.
<p>    #
<p>    #Options Indexes FollowSymLinks
<p>    # XAMPP
<p>    Options Indexes FollowSymLinks ExecCGI Includes

<p>    #
<p>    # AllowOverride controls what directives may be placed in .htaccess files.
<p>    # It can be "All", "None", or any combination of the keywords:
<p>    #   Options FileInfo AuthConfig Limit
<p>    #
<p>    #AllowOverride None
<p>    # since XAMPP 1.4:
<p>    AllowOverride All

<p>    #
<p>    # Controls who can get stuff from this server.
<p>    #
<p>    Require all granted
<p></Directory>
]]>

# Git

Ao instalar o Git, um script de ajuda que completa os comandos do Git no terminal é instalado, juntamente com um script que demonstra na linha de comando se estamos em um diretório que é um projeto rastreado pelo Git. Para ativá-los, é necessário modificar o arquivo de perfil do prompt de comando. Normalmente esse arquivo encontra-se na pasta home do usuário e chama-se .bash_profile (em alguns casos .bashrc ou .zshrc).

Caso nenhum dos arquivos citados exista, crie-o; caso exista, adicione as seguintes linhas ao final dele:
> 
> if [ -f /etc/bash_completion.d/git ]; then
>     . /etc/bash_completion.d/git

O processo de criação da chave de segurança é similar em todos os sistemas operacionais: basta abrir o prompt de comando (no caso do Windows, é necessário abrir o Git Bash) e inserir o seguinte comando:

> ssh-keygen -t rsa -C "seu_email@provedor.com"

Pegue a chave pública no arquivo: id_rsa.pub

Agora será necessário realizar o login no http://github.com e seguir para as configurações do seu perfil. Siga "Account Settings", "SSH Public Keys" e "Add Another Key".

Insira na caixa de texto o conteúdo do seu arquivo id_rsa.pub.

## Copiando o projeto do GitHub para sua máquina (Clone)

Vá para a pasta onde vai ficar o projeto e:

git clone git://github.com/xxxxxxx/repositorio.git

Caso queira, é possível que o nome da pasta em seu computador seja diferente. Basta especificar o nome desejado no fim do comando:

git clone git://github.com/[usuario_do_dono_do_repositorio]/curso-git.git meuprojeto 

> fi
> GIT_PS1_SHOWDIRTYSTATE=true

> PS1='\u@\h:\w $(__git_ps1 "(%s)")\$ '


Salve o arquivo. A partir de agora, caso estivermos em uma pasta rastreada pelo Git no prompt de comando, seremos informados. Para ativar as alterações imediatamente, execute o comando source informando o arquivo de perfil que alteramos:

> source ~/.bash_profile

### Controle geral de versões: o comando tag
É o processo de adicionar um marcador, que habitualmente é o número da versão (release).

###visualizar as tags existentes num projeto:
>git tag

###voltar o repositório para alguma Versão:
>git checkout v0.1

###Como saber o que mudou nos arquivos?
>git diff v0.1 v0.2

Para sair Q

###quem realizou as alterações em um arquivo linha
>git blame index.html

##Ciclo básico

###inicializando a pasta
>git init

###Verificando os arquivos que estão sendo mantidos pelo git
>git ls-files

###Verificando o status atual do git
>git status

###Começar a monitorar um arquivo
>git add index.html

###Configurando nome e email
git config user.name "Adriano Falcão"
git config user.email "adrianofalcao@gmail.com"

###Comitando as alterações no repositórios
>git commit -m "Criando o Projeto"

###Gravando alterações nos arquivos já comitados
>git add index.html

###Git interativo
>git add -i

###adicionar ao HEAD todas as alterações que foram realizadas no Working Directory.
>git commit -am 'Mensagem de commit'

###Verificando o LOG
>git log

###Mostra todos os arquivos alterados
>git whatchanged

###Mostra tudo que foi alterado
git whatchanged -p

##3. Sincronização dos dados com o repositório

##Verificando se existe repositório remoto
>git remote

##Setando um repositório remoto
>git remote add origin https://github.com/adrianofmatos/curso-git.git

A sintaxe completa do comando é:
git remote add [alias_do_repositorio] [uri_do_repositorio].

Uma convenção adotada é a utilização do nome do repositório remoto como "origin". No entanto, qualquer outro nome pode ser utilizado. Em seguida, devemos saber também a URI do repositório, que é um caminho único que indica o local onde ele ficará armazenado. O próprio Github, segue uma convenção com relação à URI de seus repositórios, sendo a seguinte:

git@github.com:[nome_do_usuario]/[nome_do_repositorio].git.

Com isso, para o nosso projeto, teremos o seguinte caminho:

git@github.com:[seu_nome_do_usuario]/curso-git.git.

Logo, o comando completo que devemos executar no prompt é:

git remote add origin git@github.com:[seu_nome_de_usuario]/curso-git.git.

Ao executarmos o comando, nenhuma saída é mostrada no prompt.

###Atualizando o repositítório remoto.
git push origin master
--> Observe que o origin é o nome do repósitorio criado no comando anterior. master é o nome da blanch.

##Exemplo Fluxo de utilização do GIt
O exemplo consiste em mandar as alterações:
1o. Verificar as alterações:
>git status

2o. Dar um add
>git add xxx.xx

3o. commitar
>git commit -m 'mensagem'

4o. mandar para o repositório local para o remoto
>git push origin master

##Sincronização com as novas alterações do repositório

git pull origin master

##4. Organização do trabalho com branches 

###verifica qual a branch atual
>git branch

###Criando uma branch
>git branch design

###mudando de branch
git checkout design

