# Portfolio Django

Projeto Django simples criado para o exercicio do modulo.

## Objetivo

Criar um projeto Django funcional com uma pagina inicial de portfolio
generico.

## Estrutura

- `config/`: configuracoes principais do Django
- `portfolio/`: app da pagina inicial
- `templates/`: arquivos HTML
- `static/`: arquivos CSS
- `manage.py`: comando principal do Django

## Como executar

Entre na pasta do projeto:

```powershell
cd "C:\Users\Usuario\Documents\BackEnd Python\portfolio_django"
```

Instale as dependencias:

```powershell
pip install -r requirements.txt
```

Execute as migracoes iniciais:

```powershell
python manage.py migrate
```

Suba o servidor:

```powershell
python manage.py runserver
```

Acesse no navegador:

```text
http://127.0.0.1:8000/
```

## Entrega

Para o exercicio, tire um print da pagina inicial funcionando no navegador
e use esse projeto na branch `Setup` para abrir o Pull Request.
