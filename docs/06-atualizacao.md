[← Voltar ao README](../README.md) · [← 5. Consultas](05-consultas.md)

# Etapa 6: Atualização com uma competência nova

A RF publica os dados de novo de tempos em tempos, numa pasta nova por competência (`AAAA-MM`). Para atualizar a base, repita as etapas 3 a 5 com a competência nova.

## 6.1 Baixe a competência nova

```bash
python cnpj_full/download.py --listar    # confira se já saiu uma competência mais nova que a sua
python cnpj_full/download.py             # baixa para dados/AAAA-MM/ (uma pasta nova)
```

## 6.2 Carregue de novo

A carga **apaga e recria** as tabelas do banco de destino: durante as horas da carga, quem consulta esse banco vê dados incompletos. Há dois jeitos de fazer:

* **Num banco novo (recomendado para SQLite):** carregue numa pasta nova e só troque o banco das consultas quando a carga terminar sem divergências.

  ```bash
  python cnpj_full/carga.py dados/AAAA-MM sqlite saida/AAAA-MM --dir
  ```

  Depois, no [`.env`](configuracao-env.md): `CNPJ_DB_ARQUIVO=saida/AAAA-MM/CNPJ_full.db`. O banco antigo pode ser apagado quando a nova base estiver conferida.

* **No mesmo banco:** rode o mesmo comando da [etapa 4](04-carga.md) com a pasta nova (`dados/AAAA-MM`). No PostgreSQL é sempre assim, no schema do `.env`.

Os ZIPs da competência anterior (`dados/AAAA-MM` antiga) não são mais usados e podem ser apagados.

## 6.3 O grafo se atualiza sozinho

Quem usa `--cache` não precisa apagar nada: o cache guarda a carga da base (tabela `controle_carga`) e, quando ela muda, a consulta é refeita na próxima vez que for pedida. Veja o [exemplo 4 do cache](05-consultas.md#4-a-receita-publica-dados-novos-e-você-recarrega-a-base). Se trocou de arquivo SQLite (primeira opção acima), a base também muda e o cache é refeito.

---

[← 5. Consultas](05-consultas.md) · [Voltar ao README](../README.md)
