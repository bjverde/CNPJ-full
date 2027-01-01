[← Voltar ao README](../README.md)

# Uso dentro do cnpjrfb

O [cnpjrfb](https://github.com/bjverde/cnpjrfb) é o sistema web, em PHP, para consultar a mesma base. Os dois se completam:

* **CNPJ-full** (este projeto, Python): baixa os dados da RF, faz a carga no banco e gera o grafo de relacionamentos em HTML.
* **cnpjrfb** (PHP): telas para consultar a base e pedir o grafo ao CNPJ-full, que aparece na tela do usuário.

Esta página reúne o que o CNPJ-full precisa para funcionar dentro do cnpjrfb. A instalação do lado PHP (pasta, configuração e telas) está na documentação do próprio cnpjrfb ([instalação](https://github.com/bjverde/cnpjrfb/blob/nextversion/docs/instalacao.md) e [arquitetura](https://github.com/bjverde/cnpjrfb/blob/nextversion/docs/arquitetura.md)).

## Onde fica e como é chamado

* O CNPJ-full é clonado dentro do cnpjrfb, em `www/cnpjrfb/app/CNPJ-full` (com maiúsculas, o nome que o `git clone` cria; no Linux `cnpj-full` não funciona). O git do cnpjrfb ignora essa pasta, e ela recebe um `.htaccess` com `Require all denied` para o Apache não servir o `.env` nem o banco.
* O caminho, o script, o nível, o cache e a pasta dos grafos ficam na seção `'cnpj_full'` do `app/config/application.php` do cnpjrfb.
* A tela roda, dentro da pasta do CNPJ-full, um comando como:

  ```bash
  python cnpj_full/consulta.py cnpj <cnpj> <pasta dos grafos>/<cnpj>_... --nivel 3 --viz --cache
  ```

  e mostra o `grafo.html` gerado. Com `--cache`, o grafo só é refeito quando a consulta ou a carga da base mudam ([cache](05-consultas.md#cache)).
* O PHP chama `python` no Windows e `python3` no Linux e no Mac, do PATH do servidor web. Esse Python precisa ser o 3.13 ou superior e ter as bibliotecas do `requirements.txt` ([instalação](01-instalacao.md)).

## Um `.env` para os dois

O cnpjrfb lê o **`.env` do CNPJ-full** (`app/CNPJ-full/.env`) para montar a conexão do banco, então o banco fica configurado num lugar só ([Arquivo .env](configuracao-env.md)). Lembre que as consultas e o grafo do CNPJ-full leem só SQLite por enquanto ([etapa 4](04-carga.md)).

## Docker com outra imagem

Numa imagem que não é a deste repositório (ex.: a Debian 13 do cnpjrfb), o Python é o do sistema e vale a PEP 668. Crie o venv **fora do volume**, num caminho da imagem:

```dockerfile
RUN apt-get update && apt-get install -y --no-install-recommends python3 python3-venv \
 && python3 -m venv /opt/cnpj-full-venv
COPY requirements.txt /tmp/requirements.txt
RUN /opt/cnpj-full-venv/bin/pip install -r /tmp/requirements.txt
```

E rode com o Python do venv: `/opt/cnpj-full-venv/bin/python /caminho/CNPJ-full/cnpj_full/consulta.py ...`. Um venv dentro da pasta montada do host (principalmente no Windows) fica sem `pip` e quebra a cada recriação do container.
