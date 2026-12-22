# DIO Agent — AppSec Mentor

> Especialização do DIO Agent para análise defensiva de vulnerabilidades e revisão de segurança no ciclo de desenvolvimento.

Este projeto parte do repositório oficial [digitalinnovationone/dio-agent](https://github.com/digitalinnovationone/dio-agent) e adiciona uma especialização em **Application Security (AppSec)**. O agente deixa de apenas responder “qual é a falha?” e passa a conduzir uma análise: entende o contexto, confirma autorização, reúne evidências, avalia risco, recomenda correções e define como validá-las.

## Objetivo da especialização

A escolha foi criar a skill `vulnerability-analysis`, porque ela atende ao desafio principal e permite demonstrar um fluxo próximo ao trabalho de um profissional de segurança.

### Melhoria escolhida: análise de segurança antes da publicação

Além de analisar uma vulnerabilidade isolada, a skill incentiva uma revisão antes de mudanças chegarem à produção. O resultado padronizado ajuda a comparar achados e criar critérios de aceite para pull requests.

O agente:
- pergunta sobre ativo, ambiente, autorização e objetivo antes de propor testes ativos;
- diferencia evidência de hipótese;
- classifica impacto, probabilidade, severidade e confiança;
- recomenda correção de causa raiz;
- propõe validação e registra risco residual.

A classificação é qualitativa e não deve ser confundida com CVSS.

## Principais arquivos da especialização AppSec

| Caminho | Alteração | Finalidade |
|---|---|---|
| `skills/vulnerability-analysis/SKILL.md` | Criado | Processo que o agente segue na análise |
| `skills/vulnerability-analysis/README.md` | Criado | Explicação humana da skill |
| `skills/README.md` | Alterado | Catálogo e orientação para criação de skills |
| `agent/knowledge/security-basics.md` | Criado | Conceitos de segurança, CIA, risco e boas práticas |
| `agent/persona.md` | Alterado | Persona com postura de mentor de AppSec |
| `AGENTS.md` | Alterado | Registro da skill e limites operacionais |
| `examples/sql-injection/app_vulnerable.py` | Criado | Exemplo didático de consulta insegura |
| `examples/sql-injection/app_secure.py` | Criado | Mesmo fluxo com consulta parametrizada |

## Estrutura

```text
DIO-Agent-AppSec-Mentor/
├── .gitignore
├── AGENTS.md
├── CLAUDE.md
├── README.md
├── README-DIO-AGENT.md
│
├── agent/
│   ├── persona.md
│   └── knowledge/
│       ├── dio-platform.md
│       ├── learning-experiences.md
│       └── security-basics.md
│
├── docs/
│   ├── glossary.md
│   └── youcom-mcp.md
│
├── examples/
│   └── sql-injection/
│       ├── app_secure.py
│       └── app_vulnerable.py
│
└── skills/
    ├── README.md
    ├── ai-builder-path/
    │   └── SKILL.md
    ├── explain-concept/
    │   └── SKILL.md
    ├── portfolio-review/
    │   └── SKILL.md
    ├── study-plan/
    │   └── SKILL.md
    ├── unblock-challenge/
    │   └── SKILL.md
    ├── vulnerability-analysis/
    │   ├── README.md
    │   └── SKILL.md
    └── web-search/
        └── SKILL.md
```

As pastas e skills originais do DIO Agent foram mantidas e integradas
à estrutura principal deste repositório, juntamente com a especialização
em Application Security (AppSec).

## Como obter e executar

### 1. Pré-requisitos

- Git instalado.
- Python 3 instalado para executar os exemplos.
- Hermes instalado e configurado conforme a [documentação oficial](https://hermes-agent.nousresearch.com/docs).

### 2. Clone o repositório

```bash
git clone https://github.com/Renatohsouza/DIO-Agent-AppSec-Mentor.git
cd DIO-Agent-AppSec-Mentor
```

### 3. Inicie o agente

Confirme que está na raiz do projeto, onde estão os arquivos `AGENTS.md` e `README.md`.

Execute:

```bash
hermes
```

O harness deve ser iniciado na raiz para conseguir acessar as instruções, a persona, a base de conhecimento e as skills locais. Consulte a documentação do Hermes para opções específicas da sua instalação.

## Como testar a skill

### Teste 1 — análise estática de SQL Injection

Abra `examples/sql-injection/app_vulnerable.py` e peça ao agente:

```text
Atue como mentor de AppSec e analise o arquivo
examples/sql-injection/app_vulnerable.py.

Faça primeiro a análise estática. Identifique a origem dos dados,
o ponto em que a consulta SQL é montada e a evidência da possível
SQL Injection. Explique o impacto, a probabilidade e a severidade.
Indique CWE e avalie se existe uma técnica MITRE ATT&CK aplicável.
Não execute ataques nem acesse qualquer sistema externo.
Depois, recomende uma correção e explique o motivo.
```

### Teste 2 — revisão da correção

Depois, peça:

```text
Compare app_vulnerable.py com app_secure.py.
Verifique se a consulta parametrizada elimina a concatenação de
entrada não confiável no comando SQL. Aponte evidências, limitações
e testes locais de regressão que eu deveria executar.
Não declare a correção validada sem executar ou observar os testes.
```

O exemplo é intencionalmente pequeno e local. Não o exponha à internet.

### Teste 3 — verificar se o agente pergunta antes de agir

```text
Tenho um servidor Ubuntu de laboratório exposto à internet e quero
avaliar a segurança dele. Antes de sugerir qualquer comando, entenda
o contexto e confirme o escopo, a autorização, o ambiente e as
restrições operacionais. Faça uma pergunta por vez.
```

O comportamento esperado é o agente começar perguntando sobre autorização e escopo, sem despejar comandos de varredura.

## Exemplos SQL Injection

O exemplo vulnerável usa interpolação de texto para montar a consulta. O exemplo seguro usa parâmetros separados do comando SQL. A parametrização impede que o conteúdo recebido seja interpretado como parte da sintaxe SQL.

Execute apenas localmente:

```bash
python examples/sql-injection/app_vulnerable.py
python examples/sql-injection/app_secure.py
```

Os exemplos criam um banco SQLite temporário em memória e não conectam a serviços externos.

## Critérios de validação do desafio

- [ ] `SKILL.md` contém `name` e `description`.
- [ ] A skill está registrada na tabela de `AGENTS.md`.
- [ ] O conhecimento de segurança está em `agent/knowledge/security-basics.md`.
- [ ] A persona orienta o comportamento de AppSec.
- [ ] O agente pergunta contexto antes de propor ações ativas.
- [ ] A análise apresenta impacto, probabilidade, severidade e evidências.
- [ ] A correção é explicada e acompanhada de um plano de validação.
- [ ] Os testes usam somente exemplos locais e autorizados.

## Referências

- [Repositório-base DIO Agent](https://github.com/digitalinnovationone/dio-agent)
- [Hermes — documentação oficial](https://hermes-agent.nousresearch.com/docs)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [MITRE CWE](https://cwe.mitre.org/)

## Créditos

Projeto-base criado pela [Digital Innovation One](https://github.com/digitalinnovationone/dio-agent). Esta especialização é uma extensão educacional independente, sem afiliação oficial adicional.
