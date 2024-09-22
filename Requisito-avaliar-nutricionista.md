# Plataforma de Monitoramento de Refeições e Nutrição

## Especificação de Requisitos de Software

### Versão 1.0

### Histórico de Revisão

| Data       | Versão | Descrição                | Autor                    |
|------------|--------|--------------------------|--------------------------|
| 19/09/2024 | 1.0    | Especificação do Cenário  | Raphael Grizante da Silva |
| 21/09/2024 | 1.1    | Alteração dos requisitos  | Raphael Grizante da Silva |

### Sumário

- OBJETIVO DO DOCUMENTO
- Definições Acrônimos e Abreviações
- CASO DE USO – NOME DO CASO DE USO
- REGRAS DE NEGÓCIO CASOS DE USO

## Objetivo do Documento

O objetivo deste documento é definir e descrever os requisitos funcionais do sistema de avaliação de nutricionistas, incluindo os casos de uso que envolvem a interação entre os clientes, nutricionistas e o sistema. Este documento serve como um guia para o desenvolvimento e validação das funcionalidades, assegurando que as avaliações e feedbacks sejam coletados de forma eficiente, proporcionando uma visão clara do desempenho dos nutricionistas e garantindo que as expectativas dos usuários sejam atendidas.

## Definições Acrônimos e Abreviações

- **Sistema de Avaliação de Nutricionistas**: Plataforma digital que permite aos clientes avaliar o desempenho dos nutricionistas com base em critérios predefinidos como atendimento, pontualidade e eficácia das orientações.
- **Cliente**: Usuário do sistema que recebe serviços de orientação nutricional e fornece avaliações sobre os nutricionistas com os quais interage.
- **Nutricionista**: Profissional registrado no sistema que fornece serviços de orientação nutricional aos clientes e recebe feedback através das avaliações realizadas.
- **Admin**: Usuário responsável pela administração e moderação do sistema, incluindo a gestão das avaliações e a verificação da conformidade dos nutricionistas.
- **Avaliação**: Conjunto de informações fornecidas pelo cliente sobre o atendimento recebido, geralmente composta por uma nota e um comentário.
- **Feedback**: Comentário ou sugestão dado pelo cliente sobre a experiência de atendimento com o nutricionista, utilizado para aprimorar o serviço oferecido.
- **Critérios de Avaliação**: Parâmetros definidos no sistema para a avaliação do nutricionista, como qualidade do atendimento, pontualidade, comunicação e resultados alcançados.
- **Interface do Usuário (UI)**: Parte do sistema que permite a interação direta entre o cliente e a plataforma, onde os clientes podem inserir suas avaliações.
- **Backend**: Parte do sistema que processa as avaliações, armazenando e gerenciando os dados coletados de forma segura.
- **Casos de Uso (CU)**: Descrições das interações entre os usuários (clientes e nutricionistas) e o sistema, detalhando o fluxo de ações para realizar as avaliações e gerar feedback.
- **KPIs (Key Performance Indicators)**: Indicadores-chave de desempenho utilizados para medir a qualidade dos serviços dos nutricionistas, baseados nas avaliações dos clientes.

## Caso de Uso – Nome do Caso de Uso

| Identificador | UC002                          |
|---------------|--------------------------------|
| Nome          | Avaliar Nutricionista          |
| Atores        | Cliente, Sistema               |
| Sumário       | O cliente avalia o nutricionista após uma consulta, atribuindo uma nota e deixando um comentário se desejado. O sistema registra a avaliação e a armazena no perfil do nutricionista. |
| Complexidade  | Baixa                          |

### Regras de Negócio

1. O cliente só pode avaliar o nutricionista após a realização de uma consulta.
2. A avaliação deve incluir uma nota (de 1 a 5).
3. Comentários são opcionais, mas incentivados.

### Pré-condições

- O cliente deve estar autenticado no sistema.
- O cliente deve ter realizado uma consulta com o nutricionista.

### Pós-condição

- A avaliação é registrada no sistema e associada ao perfil do nutricionista.

### Pontos de Inclusão

- Fluxo de inserção de comentários opcionais.

### Pontos de Extensão

- Fluxo de erro se o cliente tentar avaliar sem ter realizado consulta.

### Fluxo Principal

| Ações do Ator                                                  | Ações do Sistema                                                                               |
|---------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| O Cliente acessa o sistema e seleciona a opção de “Avaliar Nutricionista”. | O Sistema exibe uma lista de consultas realizadas e permite a seleção de nutricionistas para avaliação. |
| O Cliente seleciona o nutricionista a ser avaliado.            | O Sistema apresenta um formulário de avaliação com campos de nota e comentários.              |
| O Cliente insere a nota de 1 a 5 e opcionalmente um comentário sobre a consulta. | O Sistema valida as informações fornecidas e verifica se a consulta foi realizada.            |
| O Cliente confirma a avaliação.                                | O Sistema registra a avaliação no perfil do nutricionista e envia uma confirmação ao cliente. |
| O Cliente recebe uma mensagem de sucesso da avaliação.         | O Sistema armazena os dados da avaliação e atualiza as estatísticas do nutricionista.         |

### Fluxos alternativos

#### Fluxo Alternativo – Passo 4 - condição

| Ações do Ator                              | Ações do Sistema                                                                      |
|--------------------------------------------|--------------------------------------------------------------------------------------|
| No passo 4, se o cliente não selecionar um nutricionista, o sistema exibe uma mensagem de erro. | O sistema retorna à lista de nutricionistas disponíveis para avaliação. |

### Fluxos de exceção

#### Fluxo de Exceção: Passo 2 (exemplo)

| Ações do Ator                              | Ações do Sistema                                                                  |
|--------------------------------------------|----------------------------------------------------------------------------------|
| Se o cliente não tiver consultas realizadas para avaliar, o sistema impede a avaliação. | O sistema exibe uma mensagem informando que o cliente não tem consultas válidas para avaliação. |

## Regras de Negócio Casos de Uso

| Número | Regra de Negócio                                                                               |
|--------|------------------------------------------------------------------------------------------------|
| RN1    | O cliente só pode avaliar nutricionistas após ter realizado uma consulta.                      |
| RN2    | A avaliação do nutricionista deve incluir uma nota de 1 a 5 e, opcionalmente, um comentário.    |
| RN3    | O sistema deve validar se a consulta foi realizada antes de permitir a avaliação.              |