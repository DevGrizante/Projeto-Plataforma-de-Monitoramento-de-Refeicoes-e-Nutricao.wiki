# Plataforma de Monitoramento de Refeições e Nutrição

# CASO DE USO - Definir Objetivo Nutricional (Jackson Barbosa dos Anjos - 10418478)
## Especificação de Requisitos de Software 

### Versão 1.0

**Histórico de Revisão**

| Data       | Versão | Descrição                         | Autor            |
|------------|--------|-----------------------------------|------------------|
| 19/09/2024 | 1.0    | Especificação do caso de uso "Definir objetivo" | Jackson dos Anjos |
| 21/09/2024 | 1.1    | Alterações na especificação do caso de uso | Jackson dos Anjos |
| 02/10/2024 | 1.2    | Reajustes nos requisitos | Jackson dos Anjos |
| 22/10/2024 | 1.3    | Alterações nos fluxos  | Jackson dos Anjos |
| 23/10/2024 | 1.4    | Adicionei telas do Figma  | Jackson dos Anjos |
| 04/11/2024 | 1.5    | Diagrama de Sequência Inicial e ajuste no fluxo principal  | Jackson dos Anjos |
| 07/11/2024 | 1.6    | Ajuste no Diagrama de Sequência Inicial | Jackson dos Anjos |
| 08/11/2024 | 1.7    | Adicionei Diagrama de Sequência Completo| Jackson dos Anjos |
| 13/11/2024 | 1.8    | Adicionei Diagrama de Classes | Jackson dos Anjos |

---

## Sumário

