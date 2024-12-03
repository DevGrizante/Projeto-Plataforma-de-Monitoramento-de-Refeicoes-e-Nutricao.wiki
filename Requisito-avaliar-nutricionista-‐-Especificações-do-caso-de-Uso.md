# Plataforma de Monitoramento de Refeições e Nutrição

## Especificação de Requisitos de Software

**Versão 1.0**

---

### Histórico de Revisão

| Data       | Versão | Descrição                                | Autor                          |
|------------|--------|------------------------------------------|--------------------------------|
| 19/09/2024 | 1.0    | Especificação do Cenário                 | Raphael Grizante da Silva      |
| 21/09/2024 | 1.1    | Alteração dos requisitos                 | Raphael Grizante da Silva      |
| 01/10/2024 | 1.2    | Revisão conforme feedback recebido       | Raphael Grizante da Silva      |
| 20/10/2024 | 1.3    | Inclusão de Critérios de Avaliação e Estrutura de Notas | Raphael Grizante da Silva |
| 22/10/2024 | 1.4    | Inclusão das telas do Figma              | Raphael Grizante da Silva      |
| 03/11/2024 | 1.5    | Diagrama de sequência implementado       | Raphael Grizante da Silva      |
| 10/11/2024 | 1.6    | Diagrama de sequência completo implementado| Raphael Grizante da Silva      |
| 12/11/2024 | 1.6.1  | Diagrama de classe Implementado| Raphael Grizante da Silva      |
| 01/12/2024 | 1.7    | Correção dos diagramas de sequência e de classe | Raphael Grizante da Silva |

---

### Sumário

