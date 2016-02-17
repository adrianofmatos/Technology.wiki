
# Apache

<h2>Configurando o httpd.conf</h2>
<p>cd /opt/lampp/etc
<p>sudo gedit httpd.conf &
<p>
<p>Procurar por: # Alias /webpath /full/filesystem/path
<p>  inserir uma alinha abaixo:
<p>  Alias /scholar /home/adriano/educapps
<p>
<p>  Procurar por: "<Directory "/opt/lampp/htdocs">"
<p>  copiar todo o bloco alterando só o caminho.
<p>  Ficando:
<p>"<Directory "/home/adriano/educapps">"
> <p>    #
> <p>    # Possible values for the Options directive are "None", "All",
> <p>    # or any combination of:
> <p>    #   Indexes Includes FollowSymLinks SymLinksifOwnerMatch ExecCGI MultiViews
> <p>    #
> <p>    # Note that "MultiViews" must be named *explicitly* --- "Options All"
> <p>    # doesn't give it to you.
> <p>    #
> <p>    # The Options directive is both complicated and important.  Please see
> <p>    # http://httpd.apache.org/docs/trunk/mod/core.html#options
> <p>    # for more information.
> <p>    #
> <p>    #Options Indexes FollowSymLinks
> <p>    # XAMPP
> <p>    Options Indexes FollowSymLinks ExecCGI Includes

> <p>    #
> <p>    # AllowOverride controls what directives may be placed in .htaccess files.
> <p>    # It can be "All", "None", or any combination of the keywords:
> <p>    #   Options FileInfo AuthConfig Limit
> <p>    #
> <p>    #AllowOverride None
> <p>    # since XAMPP 1.4:
> <p>    AllowOverride All

> <p>    #
> <p>    # Controls who can get stuff from this server.
> <p>    #
> <p>    Require all granted
> <p>"</Directory>"

 