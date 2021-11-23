# Passos para deploy de uma aplicação Django no Heroku

### Criar o arquivo Procfile
`web: gunicorn nome_da_aplicacao.wsgi`
O Procfile é um arquivo que informa o Heroku que tipo de aplicação está sendo implementada no servidor.


### Gere o arquivo requirements, para isso rode o seguinte comando no terminal:
`pip freeze > requirements.txt`

O arquivo requirements informa ao Heroku todas as dependências que sua aplicação necessita para rodar corretamente 

## Crie uma aplicação no Heroku
- Aqui pode ser pelo próprio site do Heroku ou via terminal
- Independente de como será criado você precisa ter instalado em seu computador o [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli) (Aqui não vou explicar como se instala, pois é bem simples, é só seguir os passos no link)

Neste tutorial eu criei pelo site do Heroku e depois adicionei ele via git remote, o próprio site ensina como fazer esse passo.
Mas basicamente você precisa rodar o comando via terminal no seu projeto:
`heroku git:remote -a nome_do_repositorio`

## Configurações no settings

1 - Importe o django_heroku 
`import django_heroku`

2 - AO fim do arquivo settings.py
`django_heroku.settings(locals())`

Além disso, precisa colocar o domínio da aplicação heroku no ALLOWED_HOSTS
`ALLOWED_HOSTS [ 'aplicativo.herokuapp.com']`

### Realize o deploy 
`git push heroku main`

## Após o deploy 

- Rodar as migrações

No seu terminal rode o comando:

`heroku run python manage.py migrate`

`heroku run python manage.py createsuperuser`







