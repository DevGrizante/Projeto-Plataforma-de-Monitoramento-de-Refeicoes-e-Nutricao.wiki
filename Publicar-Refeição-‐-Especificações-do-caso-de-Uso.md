# Plataforma de Monitoramento de Refeições e Nutrição

## CASO DE USO - Publicar Refeição (Danilo Yui Honda - 10419625)

### Especificação de Requisitos de Software

#### Versão 1.4

### Histórico de Revisão

| Data       | Versão | Descrição                          | Autor               |
|------------|--------|------------------------------------|---------------------|
| 19/09/2024 | 1.0    | Especificação do Cenário            | Danilo Yui Honda     |
| 22/09/2024 | 1.1    | Alteração nos requisitos            | Danilo Yui Honda     |
| 02/10/2024 | 1.2    | Revisão conforme feedback recebido | Danilo Yui Honda     |
| 19/10/2024 | 1.3    | Mudanças conforme feedback recebido | Danilo Yui Honda     |
| 22/10/2024 | 1.4    | Telas do Figma adicionadas | Danilo Yui Honda     |
| 03/11/2024 | 1.5    | Diagrama de sequência implementado | Danilo Yui Honda     |
---

## Sumário

- Objetivo do Documento
- Definições, Acrônimos e Abreviações
- Caso de Uso – Publicar refeição
- Regras de Negócio Casos de Uso

---

## Objetivo do Documento

O objetivo deste documento é definir e descrever os requisitos funcionais do sistema de nutrição, incluindo os casos de uso que envolvem a interação entre os pacientes, nutricionistas e o sistema. Este documento serve como um guia para o desenvolvimento e validação das funcionalidades, garantindo que as necessidades dos usuários sejam atendidas.

---

## Definições, Acrônimos e Abreviações

- **Paciente**: Pessoa que utiliza a plataforma para gerenciar sua alimentação e acompanhar seu progresso nutricional.
- **Nutricionista**: Profissional responsável por criar e ajustar planos nutricionais para os pacientes com base em suas metas.
- **Plano Nutricional**: Conjunto de recomendações alimentares elaborado pelo nutricionista para ajudar o paciente a atingir suas metas de saúde.
- **Progresso**: Medição dos resultados alcançados pelo paciente ao seguir o plano nutricional monitorado tanto pelo paciente quanto pelo nutricionista.
- **Sistema**: Plataforma online onde os pacientes e nutricionistas interagem para gerenciar e acompanhar planos nutricionais e objetivos.
- **Cardápio Proposto**: Refeições e porções recomendadas no plano nutricional desenvolvido pelo nutricionista.
- **Refeição Planejada**: Refeição que foi definida previamente pelo nutricionista para determinado período (café da manhã, almoço, etc.).
- **Refeição Realizada**: Refeição efetivamente consumida e registrada pelo paciente.

---

## Especificação do Cenário

### Caso de Uso – Publicar Refeição

| Identificador | UC005                |
|---------------|----------------------|
| Nome          | Publicar Refeição     |
| Atores        | Paciente, Nutricionista, Sistema |

**Sumário**  
Este caso de uso descreve o processo no qual o paciente publica uma refeição na plataforma. O paciente pode registrar os detalhes da refeição consumida, como alimentos, quantidades, horário e fotos. O sistema associa essa refeição ao período correto (café da manhã, lanche, etc.) e permite que o nutricionista revise o consumo e compare com o plano original. Além disso, o sistema notifica o nutricionista sobre a refeição publicada.

- **Complexidade**: Média

### Regras de Negócio

- **RN1**: A refeição deve ser publicada com informações suficientes para análise do nutricionista, como data, hora, alimentos consumidos e quantidade.
- **RN2**: O sistema deve validar se todas as informações obrigatórias foram preenchidas corretamente antes de permitir a publicação.
- **RN3**: O paciente pode adicionar fotos opcionais da refeição publicada.
- **RN4**: O sistema deve associar a refeição ao período correspondente e compará-la ao cardápio proposto pelo nutricionista.
- **RN5**: O sistema deve permitir que o paciente visualize o histórico de refeições publicadas e suas comparações com o planejado.
- **RN6**: O sistema deve notificar o nutricionista sempre que uma refeição for publicada.

---

### Pré-condições

- O paciente deve estar autenticado na plataforma.
- O paciente deve possuir um plano nutricional ativo e um cardápio proposto pelo nutricionista.
- O paciente deve estar em um período válido para a refeição correspondente (ex.: café da manhã não pode ser publicado à noite).

### Pós-condições

- A refeição será publicada e ficará disponível para o nutricionista revisar.
- O paciente poderá visualizar a refeição publicada e sua comparação com o cardápio proposto.
- O paciente pode ajustar a refeição publicada, se necessário, de acordo com o feedback do nutricionista.
- O nutricionista será notificado sobre a publicação da refeição.

### Pontos de Inclusão

- **Ajustar Refeição Planejada**: O paciente pode editar uma refeição já planejada pelo nutricionista, caso tenha consumido algo diferente do planejado.

### Pontos de Extensão

- **Adicionar Foto da Refeição**: O paciente pode adicionar uma foto da refeição para uma análise visual complementar pelo nutricionista.

---

## Fluxo Principal

| Ações do Ator                                          | Ações do Sistema                                   |
|--------------------------------------------------------|----------------------------------------------------|
| 1. O paciente acessa a seção de refeições na plataforma. | 2. O sistema exibe a interface para registrar uma nova refeição. |
| 3. O paciente insere as informações da refeição (alimentos, porções, horário, etc.). | 4. O sistema valida os dados inseridos. |
| 4.1. O paciente seleciona o período da refeição (café da manhã, lanche, almoço, etc.). | 5. O sistema associa a refeição ao período e compara com o cardápio proposto. |
| 5. O paciente publica a refeição.                       | 6. O sistema salva a refeição e a disponibiliza para o nutricionista. |
|                                                        | 7. O sistema envia uma notificação ao nutricionista informando sobre a nova refeição publicada. |

---

### Fluxo Alternativo – Passo 3

| Ações do Ator                                          | Ações do Sistema                                   |
|--------------------------------------------------------|----------------------------------------------------|
| 3. O paciente não insere todas as informações obrigatórias. | 4. O sistema alerta o paciente sobre os campos obrigatórios que faltam ser preenchidos. |
| 3.1 O paciente consome uma refeição diferente do planejado. | 4.1 O sistema oferece a opção de ajuste da refeição planejada com a refeição realizada. |

---

## Regras de Negócio Casos de Uso

| Número | Regra de Negócio                                                                 |
|--------|----------------------------------------------------------------------------------|
| RN1    | A refeição deve ser publicada com informações suficientes para análise do nutricionista.   |
| RN2    | O sistema deve validar se todas as informações obrigatórias foram preenchidas corretamente antes de permitir a publicação. |
| RN3    | O paciente pode adicionar fotos opcionais da refeição publicada. |
| RN4    | O sistema deve associar a refeição ao período correto e compará-la com o cardápio proposto pelo nutricionista. |
| RN5    | O sistema deve permitir que o paciente visualize o histórico de refeições publicadas. |
| RN6    | O sistema deve notificar o nutricionista sempre que uma refeição for publicada. |

## Telas do Figma

![image](https://github.com/user-attachments/assets/5e36ba51-d9bf-4e3b-ac75-a1756ab025ce)
![image](https://github.com/user-attachments/assets/f9e66c71-38a8-4281-a2b9-ffd66aa04f66)


## Diagrama de sequência

![image](https://github.com/user-attachments/assets/482e0c50-c583-4307-b9c6-477102a70152)



