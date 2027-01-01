[← Voltar ao README](../README.md) · [← 2. Teste](02-teste.md)

# Etapa 3: Download dos arquivos da Receita

```bash
python cnpj_full/download.py --listar    # mostra a competência mais recente e os arquivos, sem baixar
python cnpj_full/download.py             # baixa tudo para dados/AAAA-MM/
```

São cerca de 7 GB de ZIPs por competência. Reserve espaço para os ZIPs e, pelo menos, o mesmo tanto para o banco que a [carga](04-carga.md) vai gerar. Pode rodar de novo à vontade: arquivos já baixados são pulados e um download interrompido continua de onde parou. No Docker, a pasta `dados/` fica dentro da pasta do projeto no seu computador.

No fim, o script mostra o comando da carga para a competência baixada (ex.: `dados/2026-10`). Nas próximas páginas, troque `AAAA-MM` pela competência que você baixou.

---

## Opções do download.py

O script `cnpj_full/download.py` baixa os dados abertos do CNPJ direto do servidor da Receita Federal (RF), sem precisar abrir o navegador.

```bash
python cnpj_full/download.py                         # competência mais recente, para dados/AAAA-MM/
python cnpj_full/download.py --listar                # só mostra a competência e os arquivos
python cnpj_full/download.py --competencia 2026-09   # uma competência específica
python cnpj_full/download.py --destino D:\cnpj       # outra pasta de destino (Windows)
python cnpj_full/download.py --filtro "Cnaes|Paises" # só alguns arquivos (expressão regular)
python cnpj_full/download.py https://outro.servidor/index.php/s/TOKEN   # outra URL
```

Para ver a ajuda com todos os argumentos: `python cnpj_full/download.py --help`. Sem argumentos o script não mostra a ajuda: ele já baixa a competência mais recente com as configurações padrão.

Argumento | Descrição | Padrão
--------- | --------- | ------
`url` | Endereço do compartilhamento da RF | `CNPJ_RF_URL` do `.env`, ou `https://arquivos.receitafederal.gov.br/index.php/s/YggdBLfdninEJX9`
`--destino` | Pasta onde salvar (relativa à pasta atual). Os arquivos vão para `<destino>/<AAAA-MM>/` | `CNPJ_PASTA_DOWNLOAD` do `.env`, ou `dados` (relativos à raiz do projeto)
`--competencia AAAA-MM` | Baixa essa competência em vez da mais recente | a mais recente
`--listar` | Mostra a competência escolhida e os arquivos com o tamanho, sem baixar |
`--filtro REGEX` | Baixa só os arquivos cujo nome casa com a expressão (sem diferenciar maiúsculas) | todos

Usa só a biblioteca padrão do Python (não precisa instalar nada além do `requirements.txt`), e funciona igual no Windows, no Linux e no Docker.

## Como a competência é escolhida

A RF publica os dados em um compartilhamento público do Nextcloud, com uma pasta por competência (ex: `2026-10/`). O script lista as pastas pelo WebDAV público do Nextcloud (`public.php/webdav`, usando o token do link como usuário) e:

1. entre as pastas com nome de data, entra na mais recente: primeiro as do tipo ano-mês (`2026-10`, `2026_10`, `202610`); se não houver, a do ano mais recente (`2026`) e, dentro dela, a do último mês (`10`, `10 - Outubro`, `Outubro`);
2. ignora as pastas que não têm nome de data (ex: `temp`, `regime_tributario`);
3. quando chega numa pasta sem subpastas de data, baixa **todos os arquivos** dela.

Também aceita:
* link do Nextcloud com subpasta: `https://host/index.php/s/TOKEN?dir=/Dados/Cadastros/CNPJ`;
* listagem de diretório comum (Apache/nginx), como a antiga `https://arquivos.receitafederal.gov.br/dados/cnpj/dados_abertos_cnpj/`.

## Pode rodar de novo à vontade

* Arquivo já baixado com o mesmo tamanho do servidor (e, se for ZIP, legível) é pulado.
* O download é gravado primeiro como `<arquivo>.part` e só é renomeado quando termina. Se cair a conexão ou você interromper (Ctrl+C), rode o mesmo comando: ele continua de onde parou (pedido HTTP `Range`). Se o servidor não aceitar continuar, recomeça aquele arquivo.
* Falhas de rede são tentadas de novo até 5 vezes, esperando 2, 4, 8 e 16 segundos.
* Cada ZIP é conferido ao final (o diretório interno do ZIP precisa ser legível). ZIP corrompido é apagado e o script avisa para rodar de novo.

## Proxy

O script usa o proxy das variáveis `HTTPS_PROXY`/`HTTP_PROXY` (e `NO_PROXY`), se estiverem definidas, como qualquer programa Python.

## Baixando à mão e o que vem em cada arquivo

Se preferir não usar o script e baixar à mão (do compartilhamento da RF ou do [portal dados.gov.br](https://dados.gov.br/dados/conjuntos-dados/cadastro-nacional-da-pessoa-juridica---cnpj)), baixe **todos os ZIPs da mesma competência** para uma pasta dedicada, sem renomear e sem descompactar:

Arquivos | Tabela gerada | Conteúdo
-------- | ------------- | --------
`Empresas0.zip` a `Empresas9.zip` | `empresa` | Dados da empresa (CNPJ básico, razão social, natureza jurídica, capital social, porte...)
`Estabelecimentos0.zip` a `Estabelecimentos9.zip` | `estabelecimento` | Matriz e filiais (CNPJ completo = `cnpj_basico` + `cnpj_ordem` + `cnpj_dv`), endereço, situação, CNAEs
`Socios0.zip` a `Socios9.zip` | `socios` | Quadro societário, vinculado ao CNPJ básico
`Simples.zip` | `simples` | Opção pelo Simples e pelo MEI
`Cnaes.zip`, `Motivos.zip`, `Municipios.zip`, `Naturezas.zip`, `Paises.zip`, `Qualificacoes.zip` | `cnae`, `moti`, `munic`, `natju`, `pais`, `quals` | Tabelas de domínio (`codigo`, `descricao`)

Cada ZIP contém um CSV sem cabeçalho, separado por `;`, com campos entre aspas e encoding latin-1, conforme o [dicionário de dados da RF](cnpj-metadados.pdf). O tipo de cada arquivo é reconhecido pelo nome (ex: `...EMPRECSV`, `...ESTABELE`, `...SOCIOCSV` ou `Empresas0.zip`).

---

[← 2. Teste](02-teste.md) · [Próximo passo: 4. Carga →](04-carga.md)
