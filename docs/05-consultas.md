[← Voltar ao README](../README.md) · [← 4. Carga](04-carga.md)

# Etapa 5: Consultas e grafo com os dados reais

Aponte o `CNPJ_DB_ARQUIVO` do [`.env`](configuracao-env.md) para o banco SQLite carregado na [etapa 4](04-carga.md):

```
CNPJ_DB_ARQUIVO=saida/CNPJ_full.db
```

E consulte como no [teste](02-teste.md), agora com CNPJs reais:

```bash
python cnpj_full/consulta.py cnpj 00000000000191 resultado --nivel 2 --viz
```

Sem mexer no `.env`, dá para usar `--base saida/CNPJ_full.db` em cada comando. A primeira linha da saída (`Banco: ...`) mostra qual banco foi usado.

As consultas leem só SQLite (a carga no PostgreSQL ainda não serve para o grafo). Abaixo estão os tipos de consulta (por nome de sócio, CPF, arquivo com vários itens), níveis, formatos de saída e o cache.

---

## Referência das consultas

As consultas trazem empresas e sócios específicos e a rede de relacionamentos até a profundidade desejada. Funcionam sobre o banco SQLite gerado pelo `cnpj_full/carga.py`.

Como funciona a rede no layout novo:
* Os sócios são vinculados ao **CNPJ básico** (8 primeiros dígitos). No grafo, a empresa é representada pelo estabelecimento **matriz**.
* Uma filial consultada aparece ligada à sua matriz (vínculo do tipo `filial`).
* Os nós são de três tipos: `1` pessoa jurídica (id = CNPJ de 14 dígitos), `2` pessoa física e `3` estrangeiro (id = CPF mascarado + nome).

```
python cnpj_full/consulta.py <tipo consulta> <item|arquivo input> <pasta saída> [--base <arquivo sqlite>]
                    [--nivel <int>] [--csv] [--graphml] [--gexf] [--viz] [--conexoes <arquivo>] [--cache]
```

### Tipos de consulta

Tipo | Busca
---- | -----
`cnpj` | Empresa pelo CNPJ, com ou sem pontuação (ex: `11.111.111/0001-91`)
`nome_socio` | Sócios pelo nome completo (maiúsculas e minúsculas tanto faz)
`cpf` | Sócios pelo CPF. Como a RF só publica 6 dígitos, pode trazer pessoas diferentes
`cpf_nome` | Sócio pelo CPF seguido do nome, sem espaço (ex: `***123456**FULANO DE TAL`). O CPF pode ser completo (é mascarado antes da busca) e o nome em maiúsculas ou minúsculas
`file` | Vários itens de um arquivo. Com uma coluna, cada linha é um CNPJ. Com duas colunas separadas por `;`, a primeira é o tipo acima e a segunda, o item

### Argumentos opcionais

