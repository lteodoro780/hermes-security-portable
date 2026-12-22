# HERMES Security Portable

[![CI](https://github.com/lteodoro780/hermes-security-portable/actions/workflows/ci.yml/badge.svg)](https://github.com/lteodoro780/hermes-security-portable/actions/workflows/ci.yml)

Assistente portátil de IA local para diagnóstico defensivo de infraestrutura, suporte técnico e uso offline.

## Qual versão usar?

- Para baixar a **0.8.0**, acesse a [página da versão publicada](https://github.com/lteodoro780/hermes-security-portable/releases/tag/v0.8.0). Consulte as instruções que acompanham o pacote.
- Para trabalhar com o **código da `main`**, siga o guia abaixo. Esta árvore corresponde à [0.7.0](src/hermes/__init__.py). O código da 0.8.0 está em [release/0.8.0-source](https://github.com/lteodoro780/hermes-security-portable/tree/release/0.8.0-source).

## Recursos

- chat local via `llama.cpp` e modelo GGUF;
- diagnóstico de rede;
- detecção automática de hardware;
- perfis `fast`, `balanced` e `quality`;
- base de conhecimento TXT, MD, JSON e LOG;
- leitura opcional de PDF;
- busca local mesmo sem IA;
- monitoramento de CPU, memória, disco e rede;
- gráficos, alertas e histórico SQLite;
- backup local;
- nenhuma correção automática.

## Início rápido no Windows

Coloque, opcionalmente:

```text
tools/llama.cpp/llama-server.exe
models/model.gguf
```

Execute:

```bat
Iniciar-HERMES.bat
```

A interface abre em `http://127.0.0.1:8765`.

Sem o modelo, o monitoramento e a busca na base continuam funcionando.

## Dependências opcionais

```bat
scripts\windows\00-instalar-dependencias-opcionais.bat
```

- `psutil`: métricas e rede detalhadas;
- `pypdf`: extração de texto de PDFs.

O programa não deve deixar de abrir quando essas bibliotecas estiverem ausentes.

## Base de conhecimento

Coloque documentos em `knowledge/`. Subpastas viram coleções. Na interface, abra **Conhecimento** e clique em **Reindexar pasta**.

## Dados locais

- `data/hermes.db`: histórico, alertas e documentos;
- `reports/`: diagnósticos gerados;
- `backups/`: cópias de segurança;
- `config/runtime.json`: seleção opcional de perfil.

## Segurança

Use somente em equipamentos próprios ou ambientes autorizados. O HERMES 0.7.0 não executa correções automáticas nem comandos arbitrários gerados pela IA.

Consulte [`docs/VERSAO-0.7.0.md`](docs/VERSAO-0.7.0.md) para o histórico consolidado.

## Verificar o código da main

Em um ambiente virtual, na raiz do repositório, execute os mesmos passos do [CI](.github/workflows/ci.yml) com Python 3.11 ou 3.12. Os testes funcionam sem um modelo GGUF.

```sh
python -m compileall -q src tests
python -m pip install pytest==9.2.0
python -m pytest -q
```
