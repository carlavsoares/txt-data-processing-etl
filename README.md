# TXT Data Processing ETL

Pipeline em Python para extração, tratamento, conferência e conversão de arquivos `.TXT` posicionais utilizados em rotinas contábeis.

O projeto automatiza parte de um processo originalmente manual, no qual dados de um arquivo `.TXT` eram tratados em Excel e depois convertidos novamente para um novo `.TXT` no layout aceito pelo sistema Domínio/Thomson Reuters.

> Os arquivos de exemplo deste repositório utilizam dados fictícios. Nenhum dado real, sensível ou de cliente deve ser versionado.

---

## Objetivo

Automatizar o processamento de arquivos `.TXT` posicionais, transformando dados brutos em:

1. planilha Excel tratada para revisão;
2. planilha Excel revisada pelo usuário responsável;
3. arquivo `.TXT` final no layout de importação do sistema Domínio.

---

## Contexto do problema

O processo original era realizado manualmente em Excel.

De forma resumida, o fluxo consistia em:

1. receber ou extrair um arquivo `.TXT`;
2. copiar os dados para uma planilha Excel;
3. separar campos como data, conta débito, conta crédito, valor, histórico e código da empresa;
4. realizar conferências auxiliares;
5. corrigir ou ajustar informações quando necessário;
6. concatenar os dados em um novo formato;
7. gerar manualmente um arquivo `.TXT` final para importação.

Esse fluxo era repetitivo, sujeito a erros e difícil de auditar.

---

## Estratégia atual do projeto

Este projeto foi estruturado para apoiar uma transição gradual entre um processo manual em Excel e uma automação mais completa.

A automação direta de ponta a ponta é uma evolução prevista, mas a versão atual mantém uma etapa intermediária de conferência em Excel. Essa escolha permite validar os dados extraídos antes da geração final do arquivo `.TXT` de importação.

Essa abordagem reduz riscos operacionais, principalmente porque o arquivo final será utilizado em um sistema contábil e pode impactar lançamentos financeiros.

O fluxo atual prioriza:

* validação humana antes da importação;
* rastreabilidade entre etapas;
* separação entre dados brutos, dados tratados, dados revisados e arquivos concluídos;
* facilidade de conferência pelo usuário responsável;
* evolução segura de um processo manual para um processo automatizado.

---

## Etapas do fluxo

```text
1. Tratamento de Dados
   Arquivos TXT brutos aguardando processamento.

2. Dados Tratados para Revisão
   Planilhas Excel geradas pelo Python para conferência.

3. Dados Revisados
   Planilhas ajustadas ou aprovadas após revisão.

4. Tratamento de Dados Concluídos
   Arquivos TXT finais gerados no layout de importação.
```

---

## Exemplo de entrada

Exemplo fictício de estrutura do arquivo `.TXT` original:

```text
020000001X02/01/2023
030000002000014700000090000000001850880000000PGT. SAL. 12/2022 FUNC. Otto Novaes Almeida - Lote 123.11
0001752
```

Neste exemplo:

| Campo         | Descrição                             |
| ------------- | ------------------------------------- |
| `020...`      | linha com data do lançamento          |
| `030...`      | linha com dados contábeis e histórico |
| `0001752`     | código da empresa                     |
| `PGT. SAL...` | histórico do lançamento               |

---

## Exemplo de saída

Formato final esperado para importação:

```text
02/01/2023;147;9;1850,88;;PGT. SAL. 12/2022 FUNC. OTTO NOVAES ALMEIDA - LOTE 123.11;1;1752;0;0
```

Layout:

```text
DATA;DEBITO;CREDITO;VALOR;;HISTORICO;LOTE;CODIGO_EMPRESA;0;0
```

---

## Tecnologias utilizadas

* Python
* pandas
* openpyxl
* pathlib
* re

---

## Estrutura do projeto

```text
txt-data-processing-etl/
│
├── data/
│   ├── 1-tratamento-de-dados/
│   │   └── .gitkeep
│   │
│   ├── 2-dados-tratados-para-revisao/
│   │   └── .gitkeep
│   │
│   ├── 3-dados-revisados/
│   │   └── .gitkeep
│   │
│   ├── 4-tratamento-concluido/
│   │   └── .gitkeep
│   │
│   └── reference/
│       └── .gitkeep
│
├── examples/
│   ├── Dados_Ficticios_012023.TXT
│   ├── contas_bancarias_exemplo.xlsx
│   └── importar_dominio_exemplo.txt
│
├── src/
│   ├── config.py
│   ├── extract_transform_txt.py
│   ├── generate_conference_excel.py
│   └── generate_dominio_txt.py
│
├── docs/
│   └── layout_dominio_exemplo.md
│
├── .gitignore
├── requirements.txt
├── README.md
└── LICENSE
```

---

## Descrição das pastas

| Pasta                                 | Finalidade                                           |
| ------------------------------------- | ---------------------------------------------------- |
| `data/1-tratamento-de-dados/`         | recebe arquivos `.TXT` brutos para processamento     |
| `data/2-dados-tratados-para-revisao/` | armazena planilhas Excel geradas para conferência    |
| `data/3-dados-revisados/`             | armazena planilhas revisadas ou corrigidas           |
| `data/4-tratamento-concluido/`        | armazena arquivos `.TXT` finais gerados              |
| `data/reference/`                     | armazena arquivos auxiliares, como tabelas de contas |
| `examples/`                           | contém arquivos fictícios para demonstração          |
| `src/`                                | contém os scripts Python do pipeline                 |
| `docs/`                               | contém documentação complementar                     |

---

## Segurança e privacidade

Este projeto não deve conter dados reais.

As pastas em `data/` representam o fluxo operacional, mas não devem versionar arquivos reais em repositórios públicos.

Antes de publicar qualquer alteração no GitHub:

* utilize apenas dados fictícios;
* revise arquivos `.TXT`, `.xlsx`, `.csv`, `.env` e logs;
* confira os arquivos rastreados com `git status`;
* confira os arquivos versionados com `git ls-files`;
* nunca publique arquivos reais de clientes, funcionários, fornecedores ou empresas.

Arquivos reais devem permanecer fora do repositório.

---

## Limitações conhecidas

* O parser depende da estrutura posicional do arquivo `.TXT`.
* Mudanças no layout de origem podem exigir ajustes nos índices de extração.
* A etapa de revisão humana ainda é necessária nesta versão.
* O projeto não substitui a validação final do usuário responsável antes da importação.
* O layout final foi criado com base no formato informado para importação no sistema Domínio.

---

## Próximas melhorias

* Criar testes automatizados com `pytest`.
* Adicionar validação automática de layout.
* Gerar relatório de inconsistências.
* Criar logs de processamento.
* Criar interface simples para seleção de arquivos.
* Permitir configuração dos campos por arquivo `.yaml` ou `.json`.
* Automatizar movimentação entre pastas do fluxo.
* Evoluir para execução de ponta a ponta após validação do processo.

---

## Status do projeto

Em desenvolvimento.

Este projeto nasceu como uma automação prática para reduzir retrabalho manual em uma rotina contábil recorrente, mantendo uma etapa de conferência para segurança operacional.

---

## Licença

Este projeto está licenciado sob os termos da licença MIT.
