[← Voltar ao README](../README.md) · [← 3. Download](03-download.md)

# Etapa 4: Carga no banco

A carga lê os ZIPs da competência e grava as tabelas do mesmo modelo do [cnpjrfb](https://github.com/bjverde/cnpjrfb). Reserve no disco, além dos ZIPs, pelo menos o mesmo tanto para o banco. A carga completa leva horas.

> **Qual banco escolher.** Por enquanto as [consultas e o grafo](05-consultas.md) leem **só SQLite**; ler do PostgreSQL é o próximo passo do projeto. Para ver o grafo com os dados reais, faça a carga em SQLite. A carga no PostgreSQL serve para consultar a base por outros sistemas (ex.: o [cnpjrfb](cnpjrfb.md)) e pode ser feita além da SQLite.

**SQLite** (gera `saida/CNPJ_full.db`, com índices):

```bash
python cnpj_full/carga.py dados/AAAA-MM sqlite saida --dir
```

**PostgreSQL**: no [`.env`](configuracao-env.md), tire o `#` do bloco do PostgreSQL e ajuste a conexão ([detalhes](#configuração-env)). Sem um PostgreSQL instalado, dá para [subir um com Docker](#subindo-um-postgresql-para-teste-com-docker). Depois rode:

```bash
python cnpj_full/carga.py dados/AAAA-MM postgres --dir
```

Troque `AAAA-MM` pela competência baixada (o `download.py` mostra o comando certo no fim). Se a carga for interrompida, veja [retomando uma carga](#retomando-uma-carga-interrompida).

---

## Carga em SQLite ou CSV

```
python cnpj_full/carga.py <caminho entrada> <sqlite|csv> <pasta saída> [--dir] [--noindex] [--seguro] [--continuar]
python cnpj_full/carga.py <caminho entrada> postgres [--dir] [--noindex] [--continuar]
```

Rodando `python cnpj_full/carga.py` sem argumentos (ou com `--help`) aparece a ajuda com para que serve, os argumentos e exemplos. O nome antigo `cnpj.py` ainda funciona, mas mostra um aviso para usar o `carga.py`.

A carga direto no PostgreSQL está em [Carga no PostgreSQL](#carga-no-postgresql). Esta seção fala de SQLite e CSV, mas a leitura dos arquivos, os tratamentos e a verificação são os mesmos.

Argumento | Descrição
--------- | ---------
`<caminho entrada>` | Pasta com os ZIPs (com `--dir`) ou um único arquivo
`<sqlite\|csv>` | `sqlite` gera `CNPJ_full.db`; `csv` gera um CSV tratado por tabela (`empresa.csv`, `estabelecimento.csv`...)
`<pasta saída>` | Onde os arquivos são gerados (é criada se não existir)
`--dir` | Lê todos os ZIPs (ou CSVs já extraídos) da pasta de entrada
`--noindex` | Só sqlite: **não** cria os índices no fim. Os índices são essenciais para as consultas
`--seguro` | Só sqlite: grava no modo normal do SQLite (veja abaixo)
`--continuar` | Só sqlite: retoma uma carga interrompida

Exemplos:

```bash
python cnpj_full/carga.py dados/AAAA-MM sqlite saida --dir
python cnpj_full/carga.py dados/AAAA-MM csv saida --dir
python cnpj_full/carga.py dados/AAAA-MM/Empresas0.zip sqlite saida --noindex
python cnpj_full/carga.py dados/AAAA-MM sqlite saida --dir --seguro
python cnpj_full/carga.py dados/AAAA-MM sqlite saida --dir --seguro --continuar
```

O script mostra no terminal o progresso de cada arquivo, em blocos de 200.000 linhas, e no fim um resumo da verificação das quantidades. A carga completa leva horas, dependendo do disco e do processador.

Os nomes de tabelas e colunas seguem o modelo de banco do [cnpjrfb](https://github.com/bjverde/cnpjrfb/tree/master/modelo_banco).

### Tratamentos feitos na carga

* Datas zeradas (`0` ou `00000000`) viram vazio (NULL).
* `capital_social` é convertido de `1000,00` para número.
* Representante legal inexistente (`***000000**`) vira vazio.
* No SQLite, códigos de domínio (município, país, CNAE, natureza, qualificação, motivo etc.) são gravados como inteiros, para que os joins funcionem independentemente de zeros à esquerda. CNPJ, CPF, CEP e telefones continuam como texto.
* `situacao_cadastral` e `porte_empresa` são texto de 2 dígitos (ex: `02`, `05`), como no dicionário de dados da RF e no modelo do cnpjrfb.
* O campo `cnae_fiscal_secundaria` é mantido como no arquivo original (códigos separados por vírgula).

### Modo rápido x modo seguro (saída sqlite)

Cada arquivo da RF (ex: `Estabelecimentos3.zip`) é gravado em uma única transação e, ao terminar, registrado na tabela `controle_carga`, que também serve de verificação das quantidades (veja [Verificação da carga](#verificação-da-carga)).

Modo | Como ativar | Como grava | Vantagens | Desvantagens
---- | ----------- | ---------- | --------- | ------------
**Rápido** | padrão | Sem journal e sem sincronização em disco (`PRAGMA journal_mode=OFF`, `synchronous=OFF`) | Menos escrita em disco e nenhuma espera por `fsync`. A carga e a criação de índices ficam mais rápidas, principalmente em HD/SSD comum | Se o processo for interrompido (queda de energia, Ctrl+C, erro), o banco pode ficar corrompido e a carga precisa ser refeita do zero
**Seguro** | `--seguro` | Modo normal do SQLite: journal (`journal_mode=DELETE`) e sincronização em disco a cada transação (`synchronous=FULL`) | Uma interrupção desfaz apenas o arquivo que estava sendo gravado. O banco nunca fica corrompido, e a carga pode ser retomada com `--continuar` | Mais lento: cada página é gravada duas vezes (journal + banco) e o SQLite espera o disco confirmar a gravação

Em ambos os modos, ao final da carga o journal volta ao modo normal, para o uso do banco nas consultas.

Use o modo rápido quando a máquina for estável e você puder simplesmente rodar de novo em caso de falha. Use o `--seguro` em máquinas sujeitas a quedas de energia ou quando a carga demorar muitas horas.

#### Retomando uma carga interrompida

`python cnpj_full/carga.py PASTA_COM_ZIPS sqlite PASTA_DE_SAIDA --dir --seguro --continuar`

Com `--continuar`, o script não recria as tabelas e pula os arquivos já concluídos na `controle_carga`. O arquivo que estava sendo gravado na interrupção é carregado de novo desde o início.

Se a carga interrompida estava no modo rápido, o `--continuar` recusa retomar, porque a gravação parcial não pode ser desfeita. Nesse caso, rode a carga do zero.

### Verificação da carga

Como os CSVs novos da RF não trazem um total de registros, o script confere cada arquivo com três contagens independentes:

Coluna da `controle_carga` | O que conta
-------------------------- | -----------
`linhas_arquivo` | Linhas físicas do arquivo (quebras de linha), contadas durante a própria leitura
`registros_lidos` | Registros interpretados pelo leitor de CSV
`registros_descartados` | Linhas mal formadas (com mais campos que o layout) que foram ignoradas
`registros_gravados` | Registros deste arquivo efetivamente gravados no banco, contados com `SELECT COUNT(*)` antes do commit

O `status` fica `OK` quando `registros_gravados = registros_lidos`, não há descartados e `registros_lidos + registros_descartados = linhas_arquivo`. Caso contrário, fica `DIVERGENTE`, e a coluna `observacao` explica o motivo. Uma divergência é um aviso para investigar e não interrompe a carga. Por exemplo, um campo com quebra de linha dentro das aspas conta como 2 linhas físicas e 1 registro.

Ao final da carga é impresso um resumo com o status de cada arquivo. A qualquer momento, também é possível consultar:

```sql
SELECT arquivo, tabela, linhas_arquivo, registros_lidos, registros_descartados,
       registros_gravados, status, observacao
FROM controle_carga;
```

Na saída csv a mesma verificação é feita e impressa no resumo, mas não é gravada em tabela.

### Índices

Ao final da carga sqlite (a menos que se use `--noindex`), são criados índices em `cnpj_basico` de `empresa`, `estabelecimento` (junto com `cnpj_ordem` e `cnpj_dv`), `simples` e `socios`, em `cpf_cnpj_socio` e `nome_socio_razao_social` de `socios`, e no `codigo` das tabelas de domínio. Sem eles, as consultas ficam inviáveis.

### Separando o CSV por UF ou município

Depois de gerar o `estabelecimento.csv` (saída `csv`), é possível dividi-lo por UF ou por município. O arquivo de cada cidade recebe o código do município da RF (veja a tabela `munic`).

1. Se o `estabelecimento.csv` não estiver em `saida/` (o padrão), informe a pasta no [`.env`](configuracao-env.md), relativa à raiz do projeto ou absoluta:

   ```
   FILES_LOCATION=/media/Arquivos
   ```

2. Rode os scripts:

   ```bash
   python cnpj_full/extra_csv/separar_csv_por_uf.py       # gera UFs/<UF>.csv
   python cnpj_full/extra_csv/separar_csv_por_cidade.py   # gera UFs/<UF>/<codigo_municipio>.csv
   ```

## Carga no PostgreSQL

Além de SQLite e CSV, o `carga.py` grava direto no PostgreSQL:

```bash
python cnpj_full/carga.py dados/AAAA-MM postgres --dir                # carga completa + chaves e índices
python cnpj_full/carga.py dados/AAAA-MM postgres --dir --noindex      # sem chaves e índices no fim
python cnpj_full/carga.py dados/AAAA-MM postgres --dir --continuar    # retoma uma carga interrompida
```

Não há `<pasta saída>`: a conexão vem do `.env` (ou de variáveis de ambiente).

### Configuração (.env)

No [`.env`](configuracao-env.md), tire o `#` do bloco do PostgreSQL e ajuste. A linha `CNPJ_DB_ARQUIVO` do SQLite pode continuar: ela é das consultas, que por enquanto só leem SQLite.

Variável | Descrição | Padrão
-------- | --------- | ------
`CNPJ_DB_HOST` | Servidor do PostgreSQL | `localhost`
`CNPJ_DB_PORTA` | Porta | `5432`
`CNPJ_DB_NOME` | Banco de dados. **Se não existir, é criado** (UTF-8), se o usuário tiver permissão | `dados_rfb`
`CNPJ_DB_USUARIO` | Usuário | `postgres`
`CNPJ_DB_SENHA` | Senha | vazio
`CNPJ_DB_SCHEMA` | Schema das tabelas (criado se não existir) | `dados_rfb`

Para usar um `.env` em outro lugar, informe o caminho em `CNPJ_ENV`.

Driver: `psycopg` 3 (já está no `requirements.txt` como `psycopg[binary]`, com binários para Windows, Linux e macOS; não precisa instalar o cliente do PostgreSQL).

### Subindo um PostgreSQL para teste com Docker

```bash
docker run -d --name cnpj-pg -e POSTGRES_PASSWORD=cnpj -p 5432:5432 -v cnpj-pg:/var/lib/postgresql/data postgres:16
```

E no `.env`: `CNPJ_DB_HOST=localhost`, `CNPJ_DB_USUARIO=postgres`, `CNPJ_DB_SENHA=cnpj`. Se o CNPJ-full também rodar em container na mesma rede do Docker, use o nome do serviço/container no `CNPJ_DB_HOST` (ex: `cnpj-pg`), não `localhost`.

### Modelo

Tabelas, colunas e tipos seguem o modelo do cnpjrfb ([`modelo_postgres.sql`](https://github.com/bjverde/cnpjrfb/blob/nextversion/docs/modelo_banco/postgresql/modelo_postgres.sql)), no schema `dados_rfb`, para o sistema web ler o mesmo banco:

* códigos de domínio (município, país, CNAE, natureza, qualificação, motivo...) como `INTEGER`;
* datas como `DATE` (`20200101` vira `2020-01-01`; data zerada ou inválida, ex: `20241399`, vira NULL);
* `capital_social` como `NUMERIC(18,2)`;
* `situacao_cadastral` e `porte_empresa` como texto de 2 dígitos (`02`, `05`);
* `socios` ganha a coluna `id` (`BIGINT GENERATED BY DEFAULT AS IDENTITY`), como no cnpjrfb;
* textos como `TEXT` (no PostgreSQL tem o mesmo desempenho de `VARCHAR`), para que um valor maior que o previsto no modelo não interrompa a carga.

Os demais tratamentos (datas zeradas, capital com vírgula, representante legal zerado) são os mesmos do SQLite, descritos em [Carga](#tratamentos-feitos-na-carga).

A carga **apaga e recria** as tabelas do schema (com `DROP TABLE ... CASCADE`, o que também remove chaves estrangeiras criadas pelo `modelo_postgres_fk.sql`). A tabela `controle_carga` também é recriada.

### Como a carga funciona

* Os dados entram com `COPY ... FROM STDIN` (o método mais rápido do PostgreSQL), em blocos de 200.000 linhas, sem chaves e sem índices.
* Cada arquivo da RF (ex: `Estabelecimentos3.zip`) é gravado em **uma transação**, junto com o seu registro na `controle_carga`. Se a carga for interrompida (erro, Ctrl+C, queda), o PostgreSQL desfaz só aquele arquivo, e `--continuar` sempre pode retomar. Por isso não existe `--seguro` no PostgreSQL: a carga já é segura.
* A verificação das quantidades é a mesma do SQLite ([Verificação da carga](#verificação-da-carga)); `registros_gravados` é o total que o `COPY` informou.
* No fim (sem `--noindex`) são criadas as chaves primárias do modelo do cnpjrfb (`pk_empresa`, `pk_estabelecimento`, `pk_simples`, `pk_socios` e as das tabelas de domínio) e os índices de `socios` (`cnpj_basico`, `cpf_cnpj_socio`, `nome_socio_razao_social`), seguidos de `ANALYZE`. Se uma chave primária não puder ser criada (ex: CNPJ repetido no arquivo da RF), o script avisa e cria um índice comum no lugar.

Para conferir depois:

```sql
SELECT arquivo, tabela, registros_lidos, registros_gravados, status, observacao
FROM dados_rfb.controle_carga;
```

### Outros SGBDs

A carga por SGBD fica em `cnpj_full/sgbd/`. Cada SGBD é um módulo com uma classe `Destino` com a mesma interface (`cria_tabelas`, `prepara_continuacao`, `grava_arquivo`, `verificacao`, `cria_indices`, `fecha`); o `postgres.py` serve de modelo. Os próximos (MySQL/MariaDB com `LOAD DATA`, SQL Server, Oracle) entram registrando o módulo em `cnpj_full/sgbd/__init__.py`.

---

[← 3. Download](03-download.md) · [Próximo passo: 5. Consultas →](05-consultas.md)
