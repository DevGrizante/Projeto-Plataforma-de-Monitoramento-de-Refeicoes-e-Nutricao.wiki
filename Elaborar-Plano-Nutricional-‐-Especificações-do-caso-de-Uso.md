# Plataforma de Monitoramento de Refeições e Nutrição

## Especificação de Requisitos de Software 

### Versão 1.2

### Histórico de Revisão

| Data       | Versão | Descrição                                      | Autor                        |
|------------|--------|------------------------------------------------|------------------------------|
| 19/09/2024 | 1.0    | Especificação do Cenário                        | Luis Felipe Basacchi Darre    |
| 21/09/2024 | 1.1    | Alteração nos requisitos e ajustes no caso de uso | Luis Felipe Basacchi Darre    |
| 01/10/2024 | 1.2    | Reajustes nos requisitos                        | Luis Felipe Basacchi Darre    |

---

### Sumário

- Objetivo do Documento
- Definições Acrônimos e Abreviações
- Caso de Uso – Elaborar Plano Nutricional
- Regras de Negócio Casos de Uso

---

## Objetivo do Documento

O objetivo deste documento é definir e descrever os requisitos funcionais do sistema de nutrição, incluindo os casos de uso que envolvem a interação entre clientes, nutricionistas e o sistema. O plano nutricional é elaborado com base nas respostas de um questionário estruturado e será revisado conforme a evolução do cliente, seguindo as diretrizes estabelecidas.

---

## Definições Acrônimos e Abreviações

- **Cliente**: Pessoa que utiliza a plataforma para gerenciar sua alimentação e acompanhar seu progresso nutricional.
- **Nutricionista**: Profissional responsável por criar e ajustar planos nutricionais para os clientes com base em suas metas.
- **Plano Nutricional**: Conjunto de recomendações alimentares elaborado pelo nutricionista para ajudar o cliente a atingir suas metas de saúde.
- **Progresso**: Medição dos resultados alcançados pelo cliente ao seguir o plano nutricional, monitorado tanto pelo cliente quanto pelo nutricionista.
- **Sistema**: Plataforma online onde os clientes e nutricionistas interagem para gerenciar e acompanhar planos nutricionais e objetivos.

---

## Especificação do Cenário

### Caso de Uso – Elaborar Plano Nutricional

| Identificador | UC004                     |
|---------------|----------------------------|
| Nome          | Elaborar Plano Nutricional  |
| Atores        | Nutricionista               |

**Sumário**  
Este caso de uso descreve o processo no qual o nutricionista elabora ou ajusta o plano nutricional para um cliente com base nas respostas de um questionário estruturado. O plano pode incluir recomendações alimentares diárias e ajustes com base no progresso do cliente ao longo do tempo.

- **Complexidade**: Média

### Regras de Negócio
- **RN1**: O plano deve ser ajustado periodicamente de acordo com o progresso do cliente e suas metas nutricionais.
- **RN2**: O plano deve seguir as diretrizes de nutrição estabelecidas pela plataforma.
- **RN3**: O nutricionista deve ter acesso às respostas do questionário preenchido pelo cliente.

---

### Pré-condições
- O nutricionista deve estar afiliado e autenticado na plataforma.
- O cliente deve preencher um questionário nutricional com suas metas e preferências alimentares.
- O cliente deve ter solicitado a elaboração do plano ou agendado uma consulta com o nutricionista.

### Pós-condição
- O cliente terá um plano nutricional atualizado de acordo com suas respostas e progresso.
- O cliente será notificado sobre o novo plano e poderá agendar consultas de acompanhamento.

### Pontos de Inclusão
- **Ajustar Metas**: Este ponto de inclusão ocorre quando o nutricionista precisa ajustar as metas do cliente ao elaborar ou revisar o plano nutricional com base no progresso e nos feedbacks do cliente.

### Pontos de Extensão
- **Acompanhamento de Progresso**: Este ponto de extensão permite que o nutricionista modifique o plano ao observar o progresso do cliente e, se necessário, realizar ajustes nas recomendações.

---

## Fluxo Principal

| Ações do Ator                                | Ações do Sistema                                                        |
|----------------------------------------------|-------------------------------------------------------------------------|
| 1. O cliente acessa a plataforma e preenche um questionário nutricional. | 2. O sistema coleta as respostas e as armazena para análise do nutricionista. |
| 3. O cliente solicita uma consulta com o nutricionista ou opta por ter um plano elaborado com base no questionário. | 4. O sistema notifica o nutricionista e fornece as respostas coletadas.  |
| 5. O nutricionista analisa as respostas e elabora o plano nutricional.  | 6. O sistema valida e armazena o plano elaborado.                         |
| 7. O nutricionista salva o plano no sistema.                            | 8. O sistema envia uma notificação ao cliente com o plano nutricional.   |
| 9. O cliente recebe a notificação sobre o novo plano e acessa a plataforma para visualizá-lo. | 10. O sistema exibe o plano nutricional ao cliente, incluindo metas e sugestões de refeições. |
| 11. O cliente pode dar feedback sobre o plano ou agendar uma consulta de acompanhamento com o nutricionista. | 12. O sistema permite que o cliente interaja com o nutricionista por meio de mensagens ou agendamento de consultas. |

---

## Fluxos Alternativo

### Fluxo Alternativo – Nutricionista solicita informações adicionais (Passo 5)

| **Ações do Ator**                                  | **Ações do Sistema**                                                           |
|----------------------------------------------------|--------------------------------------------------------------------------------|
| 1. O nutricionista acessa o questionário do cliente e percebe que faltam informações para elaborar o plano. | 2. O sistema permite ao nutricionista enviar uma mensagem ao cliente solicitando mais detalhes. |
| 3. O cliente recebe a mensagem e fornece as informações solicitadas.            | 4. O sistema atualiza o perfil do cliente com as novas informações.             |

---


## Regras de Negócio Casos de Uso

| Número | Regra de Negócio                                                                 |
|--------|----------------------------------------------------------------------------------|
| RN1    | O plano deve ser ajustado periodicamente de acordo com o progresso do cliente.   |
| RN2    | O plano deve seguir as diretrizes de nutrição estabelecidas pela plataforma.      |
| RN3    | O nutricionista deve ter acesso às respostas do questionário preenchido pelo cliente. |
