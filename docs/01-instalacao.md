[← Voltar ao README](../README.md)

# Etapa 1: Instalação

O caminho completo tem seis etapas, cada uma numa página. As duas primeiras levam poucos minutos e usam o banco de teste que já vem no repositório. As outras trabalham com a base real da Receita Federal (RF), que tem dezenas de GB e leva horas para carregar.

```mermaid
flowchart LR
    I["1. Instalação<br/>Windows, Linux ou Docker"] --> T["2. Teste<br/>banco de teste, sem internet"]
    T --> D["3. Download<br/>ZIPs da RF, ~7 GB"]
    D --> C["4. Carga<br/>SQLite ou PostgreSQL"]
    C --> R["5. Consultas<br/>e grafo com os dados reais"]
    R --> A["6. Atualização<br/>competência nova"]
    A -.-> D
```

1. **Instalação** (esta página)
2. [Teste do ambiente](02-teste.md)
3. [Download dos arquivos da Receita](03-download.md)
4. [Carga no banco](04-carga.md)
5. [Consultas e grafo](05-consultas.md)
6. [Atualização com uma competência nova](06-atualizacao.md)

Se algo der errado, veja [Problemas comuns](problemas-comuns.md).

**Como ler os comandos.** Todos rodam na raiz do projeto e usam `python`. Com o ambiente virtual ativado, `python` e `python3` são o mesmo; no Windows o comando é `python` ou `py`. Nos ambientes Docker, coloque `docker compose run --rm cnpj-full` antes de cada comando (ex.: `docker compose run --rm cnpj-full python cnpj_full/consulta.py ...`).

---

## 1.1 Baixe o projeto e crie o `.env`

Em todos os ambientes é preciso o [Git](https://git-scm.com/downloads). Clone o repositório e crie o `.env` a partir do exemplo:

```bash
git clone https://github.com/bjverde/CNPJ-full.git
cd CNPJ-full
cp .env.example .env                 # Linux, macOS e WSL
copy .env.example .env               # Windows (cmd)
Copy-Item .env.example .env          # Windows (PowerShell)
```

Use só a linha de cópia do seu sistema. O `.env` já vem pronto para o teste: as consultas usam o banco de teste. Ele só precisa ser mexido nas etapas 4 e 5, e tudo o que ele aceita está em [Arquivo .env](configuracao-env.md).

## 1.2 Escolha o ambiente

Ambiente | Quando usar
-------- | -----------
[Windows](#windows) | Python instalado no Windows
[Linux](#linux) | Python instalado no Linux (ou no WSL)
[Docker no Windows](#docker-no-windows) | Docker Desktop, sem instalar Python
[Docker no Linux](#docker-no-linux) | Docker Engine, sem instalar Python. Também é a melhor opção no Windows para carregar a base completa, com o projeto dentro do WSL

Sem Docker, é preciso o **Python 3.13 ou superior** (versão mínima do projeto) e as bibliotecas do `requirements.txt` (`pandas`, `numpy`, `numexpr`, `networkx`, `python-dotenv` e `psycopg[binary]`), instaladas num ambiente virtual.

Para usar o CNPJ-full junto com o sistema web [cnpjrfb](https://github.com/bjverde/cnpjrfb), veja também [Uso dentro do cnpjrfb](cnpjrfb.md).

### Windows

Instale o Python 3.13 ou superior pelo [python.org](https://www.python.org/downloads/windows/) (marque *Add python.exe to PATH*). O PowerShell pode recusar o `Activate.ps1` (*a execução de scripts foi desabilitada neste sistema*); para evitar isso, libere os scripts só para o seu usuário antes. Na pasta do projeto, no PowerShell:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
py -m venv .venv
.venv\Scripts\Activate.ps1          # no cmd: .venv\Scripts\activate.bat
python -m pip install -r requirements.txt
```

Nos comandos, as barras podem ser `/` ou `\` (`cnpj_full/consulta.py` ou `cnpj_full\consulta.py`). A `.venv` do Windows não serve dentro do Docker, mas pode ficar na pasta: a imagem Docker não a usa.

### Linux

O Debian 13 já vem com o Python 3.13:

```bash
sudo apt install python3 python3-venv git
python3 --version    # precisa ser 3.13 ou superior
```

Distribuições com Python mais antigo (ex.: Ubuntu 24.04 vem com 3.12, Debian 12 com 3.11) precisam instalar o 3.13 à parte (ex.: `pyenv` ou, no Ubuntu, o PPA deadsnakes) e criar o ambiente virtual com ele (`python3.13 -m venv .venv`), ou usar o Docker.

O ambiente virtual é obrigatório no Debian 12/13 e no Ubuntu 23.04 ou mais novo: `pip install` direto no Python do sistema dá o erro *externally-managed-environment* (PEP 668). Na pasta do projeto:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Sem ativar o venv, use o caminho completo: `.venv/bin/python cnpj_full/consulta.py ...` (útil em cron e scripts).

### Docker no Windows

Instale o [Docker Desktop](https://www.docker.com/products/docker-desktop/) (com WSL 2). Não precisa de Python no Windows. Na pasta do projeto, no PowerShell:

```powershell
docker compose build
```

O [`Dockerfile`](../Dockerfile) cria uma imagem só com o Python 3.13 e as bibliotecas. O código **não é copiado para a imagem**: o [`docker-compose.yml`](../docker-compose.yml) monta a pasta do projeto em `/app`. Assim os resultados aparecem na pasta do projeto no Windows e mudanças no código valem sem refazer a imagem.

Observações:

* Não é preciso definir `CNPJ_UID`/`CNPJ_GID`: o Docker Desktop já grava os arquivos como seu usuário.
* **Não crie venv na pasta do projeto pelo container.** Um venv criado no volume do Windows fica sem `pip` funcionando. As bibliotecas já estão na imagem, fora do volume.
* Arquivos no disco do Windows (`C:\...`, `D:\...`) acessados pelo container são bem mais lentos. Para o banco de teste não faz diferença; para a [carga da base completa](04-carga.md), prefira deixar o projeto e os dados dentro do WSL (ex.: `\\wsl$\Ubuntu\home\voce\CNPJ-full`) e seguir o [Docker no Linux](#docker-no-linux).
* O `.gitattributes` mantém `Dockerfile` e `*.yml` com quebra de linha LF mesmo clonando no Windows.

### Docker no Linux

Instale o Docker Engine com o plugin `docker compose` (ou o Docker Desktop no Linux). Vale também para o WSL 2 com o projeto dentro do Linux do WSL. Na pasta do projeto, depois de criar o `.env` ([1.1](#11-baixe-o-projeto-e-crie-o-env)):

```bash
# Seu usuário no container, para os arquivos gerados não ficarem do root
printf 'CNPJ_UID=%s\nCNPJ_GID=%s\n' "$(id -u)" "$(id -g)" >> .env
docker compose build
```

Observações:

* Sem `CNPJ_UID`/`CNPJ_GID`, o container roda como root e os arquivos gerados ficam do root (para apagar, só com `sudo`). A pasta do projeto precisa ser gravável pelo seu usuário.
* Com SELinux ativo (Fedora, RHEL, Rocky), acrescente `:z` ao volume (`- ./:/app:z`) se aparecer *Permission denied* dentro do container.
* Sem compose, o equivalente de `docker compose run --rm cnpj-full` é:

  ```bash
  docker build -t cnpj-full .
  docker run --rm --user "$(id -u):$(id -g)" -v "$PWD":/app -w /app cnpj-full python cnpj_full/consulta.py ...
  ```

---

[Próximo passo: 2. Teste do ambiente →](02-teste.md)
