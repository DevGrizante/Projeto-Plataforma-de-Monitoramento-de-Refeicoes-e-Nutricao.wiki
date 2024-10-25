# Plataforma de Monitoramento de Refeições e Nutrição

## Especificação de Requisitos de Software

### Versão 1.0

### Histórico de Revisão

| Data       | Versão | Descrição                                        | Autor                       |
|------------|--------|--------------------------------------------------|-----------------------------|
| 19/09/2024 | 1.0    | Especificação do Cenário                         | Raphael Grizante da Silva   |
| 21/09/2024 | 1.1    | Alteração dos requisitos                         | Raphael Grizante da Silva   |
| 01/10/2024 | 1.2    | Revisão conforme feedback recebido               | Raphael Grizante da Silva   |
| 20/10/2024 | 1.3    | Inclusão de Critérios de Avaliação e Estrutura de Notas | Raphael Grizante da Silva   |

---

## Sumário

- OBJETIVO DO DOCUMENTO
- Definições, Acrônimos e Abreviações
- CASO DE USO – NOME DO CASO DE USO
- REGRAS DE NEGÓCIO CASOS DE USO

---

## Objetivo do Documento

O objetivo deste documento é definir e descrever os requisitos funcionais do sistema de avaliação de nutricionistas, incluindo os casos de uso que envolvem a interação entre os clientes, nutricionistas e o sistema. Este documento serve como um guia para o desenvolvimento e validação das funcionalidades, assegurando que as avaliações e feedbacks sejam coletados de forma eficiente e estruturada, detalhando os critérios específicos a serem avaliados. Assim, o cliente poderá avaliar a plataforma, consulta, dieta, plano nutricional e o nutricionista, proporcionando uma visão detalhada e segmentada do desempenho e garantindo que as expectativas dos usuários sejam atendidas.

---

## Definições, Acrônimos e Abreviações

- **Cliente**: Usuário do sistema que recebe serviços de orientação nutricional e fornece avaliações sobre os nutricionistas.
- **Nutricionista**: Profissional registrado que fornece serviços de orientação nutricional e recebe feedback dos clientes.
- **Avaliação**: Conjunto de informações fornecidas pelo cliente, composto por notas específicas para critérios como consulta, plano, plataforma e nutricionista.
- **Sistema**: Plataforma digital utilizada para coletar e gerenciar avaliações dos nutricionistas.
- **Feedback**: Comentário ou sugestão fornecida pelo cliente sobre a experiência de atendimento com o nutricionista.
- **Consulta**: Reunião (presencial ou virtual) entre o cliente e o nutricionista.

---

## Especificação do Cenário

### Caso de Uso – Avaliar Nutricionista

- **Identificador**: UC002
- **Nome**: Avaliar Nutricionista
- **Atores**: Cliente, Sistema
- **Sumário**: O cliente avalia o nutricionista e a eficácia do plano nutricional após uma consulta, atribuindo notas separadas para critérios como consulta, plano, plataforma e nutricionista. O sistema registra as avaliações de cada critério e as armazena no perfil do nutricionista.
- **Complexidade**: Média

---

### Regras de Negócio

- **RN1**: O cliente só pode avaliar nutricionistas após a realização de uma consulta.
- **RN2**: A avaliação deve incluir uma nota (de 1 a 5) para cada critério, como consulta, plano e nutricionista.
- **RN3**: O sistema deve validar se a consulta foi realizada antes de permitir a avaliação.
- **RN4**: As avaliações devem ser armazenadas de forma segura e associadas tanto ao nutricionista quanto ao plano nutricional, consulta e demais critérios.
- **RN5**: O sistema deve permitir que o cliente revise e edite suas avaliações anteriores.
- **RN6**: Feedbacks negativos devem ser acompanhados de um campo de comentário obrigatório, para que o cliente descreva o motivo.
- **RN7**: O nutricionista deve ter acesso às avaliações feitas sobre ele, mas sem identificar o cliente.
- **RN8**: O sistema deve oferecer a opção de anonimizar as avaliações, se desejado pelo cliente.
- **RN9**: O sistema deve disponibilizar relatórios de desempenho detalhados para os nutricionistas com base nas notas recebidas por cada critério avaliado.

---

## Fluxo Principal

1. O **Cliente** acessa o sistema e seleciona a opção de "Avaliar Nutricionista".
2. O **Sistema** exibe uma lista de consultas realizadas e permite a seleção de nutricionistas para avaliação.
3. O **Cliente** seleciona o nutricionista a ser avaliado.
4. O **Sistema** apresenta um formulário de avaliação com campos para nota em cada critério (consulta, plano, plataforma, nutricionista) e comentário.
5. O **Cliente** insere a nota de 1 a 5 para cada critério e, opcionalmente, um comentário sobre a consulta.
6. O **Sistema** valida as informações fornecidas e verifica se a consulta foi realizada.
7. O **Cliente** confirma a avaliação.
8. O **Sistema** registra a avaliação no perfil do nutricionista e envia uma confirmação ao cliente.
9. O **Cliente** recebe uma mensagem de sucesso da avaliação.
10. O **Sistema** armazena os dados da avaliação e atualiza as estatísticas do nutricionista.

---

## Fluxos Alternativos e Exceções

- **Fluxo Alternativo – Critérios Personalizados**:
   - Se o cliente não desejar avaliar todos os critérios (como consulta, plano), ele poderá optar por avaliar apenas os critérios desejados.

- **Fluxo de Exceção – Sem Consultas Disponíveis**:
   - Se o cliente não tiver consultas realizadas para avaliar, o sistema exibe uma mensagem informando que não há consultas válidas para avaliação.

---
