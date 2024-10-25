# Plataforma de Monitoramento de Refeições e Nutrição

## Especificação de Requisitos de Software - Versão 1.0

### Histórico de Revisão

| Data       | Versão | Descrição                             | Autor                       |
|------------|--------|---------------------------------------|-----------------------------|
| 19/09/2024 | 1.0    | Especificação do Cenário              | Raphael Grizante da Silva   |
| 21/09/2024 | 1.1    | Alteração dos requisitos              | Raphael Grizante da Silva   |
| 01/10/2024 | 1.2    | Revisão conforme feedback recebido    | Raphael Grizante da Silva   |
| 20/10/2024 | 1.3    | Inclusão de Critérios de Avaliação    | Raphael Grizante da Silva   |

---

## Sumário

- Objetivo do Documento
- Definições, Acrônimos e Abreviações
- Caso de Uso - Nome do Caso de Uso
- Regras de Negócio Casos de Uso

---

## Especificação de Requisitos de Software

### Objetivo do Documento

Este documento define e descreve os requisitos funcionais do sistema de avaliação de nutricionistas, incluindo os casos de uso entre clientes, nutricionistas e o sistema. Serve como guia para o desenvolvimento e validação das funcionalidades, garantindo uma coleta eficiente e estruturada de avaliações e feedbacks.

### Definições, Acrônimos e Abreviações

- *Cliente*: Usuário que recebe serviços nutricionais e fornece avaliações.
- *Nutricionista*: Profissional que fornece orientação nutricional e recebe feedback.
- *Avaliação*: Notas e comentários dados pelo cliente sobre critérios como consulta, plano, plataforma e nutricionista.
- *Sistema*: Plataforma digital para coleta e gerenciamento de avaliações.
- *Feedback*: Comentário do cliente sobre o atendimento.
- *Consulta*: Reunião (presencial ou virtual) entre cliente e nutricionista.

---

## Especificação do Cenário

### Caso de Uso - Avaliar Nutricionista

- *Identificador*: UC002
- *Nome*: Avaliar Nutricionista
- *Atores*: Cliente, Sistema
- *Sumário*: O cliente avalia o nutricionista e a eficácia do plano nutricional após uma consulta.
- *Complexidade*: Média

#### Regras de Negócio

1. O cliente só pode avaliar nutricionistas após uma consulta.
2. A avaliação deve incluir uma nota de 1 a 5 e, opcionalmente, um comentário.
3. O sistema valida se a consulta foi realizada antes de permitir a avaliação.

#### Pré-condições

- O cliente deve estar autenticado.
- O cliente deve ter realizado uma consulta com o nutricionista.

#### Pós-condição

- A avaliação é registrada no sistema e associada ao perfil do nutricionista.
- O sistema atualiza estatísticas e KPIs do nutricionista.

#### Pontos de Inclusão

Incluir um fluxo para feedback detalhado sobre cada aspecto avaliado.

#### Pontos de Extensão

Estender o caso de uso para cobrir avaliações contínuas durante o tratamento.

---

### Fluxo Principal

| Passo | Ação do Ator                                          | Ação do Sistema                                                                 |
|-------|-------------------------------------------------------|---------------------------------------------------------------------------------|
| 1     | Cliente acessa o sistema e escolhe "Avaliar Nutricionista". | Sistema exibe uma lista de consultas realizadas.                                |
| 2     | Cliente seleciona o nutricionista a ser avaliado.     | Sistema apresenta formulário para nota e comentário.                           |
| 3     | Cliente insere a nota e comentário.                   | Sistema valida e verifica se a consulta foi realizada.                         |
| 4     | Cliente confirma a avaliação.                         | Sistema registra avaliação e envia confirmação.                                |
| 5     | Cliente recebe mensagem de sucesso.                   | Sistema atualiza estatísticas do nutricionista.                                 |

---

### Fluxos Alternativos e de Exceção

- *Alternativo - Passo 4*: Caso o cliente não selecione um nutricionista ou plano, o sistema exibe uma mensagem de erro.
- *Exceção - Passo 2*: Se não houver consultas válidas, o sistema informa que não há consultas disponíveis para avaliação.

---

## Regras de Negócio Casos de Uso

| Número | Regra de Negócio                                                                                     |
|--------|------------------------------------------------------------------------------------------------------|
| RN1    | O cliente só pode avaliar após consulta.                                                             |
| RN2    | A avaliação inclui nota de 1 a 5 para cada critério.                                                 |
| RN3    | Validação se a consulta foi realizada.                                                               |
| RN4    | Avaliações armazenadas de forma segura e associadas ao nutricionista, plano, e critérios.            |
| RN5    | Cliente pode revisar e editar avaliações anteriores.                                                 |
| RN6    | Feedbacks negativos requerem comentário obrigatório.                                                 |
| RN7    | Nutricionista acessa avaliações sem identificação do cliente.                                        |
| RN8    | Cliente pode anonimizar avaliações.                                                                  |
| RN9    | Sistema gera relatórios de desempenho detalhados para os nutricionistas.                             |