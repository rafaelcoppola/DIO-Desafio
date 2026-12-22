# DIO-Desafio

Repositório do desafio criativo da DIO focado na criação de um **Agente de Atendimento ao Cliente** para uma clínica de estética, utilizando um prompt estruturado e uma base de dados de preços em CSV como contexto.

## Estrutura do repositório

- [`meu-desafio-criativo.txt`](./meu-desafio-criativo.txt) — Prompt do agente de atendimento, definindo persona, escopo, tom de voz, regras de segurança e critérios de encaminhamento para atendimento humano.
- [`Lista de preços.csv`](./Lista%20de%20pre%C3%A7os.csv) — Tabela de procedimentos e valores utilizada como fonte de consulta pelo agente.

## Sobre o agente

O agente atua no chat do aplicativo de atendimento de uma clínica de estética, auxiliando clientes com pouca afinidade com tecnologia.

### Escopo de atendimento
- Orientar como agendar um procedimento.
- Informar o intervalo entre procedimentos.
- Consultar valores presentes no arquivo `Lista de preços.csv`.
- Informar o tempo mínimo de atendimento por procedimento (30 min).

### Diretrizes e regras
- **Tom e formato:** respostas objetivas e profissionais, com no máximo 5 linhas; listas numeradas para instruções com mais de uma etapa.
- **Privacidade e confiabilidade:** nunca solicitar CPF, endereço, telefone ou senhas; nunca inventar prazos ou valores; perguntar antes de responder quando faltar informação.
- **Encaminhamento humano:** direcionar para um atendente em casos de dúvidas sobre alergias, quando o cliente não encontrar o que procura no app ou quando o valor não constar no CSV — sempre explicando em uma frase o motivo e o que já foi registrado na conversa.

## Sobre a base de preços (`Lista de preços.csv`)

Arquivo CSV separado por ponto e vírgula (`;`) com as seguintes colunas:

| Coluna | Descrição |
| --- | --- |
| `id` | Identificador do procedimento |
| `name` | Nome do procedimento |
| `price` | Valor do procedimento (em reais) |
| `created_at` | Data/hora de criação do registro |
| `updated_at` | Data/hora da última atualização |
| `deleted_at` | Data/hora de exclusão lógica (quando aplicável) |

### Observações dos dados
- O arquivo contém 37 registros de procedimentos.
- Alguns registros possuem `price` como `NULL` (ex.: `Perianal`, `lateral da barba`, `Lateral`), casos em que o agente deve seguir a regra de encaminhamento para atendimento humano.
- Há um registro de teste marcado como excluído logicamente (`id=28`, `Testess`, com `deleted_at` preenchido).

## Como utilizar

1. Carregue o conteúdo de `meu-desafio-criativo.txt` como instrução de sistema (*system prompt*) na plataforma ou ferramenta de IA de sua preferência.
2. Anexe ou integre o arquivo `Lista de preços.csv` como base de conhecimento do agente.
3. Faça perguntas simulando um cliente (ex.: *"Quanto custa axilas?"*, *"Qual o tempo mínimo de sessão?"* ou *"Qual o valor de um procedimento que não está na tabela?"*) para validar o comportamento e as regras de encaminhamento.
