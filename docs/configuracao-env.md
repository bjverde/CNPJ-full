[← Voltar ao README](../README.md)

# Arquivo .env

O `.env` fica **na raiz do projeto**, ao lado do `README.md` (é lá que o programa procura, não na pasta onde você roda o comando). Ele não vai para o git. Ele é criado a partir do `.env.example` na [instalação](01-instalacao.md#11-baixe-o-projeto-e-crie-o-env).

Sem `.env` tudo funciona com os padrões: as consultas usam o banco de teste e o download grava em `dados/`. O [`.env.example`](../.env.example) traz todas as variáveis, comentadas, em três partes: **consultas** (`CNPJ_DB_ARQUIVO`, o SQLite das consultas), **carga em SGBD** (um bloco de conexão para cada banco; deixe sem `#` só um) e **download e outros**. Hoje a carga funciona em SQLite, CSV e PostgreSQL e as consultas só em SQLite; os blocos de MySQL/MariaDB, SQL Server e Oracle já mostram os nomes que serão usados.

* Variáveis já definidas no ambiente (ex.: `docker run -e`, `export`, `set`) têm prioridade sobre o `.env`.
* Caminhos relativos no `.env` partem da **raiz do projeto**, não da pasta onde você roda o comando.
* Para usar um `.env` em outro lugar, defina `CNPJ_ENV=<caminho>` no ambiente.

Variável | Para que serve | Detalhes
-------- | -------------- | --------
`CNPJ_DB_TIPO` | Reservado: ainda não é lido. O SGBD da carga vai na linha de comando (`carga.py ... postgres`) | 
`CNPJ_DB_ARQUIVO` | Arquivo SQLite das consultas quando não se passa `--base` | abaixo
`CNPJ_DB_HOST`, `CNPJ_DB_PORTA`, `CNPJ_DB_NOME`, `CNPJ_DB_USUARIO`, `CNPJ_DB_SENHA`, `CNPJ_DB_SCHEMA` | Conexão com o SGBD | [PostgreSQL](04-carga.md#configuração-env)
`CNPJ_RF_URL`, `CNPJ_PASTA_DOWNLOAD` | Endereço da RF e pasta dos ZIPs | [Download](03-download.md#opções-do-downloadpy)
`CNPJ_NAVEGADOR` | Navegador aberto sozinho com o `grafo.html` (`--viz`). Vazio: só gera o arquivo | [Consultas](05-consultas.md#configuração-cnpj_fullconfigpy)
`CNPJ_UID`, `CNPJ_GID` | Só Docker no Linux: usuário que roda o container | [Docker no Linux](01-instalacao.md#docker-no-linux)
`FILES_LOCATION` | Só scripts `extra_csv`: pasta do `estabelecimento.csv` (padrão `saida`) | [Carga](04-carga.md#separando-o-csv-por-uf-ou-município)

## Qual banco a consulta usa

Ordem | De onde vem | Caminho relativo é relativo a...
----- | ----------- | --------------------------------
1 | `--base <arquivo>` na linha de comando | pasta onde você roda o comando
2 | `CNPJ_DB_ARQUIVO` no ambiente ou no `.env` | **raiz do projeto**
3 | Banco de teste `dados/teste/cnpj_teste.db` | raiz do projeto

Cuidados com o caminho:

* **Prefira caminho relativo** (ex.: `saida/CNPJ_full.db`). O mesmo `.env` serve no Windows, no Linux e no Docker, porque no container a pasta do projeto vira `/app`.
* Caminho absoluto do Windows (`D:/dados/...`) **não existe dentro do container**. Para usar uma base em outra pasta, monte-a em `/dados` no `docker-compose.yml` e use `CNPJ_DB_ARQUIVO=/dados/CNPJ_full.db`:

  ```yaml
      volumes:
        - ./:/app
        - D:/dados/cnpj:/dados          # Linux: - /srv/dados/cnpj:/dados
  ```

* No Windows, escreva o caminho com barras normais (`D:/dados/CNPJ_full.db`), sem aspas ou com aspas simples (`'D:\dados\CNPJ_full.db'`). **Não use aspas duplas com barra invertida**: em `"D:\dados\novo.db"` o `\n` vira uma quebra de linha.

