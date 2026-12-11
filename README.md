# Gerador de senhas (web)

> Aplicação web em Flask que gera senhas aleatórias de acordo com o tamanho e o tipo de caracteres escolhidos, pronta para rodar em Docker.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) ![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat&logo=bootstrap&logoColor=white)

## Funcionalidades

- Formulário para escolher o tamanho e o nível da senha (minúsculas, maiúsculas, números, caracteres especiais)
- Página de resultado com a senha gerada
- Imagem Docker para subir a aplicação em qualquer sistema

## Tecnologias

- Python 3 · Flask
- HTML, CSS (Bootstrap) e JavaScript (jQuery)
- Docker

## Como executar

Com Docker:

```bash
docker build -t gerador-senhas .
docker run -p 5000:5000 gerador-senhas
```

Sem Docker:

```bash
pip install -r requirements.txt
python app.py
```

Acesse `http://localhost:5000`.

## Estrutura

```
app.py            rotas Flask
templates/        páginas HTML (formulário e resultado)
static/css/       estilos
Dockerfile        imagem da aplicação
```

Veja também a versão de terminal: [gerar-senha-python](https://github.com/mikedmartins/gerar-senha-python).

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).

---

Feito por [Mike Martins](https://github.com/mikedmartins) · Fortaleza, CE
