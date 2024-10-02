# Plataforma de Monitoramento de Refeições e Nutrição

# CASO DE USO - Definir Objetivo Nutricional (Jackson Barbosa dos Anjos - 10418478)
## Especificação de Requisitos de Software 

### Versão 1.0

**Histórico de Revisão**

| Data       | Versão | Descrição                         | Autor            |
|------------|--------|-----------------------------------|------------------|
| 21/09/2024 | 1.0    | Especificação do caso de uso "Definir objetivo" | Jackson dos Anjos |
| 02/10/2024 | 1.1    | Reajustes nos requisitos | Jackson dos Anjos |

---

## Sumário

- [Objetivo do Documento](#objetivo-do-documento)
- [Definições, Acrônimos e Abreviações](#definições-acrônimos-e-abreviações)
- [Caso de Uso – Definir Objetivo](#caso-de-uso--definir-objetivo)
- [Regras de Negócio dos Casos de Uso](#regras-de-negócio-dos-casos-de-uso)

---

## Objetivo do Documento

Este documento identifica e descreve os requisitos do caso de uso "Definir objetivo" para o projeto da Plataforma de Monitoramento de Refeições e Nutrição, com foco na funcionalidade em que o cliente pode escolher um objetivo de saúde, como emagrecer, ganhar massa muscular, ou outro objetivo relacionado à saúde.

---

## Definições, Acrônimos e Abreviações

- **Cliente:** Pessoa que utiliza o sistema para atingir um objetivo nutricional e acompanhar seu progresso.
- **Nutricionista:** Profissional de saúde que auxilia o cliente a definir e atingir metas nutricionais.
- **Definir objetivo:** Funcionalidade onde o cliente escolhe metas de saúde específicas, como emagrecer, ganhar massa muscular ou outro objetivo de saúde.
- **Sistema:** Plataforma utilizada por clientes e nutricionistas para acompanhar refeições, metas e progressos.

---

## Caso de Uso – Definir Objetivo Nutricional

| Identificador | UC004                     |
|---------------|----------------------------|
| Nome          | Definir Objetivo Nutricional|
| Atores        | Cliente|

**Sumário:** Este caso de uso descreve o processo no qual o cliente define seu objetivo nutricional na plataforma (como emagrecer, ganhar massa muscular ou melhorar a saúde em geral). Com base no objetivo definido, o sistema poderá sugerir ajustes e monitorar o progresso do cliente.  
**Complexidade:** Média  

### Regras de Negócio

- **RN1:** O sistema deve permitir a escolha de diferentes objetivos nutricionais.
- **RN2:** As recomendações nutricionais devem ser ajustadas com base no objetivo.
- **RN3:** Nutricionistas podem ajustar os objetivos do cliente conforme necessário.
- **RN4:** O questionário deve ser completamente preenchido para que o sistema possa gerar recomendações precisas.
- **RN5:** O sistema deve permitir ao cliente agendar consultas com uma Nutricionista a qualquer momento durante o processo.
- **RN6:** As informações fornecidas pelo cliente no questionário devem ser armazenadas de forma segura e confidencial.

### Pré-condições

- O usuário deve ter um perfil completo com informações básicas como peso, altura, idade, sexo, nível de atividade física e objetivos gerais de saúde.
- O usuário deve estar preparado para responder a um questionário detalhado sobre seus hábitos e preferências alimentares.

### Pós-condições

- O sistema registra o objetivo nutricional detalhado do cliente.
- Uma Nutricionista é alocada para o cliente, e uma consulta é agendada, se necessário.
- Um plano nutricional personalizado é criado e disponibilizado para o cliente.
- O sistema ajusta as recomendações e inicia o monitoramento do progresso do cliente com base no plano definido.

---

## Fluxo Principal:

| Ações do Ator                      | Ações do Sistema                              |
|------------------------------------|-----------------------------------------------|
| 1. O cliente acessa a área de definição de objetivo nutricional. | 2. O sistema exibe um questionário detalhado sobre hábitos alimentares, objetivos de saúde, restrições alimentares, etc. |
| 3. O cliente responde ao questionário, fornecendo informações detalhadas. | 4. O sistema analisa as respostas e sugere possíveis objetivos nutricionais e planos dietéticos. |
| 5. O cliente revisa as sugestões e seleciona um objetivo e plano. | 6. O sistema aloca uma Nutricionista para acompanhar o cliente e possibilita o agendamento de uma consulta. |
| 7. O cliente confirma o objetivo e agenda uma consulta com a Nutricionista, se necessário. | 8. O sistema salva o objetivo, atualiza o perfil do cliente e inicia o monitoramento do progresso com base no plano personalizado. |


---

## Fluxos Alternativos

### Fluxo Alternativo – Passo 3 - O cliente não escolhe um objetivo:
| Ações do Ator                      | Ações do Sistema                              |
|------------------------------------|-----------------------------------------------|
| 3. O cliente decide não responder a todas as perguntas do questionário. | 4. O sistema informa que o questionário deve ser completamente preenchido para prosseguir e oferece a opção de salvar o progresso para continuar posteriormente. |
| 5. O cliente não concorda com os objetivos e planos sugeridos pelo sistema. | 6. O sistema oferece a opção de agendar uma consulta direta com uma Nutricionista para elaborar um plano personalizado. |

---

## Fluxos de Exceção

### Fluxo de Exceção – Passo 1 - O cliente não tem um perfil completo:

| Ações do Ator                      | Ações do Sistema                              |
|------------------------------------|-----------------------------------------------|
| 1. O cliente tenta acessar a área de definição de objetivo sem ter preenchido todas as informações necessárias. | 2. O sistema alerta o cliente para completar seu perfil antes de definir um objetivo. |
| 2a.  O sistema encontra um erro ao carregar o questionário. | 2b. O sistema exibe uma mensagem de erro ao cliente e registra o problema para suporte técnico. |


---

## Regras de Negócio dos Casos de Uso

| Número | Regra de Negócio                                                |
|--------|-----------------------------------------------------------------|
| RN1    | O sistema deve permitir a escolha de diferentes objetivos nutricionais. |
| RN2    | As recomendações nutricionais devem ser ajustadas com base no objetivo. |
| RN3    | Nutricionistas podem ajustar os objetivos do cliente conforme necessário. |
| RN4    | O questionário deve ser completamente preenchido para que o sistema possa gerar recomendações precisas. |
| RN5    | O sistema deve permitir ao cliente agendar consultas com uma Nutricionista a qualquer momento durante o processo. |
| RN6    | As informações fornecidas pelo cliente no questionário devem ser armazenadas de forma segura e confidencial. |
