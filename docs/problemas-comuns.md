[← Voltar ao README](../README.md)

# Problemas comuns

Sintoma | Causa e solução
------- | ---------------
`can't open file '.../consulta.py': No such file or directory` | O código fica na pasta `cnpj_full/`. Use `python cnpj_full/consulta.py ...` a partir da raiz do projeto (ou o caminho completo de qualquer pasta).
`ERRO: banco SQLite nao encontrado: ...` | O caminho do banco está errado. Veja o caminho mostrado e [qual banco a consulta usa](configuracao-env.md#qual-banco-a-consulta-usa). No `.env` o caminho relativo parte da raiz do projeto.
`no such table: estabelecimento` | O arquivo existe mas está vazio ou não é uma base do CNPJ-full (ex.: um `.db` vazio criado por engano). Confira o caminho e, se o arquivo estiver vazio, apague-o.
`error: externally-managed-environment` | `pip install` no Python do sistema (Debian 12/13, Ubuntu 23.04+). Use um venv ([Linux](01-instalacao.md#linux)) ou, em Docker, a imagem deste repositório ou um venv em `/opt` ([outra imagem](cnpjrfb.md#docker-com-outra-imagem)).
`No module named pip` / venv sem pip | venv criado no volume do Windows por dentro do container. Apague a pasta do venv e use a imagem deste repositório (sem venv) ou um venv em `/opt`.
`No module named 'pandas'` (ou `networkx`) | Bibliotecas não instaladas no Python usado. Ative o venv e rode `pip install -r requirements.txt`.
`python3` não encontrado no Windows | No Windows use `python` ou `py`.
Arquivos gerados pertencem ao root (Linux) | Defina `CNPJ_UID` e `CNPJ_GID` no `.env` ([Docker no Linux](01-instalacao.md#docker-no-linux)).
`Permission denied` ao gravar no volume (Linux) | A pasta do projeto não é gravável pelo usuário do container, ou SELinux: use `:z` no volume.
Caminho do Windows no `.env` com caractere estranho | Aspas duplas com `\`. Use barras normais `D:/dados/x.db` ou aspas simples.
O grafo abre em branco | Abra o `grafo.html` direto do disco num navegador atual (Chrome, Edge, Firefox). Ele não precisa de internet nem de servidor web.
