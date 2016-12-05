== Deploy Automatizado ==
Essa seção tratará sobre a configuração necessária para fazer um deploy automatizado do projeto Zenit Aerospace, utilizando o Travis CI, Capistrano e um servidor hosteado pela Digital Ocean.

=== Preparando Servidor ===
Antes de tudo, é preciso preparar o servidor para deploy. Para isso foi instalado o [https://en.wikipedia.org/wiki/Nginx nginx] e o [https://en.wikipedia.org/wiki/Thin thin] para servir o website em ruby, assim como ruby e rails utilizando a ferramenta [https://en.wikipedia.org/wiki/Ruby_Version_Manager rvm].

==== Adicionando usuário ====

Em uma máquina com debian 8 recém instalada, adicione um usuário comum, pertencente ao grupo sudo, para não instalar tudo como root.
<syntaxhighlight lang="bash">
visudo # a linha %sudo ALL=(ALL:ALL) ALL deve estar descomentada
adduser zenit
adduser zenit sudo
</syntaxhighlight>

==== Instalando ferramentas ====
Instale ruby e rails com rvm. Parte dessa instalação segue os mesmo passos que a configuração da máquina vagrant.
<syntaxhighlight lang="bash">
# Entre como usuário root, se já não estiver
su - root

# Atualize o repositório e baixe algumas ferramentas úteis
apt-get update
apt-get install -y git curl tree vim

# Adicione o script de configuração rvm a nível de sistema
echo "source /home/zenit/.rvm/scripts/rvm" >> /etc/bash.bashrc
</syntaxhighlight>

Em uma máquina com debian 8 recém instalada, adicione um usuário comum, pertencente ao grupo sudo, para não instalar tudo como root.
<syntaxhighlight lang="bash">
# Troque para o usuário da zenit
su - zenit

# Obtenha a chave gpg para instalar o rvm
gpg --keyserver hkp://keys.gnupg.net:80 --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3

# Mostre a barra de progresso enquanto baixa rvm
echo progress-bar >> ~/.curlrc

# Baixe o instalador e execute no bash
\curl -sSL https://get.rvm.io | bash

# Carregue as configurações do rvm adicionadas há alguns passos atrás
source /etc/bash.bashrc

# Instale a versão ruby para o projeto
rvm install 2.2.1

# Defina como a versão padrão
rvm use --default 2.2.1

# Instale Rails sem documentação para agilizar a instalação
gem install rails --version 4.2.4 --no-doc --no-ri

# Instale o servidor thin para hostear serviços Ruby
gem install thin

# Mude para usuário com poder de administrador
su - root

# Instale o servidor thin para hostear serviços Ruby
thin install

# Instale o servidor nginx para hostear serviços Web
aptitude install nginx
</syntaxhighlight>

==== Configurando serviço Web ====

<syntaxhighlight lang="bash">
# Configure o serviço web 
vim /etc/nginx/sites-available/gestao-pessoas
</syntaxhighlight>

O arquivo deve ter conteúdo semelhante ao seguinte:
<syntaxhighlight lang="bash">
upstream myapp {
  server 127.0.0.1:3000;
  server 127.0.0.1:3001;
  server 127.0.0.1:3002;
}
server {
  listen   80;
  server_name .example.com;

  access_log /home/zenit/gestao-pessoas/log/access.log;
  error_log  /home/zenit/gestao-pessoas/log/error.log;
  root     /home/zenit/gestao-pessoas;
  index    index.html;

  location / {
    proxy_set_header  X-Real-IP  $remote_addr;
    proxy_set_header  X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header  Host $http_host;
    proxy_redirect  off;
    try_files /system/maintenance.html $uri $uri/index.html $uri.html @ruby;
  }

  location @ruby {
    proxy_pass http://myapp;
  }
}
</syntaxhighlight>

==== Clonando projeto ====

Para hostear o serviço da Zenit basta clonar o projeto em uma pasta que será indicado nas configurações do nginx.
<syntaxhighlight lang="bash">
# Troque para o usuário da zenit
su - zenit

# Troque de diretório e clone o projeto
cd ~
git clone https://github.com/ZenitAerospace/gestao-pessoas.git
cd gestao-pessoas
bundle install
rake db:create
rake db:migrate
rake db:seed
</syntaxhighlight>

==== Inicializando serviço Web ====
Habilite o site para nginx e crie arquivos de configuração do thin. Então mude o dono do diretório e reinicie o serviço web do nginx.
<syntaxhighlight lang="bash">

ln -nfs /etc/nginx/sites-available/gestao-pessoas /etc/nginx/sites-enabled/gestao-pessoas

thin config -C /etc/thin/gestao-pessoas -c /home/zenit/gestao-pessoas --servers 3 -e development

chown -R zenit. /home/zenit/gestao-pessoas/

/etc/init.d/thin restart && /etc/init.d/nginx reload; tail -f log/*.log

</syntaxhighlight>

=== Deploy com Capistrano ===

Adicione gems do capistrano no Gemfile.
<syntaxhighlight lang="bash">
vim Gemfile
</syntaxhighlight>

Adicione as seguintes linhas no final do arquivo.
<syntaxhighlight lang="bash">
group :development do
  gem 'capistrano', '~> 3.6'
  gem 'capistrano-rails', '~> 1.2'
end</syntaxhighlight>

Instale as novas gems.
<syntaxhighlight lang="bash">
bundle install
</syntaxhighlight>

Execute a gem para criar arquivos de deploy.
<syntaxhighlight lang="bash">
bundle exec cap install
</syntaxhighlight>

Execute o deploy.
<syntaxhighlight lang="bash">
cap production deploy
</syntaxhighlight>

=== Deploy Automático ===

Troque de usuário para zenit. Crie uma chave ssh e autorize seu acesso.
<syntaxhighlight lang="bash">
su - zenit

ssh-keygen -t rsa -b 4096 -N '' -f /home/$USER/.ssh/id_rsa \
 -C "$USER@$(uname -n).$(cut -f 1 -d ' ' /etc/issue | head -n 1 | sed -e 's/\(.*\)/\L\1/')"

cat /home/zenit/.ssh/id_rsa.pub >> /home/zenit/.ssh/authorized_keys
chmod 0600 /home/zenit/.ssh/authorized_keys 
cat /home/zenit/.ssh/id_rsa.pub > deploy_id_rsa.pub
</syntaxhighlight>

Adicione os passos para deploy após o sucesso da integração contínua.
<syntaxhighlight lang="bash">
vim .travis.yml
</syntaxhighlight>

Indique a branch de deploy para o travisCI e adicione as seguintes linhas para deploy.
<syntaxhighlight lang="bash">
branches:
  only:
  - master
  - develop
  - deploy

[...]

after_success:
  - "openssl aes-256-cbc -K $encrypted_cab6a4cb5a16_key -iv $encrypted_cab6a4cb5a16_iv -in config/deploy/deploy_id_rsa.enc -out config/deploy/deploy_id_rsa -d"
  - "eval $(ssh-agent)"
  - "chmod 600 config/deploy/deploy_id_rsa"
  - "ssh-add config/deploy/deploy_id_rsa"
  - "gem install capistrano-rails"
  - "cap production deploy"
</syntaxhighlight>

Para cada ''pull request'', TravisCI vai fazer a integração, e executar os passos de deploy automático após o sucesso desta integração. Esses passos vão permitir o acesso ao servidor, instalar a gem capistrano e realizar o seu deploy.
