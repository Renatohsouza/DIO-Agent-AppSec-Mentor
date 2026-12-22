# Skills do DIO Agent — AppSec Mentor

## O que é uma skill

Uma **skill** é um guia passo a passo que ensina o agente a executar uma tarefa específica. Ela define o processo, os critérios e os cuidados que o agente deve seguir.

Cada skill fica em uma pasta dentro de `skills/`, com um arquivo `SKILL.md`. O registro na tabela da seção **Skills** do `AGENTS.md` informa ao agente quando utilizar cada habilidade.

## Como o agente utiliza as skills

O estudante não precisa chamar uma skill diretamente. Basta conversar naturalmente. O agente identifica a necessidade e aplica a habilidade correspondente.

Por exemplo, quando o estudante diz que não sabe por onde começar, o agente pode utilizar a skill `study-plan`.

Quando a conversa envolve segurança de aplicações, código ou infraestrutura, o agente deve utilizar obrigatoriamente a skill `vulnerability-analysis`.

## Skills disponíveis

| Skill | Finalidade |
|---|---|
| `study-plan` | Organizar planos de estudos. |
| `unblock-challenge` | Conduzir desafios com dicas graduais. |
| `explain-concept` | Explicar conceitos de tecnologia. |
| `web-search` | Pesquisar informações atuais e verificáveis. |
| `portfolio-review` | Revisar portfólios e repositórios. |
| `ai-builder-path` | Orientar a escolha de trilhas AI Builder. |
| `vulnerability-analysis` | Conduzir análises defensivas de vulnerabilidades, avaliação de riscos, correções e validações. |

A descrição detalhada de cada habilidade está em seu respectivo arquivo `SKILL.md`.

## Como criar uma nova skill

1. Crie uma pasta dentro de `skills/` com um nome curto em inglês, como `study-plan`.
2. Adicione um arquivo `SKILL.md` com os campos `name` e `description` no cabeçalho YAML.
3. Defina um processo claro, com etapas, critérios e limites operacionais.
4. Registre a nova skill na tabela da seção **Skills** do `AGENTS.md`.
5. Atualize também esta documentação.

Mantenha a skill objetiva. Ela é um roteiro de trabalho, não uma coleção de respostas prontas.