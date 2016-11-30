# Desenvolva sua primeira aplicação



## Introdução: Conhecendo as ferramentas

* Editores de texto: Sublime Text, Komodo Edit, Vim, Emacs e Gedit são alguns exemplos de editores de texto que você poderá usar para escrever códigos e editar arquivos.
* Terminal (conhecido como Command Prompt em Windows): é a interface onde você vai iniciar o servidor Rails e executar comandos.
* Navegador (web browser) (Firefox, Safari, Chrome): para visualizar sua aplicação.

## Passo 1: Criando a aplicação
 
Vamos criar uma aplicação Rails denominada railsgirls.

Para começar vamos abrir o terminal:

* Mac OS X: Abra Spotlight, digite Terminal e clique na aplicação Terminal.
* Windows: Clique Start e procure Command Prompt clique Command Prompt with Ruby on Rails.
* Linux (Ubuntu): Procure por Terminal no dash e clique Terminal.

Em seguida digite os comandos mostrados a seguir no terminal:

```
mkdir projects
cd projects
rails new railsgirls
cd railsgirls
rails server
```

Abra _http://localhost:3000_ no seu navegador.

Pressione **CTRL-C** no terminal para sair do servidor.

## Passo 2: Criar Idea scaffold

Vamos usar uma funcionalidade do Rails denominada **scaffold** para criar um ponto de partida que nos permitirá listar, adicionar, remover, editar e ver as "coisas", no nosso caso ideas.

```
rails generate scaffold idea name:string description:text picture:string
rake db:migrate
rails server
```

Abra _http://localhost:3000/ideas_ no seu navegador.

## Passo 3: Design

Nossa app apresenta um design bem pobre por enquanto. Vamos providenciar melhorias nesse visual. Vamos usar o projeto **[Twitter Bootstrap](http://getbootstrap.com/)** para estilizar de uma maneira fácil nossa app.

Abra `app/views/layouts/application.html.erb` no seu editor de texto e acima da linha:

```
<%= stylesheet_link_tag "application" %>
```

acrescente o seguinte:

```
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
```

agora substitua:

```
<%= yield %>
```
por:

```
<div class="container">
  <%= yield %>
</div>
```

Vamos criar uma barra de navegação e um rodapé para nosso layout. No mesmo arquivo, logo **após** a tag de abertura **`<body>`** acrescente:

```
<nav class="navbar navbar-default navbar-fixed-top">
  <div class="container-fluid">
    <div class="navbar-header">
      <a class="navbar-brand" href="#">
        Blog Rails Girls
      </a>
    </div>
    <ul class="nav navbar-nav">
       <li class="active"><a href="/ideas">Ideias</a></li>
     </ul>
  </div>
</nav>
```

e, antes da tag de fechamento `</body>` acrescente:
 
```
<footer>
  <hr>
  <div class="container">
    Rails Girls 2016
  </div>
</footer>
```

Agora vamos alterar a estilização da tabela ideas. Abra `app/assets/stylesheets/application.css` e no final acrescente:

```
body { padding-top: 70px; }
```