- [Objetivo do Documento](#objetivo-do-documento)
- [Definições, Acrônimos e Abreviações](#definições-acrônimos-e-abreviações)
- [Caso de Uso – Definir Objetivo](#caso-de-uso--definir-objetivo)
- [Regras de Negócio dos Casos de Uso](#regras-de-negócio-dos-casos-de-uso)
- [Telas do Figma](#Telas-feitas-no-Figma)

---

## Objetivo do Documento

Este documento identifica e descreve os requisitos do caso de uso "Definir objetivo" para o projeto da Plataforma de Monitoramento de Refeições e Nutrição, com foco na funcionalidade em que o cliente pode escolher um objetivo de saúde através de um questionário detalhado, que irá gerar recomendações personalizadas, um nutricionista para apoio, e o desenvolvimento de um plano nutricional personalizado.

---

## Definições, Acrônimos e Abreviações

- **Cliente:** Pessoa que utiliza o sistema para atingir um objetivo nutricional e acompanhar seu progresso.
- **Nutricionista:** Profissional de saúde que auxilia o cliente a definir e atingir metas nutricionais.
- **Definir objetivo:** Funcionalidade onde o cliente escolhe metas de saúde específicas, como emagrecer, ganhar massa muscular ou outro objetivo de saúde.
- **Sistema:** Plataforma utilizada por clientes e nutricionistas para acompanhar refeições, metas e progressos.
- **Questionário:** Um conjunto detalhado de perguntas que coleta informações sobre os hábitos alimentares, histórico de saúde, restrições alimentares e objetivos do cliente.
- **Plano Nutricional Personalizado:** Um plano de dieta e estilo de vida adaptado às necessidades específicas do cliente, elaborado pela Nutricionista.
- **Consulta:** Uma reunião (presencial ou virtual) entre o cliente e a Nutricionista para discutir o plano nutricional e o progresso.
- **Acompanhamento:** O processo contínuo de monitoramento e ajuste do plano nutricional pelo cliente e pela Nutricionista.

---

## Caso de Uso – Definir Objetivo Nutricional

| Identificador | UC004                     |
|---------------|----------------------------|
| Nome          | Definir Objetivo Nutricional|
| Atores        | Cliente, Nutricionista |

**Sumário:** Este caso de uso descreve o processo no qual o cliente define seu objetivo nutricional na plataforma através de um questionário detalhado. Baseado nas respostas, um plano nutricional personalizado é criado, e um nutricionista é atribuído para guiar o cliente. O nutricionista revê as informações do cliente, da dicas de melhoria e monitora o seu progresso.   
**Complexidade:** Média  

### Regras de Negócio

- **RN1:** O sistema deve permitir a escolha de diferentes objetivos nutricionais.
- **RN2:** As recomendações nutricionais devem ser ajustadas com base no objetivo.
- **RN3:** Nutricionistas podem ajustar os objetivos do cliente conforme necessário.
- **RN4:** O questionário deve ser completamente preenchido para que o sistema possa gerar recomendações precisas.
- **RN5:** O sistema deve permitir ao cliente agendar consultas com uma Nutricionista a qualquer momento durante o processo.
- **RN6:** As informações fornecidas pelo cliente no questionário devem ser armazenadas de forma segura e confidencial.
- **RN7:** A Nutricionista deve revisar as respostas do questionário e preparar recomendações antes da consulta.
- **RN8:** O sistema deve permitir comunicação segura entre o cliente e a Nutricionista.
- **RN9:** A Nutricionista pode ajustar os objetivos e planos do cliente conforme necessário após a consulta.

### Pré-condições

- O usuário deve ter um perfil completo com informações básicas como peso, altura, idade, sexo, nível de atividade física e objetivos gerais de saúde.
- O usuário deve estar preparado para responder a um questionário detalhado sobre seus hábitos e preferências alimentares.
- O sistema deve ter Nutricionistas disponíveis para serem alocados aos clientes.
- A Nutricionista deve ter acesso ao sistema para revisar informações dos clientes.

### Pós-condições

- O sistema registra o objetivo nutricional detalhado do cliente.
- Uma Nutricionista é alocada para o cliente.
- Uma consulta é agendada entre o cliente e a Nutricionista.
- Um plano nutricional personalizado é preparado para discussão na consulta.
- O sistema ajusta as recomendações e inicia o monitoramento do progresso do cliente com base no plano definido.

---

## Fluxo Principal:

| Ações do Ator                      | Ações do Sistema                              |
|------------------------------------|-----------------------------------------------|
| 1. O cliente acessa o app e entra na área de definição de objetivo nutricional. | 2. O sistema exibe um questionário detalhado sobre hábitos alimentares, objetivos de saúde, restrições alimentares, etc. |
| 3. O cliente responde ao questionário, fornecendo informações detalhadas. | 4. O sistema analisa as respostas e sugere possíveis objetivos nutricionais. |
| 5. O cliente seleciona um objetivo e plano. | 6. O sistema sugere um plano dietético para o cliente e aloca uma Nutricionista para acompanhar o cliente e possibilita o agendamento de uma consulta. |
| 7. O cliente confirma o objetivo e agenda uma consulta com a Nutricionista. | 8. O sistema confirma o agendamento e notifica o cliente e a Nutricionista. |
| 9. A Nutricionista revisa as informações e dieta do cliente pós consulta. | 10. O sistema salva o objetivo, atualiza o perfil do cliente e inicia o monitoramento do progresso com base no plano personalizado. |


---

## Fluxos Alternativos

### Fluxo Alternativo – Passo 3 - O cliente não escolhe um objetivo:
| Ações do Ator                      | Ações do Sistema                              |
|------------------------------------|-----------------------------------------------|
| 1. O cliente não está cadastrado na plataforma. | 2. O sistema o direciona para tela de cadastro. |
| 3. O cliente decide não responder a todas as perguntas do questionário. | 4. O sistema informa que o questionário deve ser completamente preenchido para prosseguir e oferece a opção de salvar o progresso para continuar posteriormente. |
| 7. O cliente não concorda com os objetivos e planos sugeridos pelo sistema. | 8. O sistema oferece a opção de agendar uma consulta direta com uma Nutricionista para elaborar um plano personalizado. |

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
| RN7    | A Nutricionista deve revisar as respostas do questionário e preparar recomendações antes da consulta. |
| RN8    | O sistema deve permitir comunicação segura entre o cliente e a Nutricionista. |
| RN9    | A Nutricionista pode ajustar os objetivos e planos do cliente conforme necessário após a consulta. |
---

## Diagrama de Sequência Inicial

![diagrama de sequencia inicial](https://github.com/user-attachments/assets/3892dc34-e1c0-4439-a6ca-820cfcd9adb4)


## Diagrama de Sequência Completo

![Novo mural](https://github.com/user-attachments/assets/787a302a-2eba-4812-8414-aaf32c06acb4)


## Diagrama de Classes para caso de uso

![diagrama_classe_individual](https://github.com/user-attachments/assets/27aae0d7-895b-41d9-8e97-1efa39b8521f)
![diagrama de classe individual _ jack](https://github.com/user-attachments/assets/1f9f0a86-3abf-4de1-a1cd-69a7f7fd1d3d)


---
# Telas feitas no Figma

Home:

![image](https://github.com/user-attachments/assets/40363ec4-d260-4e2c-8090-1b7ca6823ece)

Login:

![image](https://github.com/user-attachments/assets/19d9270f-b660-458e-937d-503fb1d6d01c)

Cadastro:

![image](https://github.com/user-attachments/assets/33778e2d-e449-4659-9947-56146c6f5973)

Aba notificações:

![image](https://github.com/user-attachments/assets/8bfed613-10e6-4cbe-8015-3c848c3167e8)

Definir Objetivo:

![image](https://github.com/user-attachments/assets/415bd1e5-7dcb-4a70-94ed-79cac682d797)

Responder Questionário:

![image](https://github.com/user-attachments/assets/27455eeb-f941-4130-b38d-737531c09fcb)


Visão do cliente sobre nutricionista:

![image](https://github.com/user-attachments/assets/6932aac1-327d-4002-bf68-6a872b0c51a9)

Realizer agendamento:

![image](https://github.com/user-attachments/assets/271bdd0f-2d8a-4aff-8991-9ac055223a4d)

Verificar plano nutricional elaborado:

![image](https://github.com/user-attachments/assets/3fad48c1-e125-4e4b-8cf4-9e7535c54073)

Tirar dúvidas:

![image](https://github.com/user-attachments/assets/96b62ff6-887e-4b62-b8c5-926cce3ca976)

Trocar nutricionista:

![image](https://github.com/user-attachments/assets/221f1c04-73e4-4103-a4ec-77077a6f51ec)

Resultado do questionário (visão da nutricionista):

![image](https://github.com/user-attachments/assets/91f259ba-1b45-4fb7-b690-248ce0090a9f)



