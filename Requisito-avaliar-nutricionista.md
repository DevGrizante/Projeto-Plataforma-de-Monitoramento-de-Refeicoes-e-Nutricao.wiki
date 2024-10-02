# Plataforma de Monitoramento de Refeições e Nutrição

## Especificação de Requisitos de Software

**Versão 1.0**

### Histórico de Revisão

| Data       | Versão | Descrição                               | Autor                      |
|------------|--------|-----------------------------------------|----------------------------|
| 19/09/2024 | 1.0    | Especificação do Cenário                | Raphael Grizante da Silva  |
| 21/09/2024 | 1.1    | Alteração dos requisitos                 | Raphael Grizante da Silva  |
| 01/10/2024 | 1.2    | Revisão conforme feedback recebido       | Raphael Grizante da Silva  |

---

## Sumário

1. [Objetivo do Documento](#objetivo-do-documento)
2. [Definições, Acrônimos e Abreviações](#definições-acrônimos-e-abreviações)
3. [Caso de Uso – Avaliar Nutricionista](#caso-de-uso--avaliar-nutricionista)
4. [Regras de Negócio Casos de Uso](#regras-de-negócio-casos-de-uso)

---

## Objetivo do Documento

O objetivo deste documento é definir e descrever os requisitos funcionais do sistema de avaliação de nutricionistas, incluindo os casos de uso que envolvem a interação entre os clientes, nutricionistas e o sistema. Este documento serve como um guia para o desenvolvimento e validação das funcionalidades, assegurando que as avaliações e feedbacks sejam coletados de forma eficiente. O cliente deve avaliar a plataforma, a consulta, a dieta, o plano nutricional e o nutricionista, proporcionando uma visão clara do desempenho e garantindo que as expectativas dos usuários sejam atendidas.

## Definições, Acrônimos e Abreviações

- **Cliente:** Usuário do sistema que recebe serviços de orientação nutricional e fornece avaliações sobre os nutricionistas.
- **Nutricionista:** Profissional registrado que fornece serviços de orientação nutricional e recebe feedback dos clientes.
- **Avaliação:** Conjunto de informações fornecidas pelo cliente, geralmente composto por uma nota de 1 a 5 e um comentário opcional.
- **Sistema:** Plataforma digital utilizada para coletar e gerenciar avaliações dos nutricionistas.
- **Feedback:** Comentário ou sugestão fornecida pelo cliente sobre a experiência de atendimento com o nutricionista.
- **Consulta:** Reunião (presencial ou virtual) entre o cliente e o nutricionista.

---

## Caso de Uso – Avaliar Nutricionista

### Identificador
UC002

### Nome
Avaliar Nutricionista 

### Atores
Cliente, Sistema

### Sumário
O cliente avalia o nutricionista e a eficácia do plano nutricional após uma consulta, atribuindo uma nota e deixando um comentário se desejado. O sistema registra a avaliação e a armazena no perfil do nutricionista.

### Complexidade
Média

### Regras de Negócio
- **RN1:** O cliente só pode avaliar nutricionistas após a realização de uma consulta.
- **RN2:** A avaliação deve incluir uma nota (de 1 a 5) e, opcionalmente, um comentário.
- **RN3:** O sistema deve validar se a consulta foi realizada antes de permitir a avaliação.

### Pré-condições
- O cliente deve estar autenticado no sistema.
- O cliente deve ter realizado uma consulta com o nutricionista.

### Pós-condição
- A avaliação é registrada no sistema e associada ao perfil do nutricionista e ao plano nutricional.
- O sistema atualiza as estatísticas e KPIs relacionados ao nutricionista.

### Pontos de Inclusão
Incluir um fluxo para permitir feedback detalhado sobre cada aspecto avaliado.

### Pontos de Extensão
Estender o caso de uso para cobrir a possibilidade de avaliação contínua ao longo do tratamento nutricional.

### Fluxo Principal

| Ações do Ator                                      | Ações do Sistema                                      |
|----------------------------------------------------|------------------------------------------------------|
| O Cliente acessa o sistema e seleciona a opção de “Avaliar Nutricionista”. | O Sistema exibe uma lista de consultas realizadas e permite a seleção de nutricionistas para avaliação. |
| O Cliente seleciona o nutricionista a ser avaliado. | O Sistema apresenta um formulário de avaliação com campos de nota e comentários. |
| O Cliente insere a nota de 1 a 5 e, opcionalmente, um comentário sobre a consulta. | O Sistema valida as informações fornecidas e verifica se a consulta foi realizada. |
| O Cliente confirma a avaliação.                     | O Sistema registra a avaliação no perfil do nutricionista e envia uma confirmação ao cliente. |
| O Cliente recebe uma mensagem de sucesso da avaliação. | O Sistema armazena os dados da avaliação e atualiza as estatísticas do nutricionista. |

### Fluxos Alternativos

**Fluxo Alternativo – Passo 4 - Condição**

| Ações do Ator                                      | Ações do Sistema                                      |
|----------------------------------------------------|------------------------------------------------------|
| Se o cliente não selecionar um nutricionista ou plano, o sistema exibe uma mensagem de erro e retorna à lista de nutricionistas disponíveis para avaliação. | O Sistema exibe uma lista de consultas realizadas e permite a seleção de nutricionistas e planos. |
| O Sistema apresenta um formulário de avaliação com campos de nota e comentários. |                                                      |

### Fluxos de Exceção

**Fluxo de Exceção: Passo 2 (Exemplo)**

| Ações do Ator                                      | Ações do Sistema                                      |
|----------------------------------------------------|------------------------------------------------------|
| Se o cliente não tiver consultas realizadas para avaliar, o sistema exibe uma mensagem informando que não há consultas válidas para avaliação. | O Sistema valida as informações fornecidas e verifica se a consulta foi realizada. |
| O Sistema registra a avaliação e envia uma confirmação ao cliente. |                                                      |

---

## Regras de Negócio Casos de Uso

| Número | Regra de Negócio                                                                 |
|--------|----------------------------------------------------------------------------------|
| RN1    | O cliente só pode avaliar nutricionistas após ter realizado uma consulta.        |
| RN2    | A avaliação do nutricionista deve incluir uma nota de 1 a 5 e, opcionalmente, um comentário. |
| RN3    | O sistema deve validar se a consulta foi realizada antes de permitir a avaliação. |
| RN4    | O sistema deve validar se a consulta foi realizada antes de permitir a avaliação. |
| RN5    | As avaliações devem ser armazenadas de forma segura e associadas tanto ao nutricionista quanto ao plano nutricional. |
| RN6    | O sistema deve permitir que o cliente revise suas avaliações anteriores.          |
| RN7    | O nutricionista deve ter acesso às avaliações feitas sobre ele, mas sem identificar o cliente. |
| RN8    | O sistema deve disponibilizar relatórios de desempenho para os nutricionistas com base nas avaliações recebidas. |
| RN9    | Feedbacks negativos devem ser acompanhados de um campo para que o cliente descreva o motivo. |
| RN10   | O sistema deve oferecer a opção de anonimizar as avaliações, se desejado pelo cliente. |