Argumento | Descrição
--------- | ---------
`--base` | Arquivo SQLite. Se omitido, usa `CNPJ_DB_ARQUIVO` do `.env` e, sem ele, o banco de teste `dados/teste/cnpj_teste.db` (veja [qual banco a consulta usa](configuracao-env.md#qual-banco-a-consulta-usa))
`--nivel` | Profundidade em "pulos". `--nivel 1` traz o item e os diretamente relacionados. Se omitido, usa `NIVEL_MAX_DEFAULT`
`--csv` | Gera `pessoas.csv` e `vinculos.csv` (padrão se nenhuma saída for escolhida)
`--graphml` | Gera `rede.graphml`
`--gexf` | Gera `rede.gexf`, que pode ser aberto no [Gephi](https://gephi.org/)
`--viz` | Gera `grafo.html`, um grafo interativo para abrir no navegador. Se `CNPJ_NAVEGADOR` estiver no `.env`, o navegador abre sozinho
`--conexoes` | Arquivo com pares de pessoas (CNPJ ou CPF mascarado + nome), um par por linha, separados por `;`. Gera `conexoes.csv` com o caminho entre cada par na rede encontrada, ou `SEM CONEXAO`
`--cache` | Reaproveita o resultado já gravado na pasta de saída quando a consulta é a mesma, sem consultar o banco de novo. Veja [Cache](#cache)

Exemplos:

```bash
python cnpj_full/consulta.py cnpj 00000000000191 resultado --nivel 1 --viz
python cnpj_full/consulta.py file entrada.csv resultado --csv --gexf
python cnpj_full/consulta.py nome_socio "FULANO DE TAL" resultado --graphml --viz
python cnpj_full/consulta.py cnpj 00000000000191 resultado --nivel 3 --conexoes pares.csv
python cnpj_full/consulta.py cnpj 00000000000191 graficos/00000000000191_n3 --nivel 3 --viz --cache
```

**Atenção:** use a profundidade com moderação. Dependendo das empresas ou pessoas, a quantidade de relacionados cresce exponencialmente e gera muitas consultas no banco. Nível 3 é um bom parâmetro.

### Arquivos gerados

Arquivo | Conteúdo
------- | --------
`pessoas.csv` | Um nó por linha: coluna `id` mais as colunas de `COLUNAS_CSV` (tipo de pessoa, nível, CNPJ/CPF, nome, dados cadastrais e descrições de município, CNAE, natureza jurídica etc.)
`vinculos.csv` | Uma aresta por linha: `source` (sócio ou filial), `target` (empresa ou matriz), `tipo` (`socio` ou `filial`), `cod_qualificacao`, `qualificacao` e `data_entrada`
`rede.graphml` / `rede.gexf` | O grafo completo, com todos os atributos dos nós e vínculos
`grafo.html` | Visualização interativa (d3.js). Empresas inativas aparecem esmaecidas, e o item consultado tem borda vermelha. O arquivo é autocontido (traz o d3.js v7 embutido) e abre sem internet
`conexoes.csv` | Só com `--conexoes`: pessoa A, pessoa B e o caminho entre elas
`cache.json` | Só com `--cache`: a chave da consulta que gerou os arquivos da pasta e a lista desses arquivos

### Cache

Com `--cache`, a consulta grava um `cache.json` na pasta de saída. Na próxima vez que a mesma consulta for pedida para a mesma pasta, os arquivos são reaproveitados e o banco não é consultado de novo (a mensagem é `Resultado reaproveitado do cache`).

A consulta é refeita, e o cache atualizado, quando muda qualquer item da chave:

* tipo de consulta e item pesquisado (CNPJ com ou sem pontuação, CPF completo ou mascarado e nome em maiúsculas ou minúsculas contam como o mesmo item; o CPF é gravado sempre mascarado no `cache.json`; no tipo `file`, vale o conteúdo do arquivo);
* nível (`--nivel`);
* qualificações consideradas (`QUALIFICACOES`);
* saídas pedidas (`--csv`, `--graphml`, `--gexf`, `--viz`, `--conexoes`, colunas e separador do CSV);
* carga da base: data de fim e quantidade de arquivos da `controle_carga`. Se a tabela não existir, vale a data de modificação e o tamanho do arquivo SQLite. Assim, depois de carregar os dados de um mês novo, o grafo é refeito sozinho.

Se algum arquivo listado no `cache.json` tiver sido apagado, a consulta também é refeita. Para forçar uma consulta nova, basta apagar o `cache.json` ou rodar sem `--cache`.

Como a pasta guarda o resultado de uma consulta por vez, use uma pasta por consulta que deve ficar em cache, por exemplo com o item e o nível no nome (`graficos/<cnpj>_n3`). Consultas diferentes na mesma pasta se substituem.

Exemplos passo a passo, com o conteúdo do `cache.json` e as pastas geradas, em [Cache do grafo: exemplos](#cache-do-grafo-exemplos).

### Cache do grafo: exemplos

Como o `--cache` do `consulta.py` funciona na prática e como os arquivos ficam no disco. As regras estão resumidas em [Cache](#cache). Os exemplos foram rodados com a amostra sintética dos testes (`tests/amostra.py`), e as saídas são as que o programa imprimiu. Nos comandos, o `--base` foi omitido.

#### 1. Primeira consulta: vai ao banco e grava o cache

```bash
python cnpj_full/consulta.py cnpj 11111111000272 graficos/11111111000272_n3 --nivel 3 --viz --cache
```
```
Consulta finalizada. Verifique o(s) arquivo(s) de saida na pasta "graficos/11111111000272_n3".
```

No disco:
```
graficos/
└── 11111111000272_n3/
    ├── grafo.html     (298 KB: o grafo, com o d3 embutido)
    └── cache.json     (900 bytes: a "etiqueta" do resultado)
```

O `cache.json` (lista de qualificações resumida):
```json
{
  "chave": {
    "versao_cache": 1,
    "tipo_consulta": "cnpj",
    "objeto_consulta": "11111111000272",
    "nivel": 3,
    "qualificacoes": ["05", "08", "10", "16", "...", "75"],
    "base": "carga:13:2026-11-02T04:17:52",
    "saidas": {"csv": false, "graphml": false, "gexf": false, "viz": true, "conexoes": null}
  },
  "arquivos": ["grafo.html"]
}
```

* `base` = quantidade de arquivos carregados e data de fim da última carga, lidas da `controle_carga`. É isso que amarra o cache à carga da base.
* `arquivos` = o que o cache entrega. O resultado é o próprio `grafo.html`; não existe um formato de cache à parte.

#### 2. Mesma consulta de novo: não toca no banco

```bash
python cnpj_full/consulta.py cnpj 11.111.111/0002-72 graficos/11111111000272_n3 --nivel 3 --viz --cache
```
```
Resultado reaproveitado do cache na pasta "graficos/11111111000272_n3".
```
O CNPJ com máscara conta como a mesma consulta. O `grafo.html` continua o mesmo arquivo (nem é regravado).

#### 3. Outro nível ou outra pessoa: outra pasta, outro cache

```bash
python cnpj_full/consulta.py cnpj 11111111000272 graficos/11111111000272_n1 --nivel 1 --viz --cache
python cnpj_full/consulta.py nome_socio "maria souza" graficos/socio_MARIA_SOUZA_n3 --nivel 3 --viz --csv --cache
```
No disco:
```
graficos/
├── 11111111000272_n1/
│   ├── cache.json
│   └── grafo.html
├── 11111111000272_n3/
│   ├── cache.json
│   └── grafo.html
└── socio_MARIA_SOUZA_n3/
    ├── cache.json
    ├── grafo.html
    ├── pessoas.csv      (pedido com --csv: também faz parte do cache)
    └── vinculos.csv
```
Cada pasta guarda **uma** consulta. Quem chama escolhe o nome da pasta, por exemplo `<cnpj>_n<nível>`. Se uma consulta diferente for gravada na mesma pasta (ex.: nível 1 em `..._n3`), ela substitui o resultado anterior: a chave não bate, os arquivos antigos são apagados e tudo é refeito.

#### 4. A Receita publica dados novos e você recarrega a base

Depois da carga nova, a `controle_carga` muda (no exemplo, o fim passou a ser `2027-02-15 03:10:00`):

```bash
python cnpj_full/consulta.py cnpj 11111111000272 graficos/11111111000272_n3 --nivel 3 --viz --cache
# Consulta finalizada ...           <- base mudou: refaz e regrava o cache
python cnpj_full/consulta.py cnpj 11111111000272 graficos/11111111000272_n3 --nivel 3 --viz --cache
# Resultado reaproveitado do cache  <- vale de novo, agora para a base nova
```
O `cache.json` passa a ter `"base": "carga:13:2027-02-15 03:10:00"`. O cache não tem prazo em dias: ele vale até a próxima carga, seja ela mensal ou trimestral.

#### 5. Consulta por `cpf_nome`

O item é o CPF seguido do nome, sem espaço. O CPF pode ir completo ou já mascarado, e o nome em maiúsculas ou minúsculas.

```bash
python cnpj_full/consulta.py cpf_nome "11165432100MARIA SOUZA" graficos/cpf_654321_MARIA_SOUZA_n3 --nivel 3 --viz --cache
# Consulta finalizada ...
python cnpj_full/consulta.py cpf_nome "***654321**maria souza" graficos/cpf_654321_MARIA_SOUZA_n3 --nivel 3 --viz --cache
# Resultado reaproveitado do cache ...
```

No `cache.json`, a chave fica com o CPF **sempre mascarado** e o nome em maiúsculas, como a RF publica:
```json
"tipo_consulta": "cpf_nome",
"objeto_consulta": "***654321**MARIA SOUZA",
"nivel": 3
```
Por isso as duas chamadas acima são a mesma consulta, e o CPF completo nunca é gravado em disco (LGPD).

No disco:
```
graficos/
└── cpf_654321_MARIA_SOUZA_n3/
    ├── cache.json
    └── grafo.html
```
Para o nome da pasta, use só os 6 dígitos do meio do CPF e troque espaços por `_`. Não use o `*`, porque ele não é aceito em nome de pasta no Windows.

O CPF sozinho não identifica o sócio, porque a RF só publica 6 dígitos. Por isso o `cpf_nome` é a forma certa de pedir o grafo de uma pessoa: `cpf` sozinho pode juntar pessoas diferentes, e `nome_socio` pode juntar homônimos.

#### Quando o cache é refeito

| Mudou...                                  | Resultado        |
|-------------------------------------------|------------------|
| nada                                      | reaproveita      |
| máscara do CNPJ, CPF completo ou mascarado, maiúsc./minúsc. do nome | reaproveita |
| item pesquisado ou tipo de consulta       | refaz            |
| `--nivel`                                 | refaz            |
| `QUALIFICACOES` no `config.py`            | refaz            |
| saídas pedidas (`--csv`, `--gexf`...)     | refaz            |
| carga da base (`controle_carga`)          | refaz            |
| algum arquivo da pasta foi apagado        | refaz            |
| rodou sem `--cache`                       | sempre refaz     |

Para forçar uma consulta nova: apagar o `cache.json` (ou a pasta) ou rodar sem `--cache`.

### Configuração (`cnpj_full/config.py`)

Variável | Descrição
-------- | ---------
`PATH_BD` | Banco SQLite padrão (pode ser trocado com `--base`). Vem de `CNPJ_DB_ARQUIVO` no `.env` ([qual banco a consulta usa](configuracao-env.md#qual-banco-a-consulta-usa))
`NIVEL_MAX_DEFAULT` | Profundidade padrão (pode ser trocada com `--nivel`)
`PATH_NAVEGADOR` | Caminho do navegador para abrir o `grafo.html` automaticamente. Vem de `CNPJ_NAVEGADOR` no `.env`. Vazio só gera o arquivo
`SEP_CSV` | Separador dos CSVs de saída e do arquivo de entrada do tipo `file`
`COLUNAS_CSV` | Colunas do `pessoas.csv`
`QUALIFICACOES` | Qualificações de sócio consideradas nos vínculos, com a descrição que aparece no grafo. Uma qualificação fora da lista é ignorada (ex: um procurador não vira vínculo se o código `17` for removido). Use `'TODAS'` para considerar qualquer qualificação

### Trabalhando direto com a classe RedeCNPJ

O `cnpj_full/consulta.py` é uma "casca" de linha de comando para a classe `RedeCNPJ`, de `cnpj_full/rede_cnpj.py`. É ela que navega pelo banco e monta o grafo com o `networkx`, além de converter a rede em DataFrames pandas e nos formatos de grafo.

```python
import sqlite3
from cnpj_full.rede_cnpj import RedeCNPJ  # rodando da raiz do projeto

con = sqlite3.connect('saida/CNPJ_full.db')
rede = RedeCNPJ(con, nivel_max=2)
rede.insere_pessoa(1, '00000000000191')         # PJ pelo CNPJ
rede.insere_com_cpf_ou_nome(nome='FULANO DE TAL')

print(rede.dataframe_pessoas())
print(rede.dataframe_vinculos())
rede.gera_gexf('rede.gexf')
```

O atributo `rede.G` é o grafo `networkx`, que pode ser enriquecido com outras fontes e analisado com os algoritmos da biblioteca (caminhos, centralidade, detecção de ciclos etc.).

### Sobre o CPF dos sócios e a LGPD

Por determinação legal, a RF publica o CPF dos sócios pessoas físicas **mascarado**: os três primeiros e os dois últimos dígitos são ocultados (ex: `***123456**`). Isso tem duas consequências:

* A busca por `cpf` compara só os 6 dígitos visíveis, então pode trazer pessoas diferentes. Para identificar uma pessoa, use `cpf_nome`.
* No grafo, a pessoa física é identificada pelo par CPF mascarado + nome.

Os dados são públicos, mas incluem dados pessoais (nomes de sócios, faixa etária). Use-os de acordo com a Lei Geral de Proteção de Dados (Lei 13.709/2018), com finalidade legítima e sem expor as pessoas indevidamente.

---

[← 4. Carga](04-carga.md) · [Próximo passo: 6. Atualização →](06-atualizacao.md)
