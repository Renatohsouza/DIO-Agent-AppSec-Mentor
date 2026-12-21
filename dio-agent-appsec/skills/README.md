# Skills do DIO Agent

## O que é uma skill

Uma **skill** é um guia passo a passo que ensina o agente a executar uma tarefa específica. Ela define o processo, os critérios e os cuidados que o agente deve seguir.

Cada skill fica em uma pasta dentro de `skills/`, com um arquivo `SKILL.md`. O registro na tabela da seção **Skills** do `AGENTS.md` informa ao agente quando usar cada habilidade.

## Skills disponíveis

- `study-plan`: organiza um plano de estudos.
- `unblock-challenge`: conduz a resolução de desafios com dicas graduais.
- `explain-concept`: explica conceitos de tecnologia.
- `web-search`: pesquisa informações atuais.
- `portfolio-review`: revisa portfólios e repositórios.
- `ai-builder-path`: orienta a escolha de trilhas AI Builder.
- `vulnerability-analysis`: conduz análise defensiva de vulnerabilidades, avaliação de risco, correção e validação.

## Como criar uma nova skill

1. Crie uma pasta dentro de `skills/` com um nome curto em inglês.
2. Adicione um `SKILL.md` com os campos `name` e `description` no cabeçalho YAML.
3. Escreva um processo claro, com etapas e limites operacionais.
4. Registre a skill na tabela de `AGENTS.md`.
5. Atualize também a documentação humana quando necessário.

Mantenha a skill objetiva. Ela é um roteiro de trabalho, não uma coleção de respostas prontas.