- [Objetivo do Documento](#objetivo-do-documento)
- [Definições, Acrônimos e Abreviações](#definições-acrônimos-e-abreviações)
- [Caso de Uso – Nome do Caso de Uso](#caso-de-uso-nome-do-caso-de-uso)
- [Regras de Negócio Casos de Uso](#regras-de-negócio-casos-de-uso)

---

## Objetivo do Documento

O objetivo deste documento é definir e descrever os requisitos funcionais do sistema de avaliação de nutricionistas, incluindo os casos de uso que envolvem a interação entre clientes, nutricionistas e o sistema. Este documento serve como um guia para o desenvolvimento e validação das funcionalidades, assegurando que as avaliações e feedbacks sejam coletados de forma eficiente e estruturada, detalhando os critérios específicos a serem avaliados.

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

| Identificador | Nome               | Atores                | Sumário                                                                              |
|---------------|--------------------|-----------------------|---------------------------------------------------------------------------------------|
| UC002         | Avaliar Nutricionista | Cliente, Sistema      | O cliente avalia o nutricionista e a eficácia do plano nutricional após uma consulta. |

**Complexidade**: Média

#### Regras de Negócio

- **RN1**: O cliente só pode avaliar nutricionistas após a realização de uma consulta.
- **RN2**: A avaliação deve incluir uma nota (de 1 a 5) e, opcionalmente, um comentário.
- **RN3**: O sistema deve validar se a consulta foi realizada antes de permitir a avaliação.

#### Pré-condições

1. O cliente deve estar autenticado no sistema.
2. O cliente deve ter realizado uma consulta com o nutricionista.

#### Pós-condição

1. A avaliação é registrada no sistema e associada ao perfil do nutricionista e ao plano nutricional.
2. O sistema atualiza as estatísticas e KPIs relacionados ao nutricionista.

#### Fluxo Principal

1. O Cliente acessa o sistema e seleciona a opção de "Avaliar Nutricionista".
2. O Sistema exibe uma lista de consultas realizadas e permite a seleção de nutricionistas para avaliação.
3. O Cliente seleciona o nutricionista a ser avaliado.
4. O Sistema apresenta um formulário de avaliação com campos para nota em cada critério (consulta, plano, plataforma, nutricionista) e comentário.
5. O Cliente insere a nota de 1 a 5 e, opcionalmente, um comentário sobre a consulta.
6. O Sistema valida as informações fornecidas e verifica se a consulta foi realizada.
7. O Cliente confirma a avaliação.
8. O Sistema registra a avaliação no perfil do nutricionista e envia uma confirmação ao cliente.
9. O Cliente recebe uma mensagem de sucesso da avaliação.
10. O Sistema armazena os dados da avaliação e atualiza as estatísticas do nutricionista.

#### Fluxos Alternativos

**Fluxo Alternativo – Passo 4 - Condição**

1. Se o cliente não selecionar um nutricionista ou plano, o sistema exibe uma mensagem de erro e retorna à lista de nutricionistas disponíveis para avaliação.
2. O Sistema exibe uma lista de consultas realizadas e permite a seleção de nutricionistas e planos.
3. O Sistema apresenta um formulário de avaliação com campos de nota e comentários.

#### Fluxos de Exceção

**Fluxo de Exceção: Passo 2**

1. Se o cliente não tiver consultas realizadas para avaliar, o sistema exibe uma mensagem informando que não há consultas válidas para avaliação.
2. O Sistema valida as informações fornecidas e verifica se a consulta foi realizada.
3. O Sistema registra a avaliação e envia uma confirmação ao cliente.

---

## Regras de Negócio Casos de Uso

| Número | Regra de Negócio                                                                                              |
|--------|---------------------------------------------------------------------------------------------------------------|
| RN1    | O cliente só pode avaliar nutricionistas após a realização de uma consulta.                                   |
| RN2    | A avaliação deve incluir uma nota (de 1 a 5) para cada critério, como consulta, plano, e nutricionista.       |
| RN3    | O sistema deve validar se a consulta foi realizada antes de permitir a avaliação.                             |
| RN4    | As avaliações devem ser armazenadas de forma segura e associadas ao nutricionista e ao plano nutricional.     |
| RN5    | O sistema deve permitir que o cliente revise e edite suas avaliações anteriores.                              |
| RN6    | Feedbacks negativos devem ser acompanhados de um campo de comentário obrigatório, para descrição do motivo.   |
| RN7    | O nutricionista deve ter acesso às avaliações feitas sobre ele, mas sem identificar o cliente.                |
| RN8    | O sistema deve oferecer a opção de anonimizar as avaliações, se desejado pelo cliente.                        |
| RN9    | O sistema deve disponibilizar relatórios de desempenho detalhados para os nutricionistas.                     |

---

## Telas e Diagrama de Sequência

**Tela de Login**  

![image](https://github.com/user-attachments/assets/0ecab0be-74af-472e-9539-634cc1937300)

**Selecionar nutricionista** 
 
![image](https://github.com/user-attachments/assets/66e93476-592e-43f9-a477-c4b1bc63dbdb)

**Avaliar nutricionista**  

![image](https://github.com/user-attachments/assets/8e30c2aa-f228-4d48-9ab5-2c7435c3493d)

**Formulário de avaliação**  

![image](https://github.com/user-attachments/assets/a5bd0229-b63e-4715-92f6-107ecf0ed5eb)

**Confirmação de avaliação**  

![image](https://github.com/user-attachments/assets/a472a8a2-a64d-48b3-a9ff-065927fcb9cd)


**Diagrama de sequência inicial**

![image](https://github.com/user-attachments/assets/924a5abc-543b-4ff2-b52e-41383af0e2ce)


**Diagramas de referência**

![image](https://github.com/user-attachments/assets/27e50fef-571b-4669-aab6-6d379ed95b9c)

![image](https://github.com/user-attachments/assets/3b9ab0db-7fdd-476b-a6a5-f8bf6b7de2d3)


**Diagrama de sequência completo**

![image](https://github.com/user-attachments/assets/d88c745f-7043-4925-885e-c16575ce9092)


**Diagrama de classe completo**

![image](https://github.com/user-attachments/assets/344371b1-5a8b-4b97-8ddb-14966cf306ee)
