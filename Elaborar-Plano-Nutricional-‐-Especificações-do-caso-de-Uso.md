# Plataforma de Monitoramento de Refeições e Nutrição

## Especificação de Requisitos de Software

### Versão 1.7

### Histórico de Revisão

| Data       | Versão | Descrição                                      | Autor                        |
|------------|--------|------------------------------------------------|------------------------------|
| 19/09/2024 | 1.0    | Especificação do Cenário                        | Luis Felipe Basacchi Darre    |
| 21/09/2024 | 1.1    | Alteração nos requisitos e ajustes no caso de uso | Luis Felipe Basacchi Darre    |
| 01/10/2024 | 1.2    | Reajustes nos requisitos                        | Luis Felipe Basacchi Darre    |
| 20/10/2024 | 1.3    | Reajustes nos requisitos conforme feedback                       | Luis Felipe Basacchi Darre    |
| 20/10/2024 | 1.4    | Telas do Figma                       | Luis Felipe Basacchi Darre    |
| 03/11/2024 | 1.5    | Diagrama de Sequencia Inicial                       | Luis Felipe Basacchi Darre    |
| 10/11/2024 | 1.6.1    | Diagrama de Sequencia Completo                       | Luis Felipe Basacchi Darre    |
| 13/11/2024 | 1.6.2    | Diagrama de Sequencia Completo com ajustes                       | Luis Felipe Basacchi Darre    |
| 13/11/2024 | 1.7    | Diagrama de Classes                      | Luis Felipe Basacchi Darre    |

---

### Sumário

- Objetivo do Documento
- Definições Acrônimos e Abreviações
- Caso de Uso – Elaborar Plano Nutricional
- Regras de Negócio Casos de Uso

---

## Objetivo do Documento

O objetivo deste documento é definir e descrever os requisitos funcionais do sistema de nutrição, incluindo os casos de uso que envolvem a interação entre pacientes, nutricionistas e o sistema. O plano nutricional é elaborado com base nas respostas de um questionário estruturado e será revisado conforme a evolução do paciente, seguindo as diretrizes estabelecidas.

---

## Definições Acrônimos e Abreviações

- **Paciente**: Pessoa que utiliza a plataforma para gerenciar sua alimentação e acompanhar seu progresso nutricional.
- **Nutricionista**: Profissional responsável por criar e ajustar planos nutricionais para os pacientes com base em suas metas.
- **Plano Nutricional**: Conjunto de recomendações alimentares elaborado pelo nutricionista para ajudar o paciente a atingir suas metas de saúde.
- **Progresso**: Medição dos resultados alcançados pelo paciente ao seguir o plano nutricional, monitorado tanto pelo paciente quanto pelo nutricionista.
- **Sistema**: Plataforma online onde os pacientes e nutricionistas interagem para gerenciar e acompanhar planos nutricionais e objetivos.

---

## Especificação do Cenário

### Caso de Uso – Elaborar Plano Nutricional

| Identificador | UC001                     |
|---------------|----------------------------|
| Nome          | Elaborar Plano Nutricional  |
| Atores        | Nutricionista               |

**Sumário**  
Este caso de uso descreve o processo no qual o nutricionista elabora ou ajusta o plano nutricional para um paciente com base nas respostas de um questionário estruturado. O plano pode incluir recomendações alimentares diárias e ajustes com base no progresso do paciente ao longo do tempo.

- **Complexidade**: Média

### Regras de Negócio
- **RN1**: O plano deve ser ajustado periodicamente de acordo com o progresso do paciente e suas metas nutricionais.
- **RN2**: O plano deve seguir as diretrizes de nutrição estabelecidas pela plataforma.
- **RN3**: O nutricionista deve ter acesso às respostas do questionário preenchido pelo paciente.

---

### Pré-condições
- O nutricionista deve estar afiliado e autenticado na plataforma.
- O paciente deve preencher um questionário nutricional com suas metas e preferências alimentares.
- O paciente deve ter solicitado a elaboração do plano ou agendado uma consulta com o nutricionista.

### Pós-condição
- O paciente terá um plano nutricional atualizado de acordo com suas respostas e progresso.
- O paciente será notificado sobre o novo plano e poderá agendar consultas de acompanhamento.

### Pontos de Inclusão
- **Ajustar Metas**: Este ponto de inclusão ocorre quando o nutricionista precisa ajustar as metas do paciente ao elaborar ou revisar o plano nutricional com base no progresso e nos feedbacks do paciente.

### Pontos de Extensão
- **Acompanhamento de Progresso**: Este ponto de extensão permite que o nutricionista modifique o plano ao observar o progresso do paciente e, se necessário, realizar ajustes nas recomendações.

---
## 1. Fluxo Principal

| **Ações do Ator**                                                      | **Ações do Sistema**                                                                       |
|------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| 1. O paciente acessa a plataforma e escolhe a opção de preencher um questionário nutricional. | 2. O sistema exibe um checklist detalhado com perguntas sobre metas de saúde, hábitos alimentares, restrições e preferências alimentares. |
| 3. O paciente preenche o questionário com as informações necessárias, incluindo dados sobre alergias e metas nutricionais. | 4. O sistema valida automaticamente as respostas para garantir que estão completas e corretas. |
| 5. O paciente submete o questionário e escolhe entre solicitar uma consulta com o nutricionista ou ter um plano elaborado diretamente a partir das respostas. | 6. O sistema armazena as respostas e, caso necessário, sugere que o paciente agende uma consulta, caso as informações estejam incompletas ou inconsistentes. |
| 7. O nutricionista acessa o sistema e analisa as respostas do paciente. | 8. O sistema organiza as respostas do questionário e sugere um plano nutricional inicial com base nas metas e preferências do paciente. |
| 9. O nutricionista ajusta o plano nutricional conforme necessário ou solicita mais informações ao paciente (se aplicável). | 10. O sistema valida o plano nutricional criado ou ajustado e o armazena no perfil do paciente. |
| 11. O nutricionista salva o plano e pode agendar revisões automáticas para monitorar o progresso do paciente. | 12. O sistema notifica o paciente de que o plano está disponível e recomenda um acompanhamento futuro. |
| 13. O paciente acessa a plataforma, visualiza o plano nutricional e pode dar feedback ou agendar uma consulta de acompanhamento com o nutricionista. | 14. O sistema permite que o paciente interaja diretamente com o nutricionista, agendando consultas ou enviando mensagens pelo sistema. |

---

## 2. Fluxos Alternativos

### 2.1 Fluxo Alternativo – Paciente não conclui o preenchimento do questionário

| **Ações do Ator**                                                      | **Ações do Sistema**                                                                       |
|------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| 1. O paciente inicia o preenchimento do questionário, mas sai da plataforma antes de concluí-lo. | 2. O sistema salva automaticamente as respostas preenchidas até o momento. |
| 3. O paciente tenta acessar novamente o questionário mais tarde.        | 4. O sistema carrega as respostas salvas e permite ao paciente continuar de onde parou. |
| 5. O paciente conclui o preenchimento do questionário e submete as respostas. | 6. O sistema segue o fluxo principal a partir do passo 4. |

---

### 2.2 Fluxo Alternativo – Nutricionista solicita informações adicionais

| **Ações do Ator**                                                      | **Ações do Sistema**                                                                       |
|------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| 1. O nutricionista acessa as respostas do paciente e percebe que as informações fornecidas são insuficientes ou inconsistentes. | 2. O sistema permite ao nutricionista enviar uma solicitação de informações adicionais ao paciente. |
| 3. O paciente recebe a solicitação e fornece as informações solicitadas. | 4. O sistema atualiza o perfil do paciente com as novas informações. |
| 5. O nutricionista elabora o plano com base nas informações atualizadas. | 6. O sistema armazena o plano atualizado e notifica o paciente. |

---



## 3. Fluxos de Exceção

### 3.1 Fluxo de Exceção – Erro ao validar o questionário

| **Ações do Ator**                                                      | **Ações do Sistema**                                                                       |
|------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| 1. O paciente submete o questionário preenchido.                        | 2. O sistema tenta validar as respostas, mas ocorre um erro no processo de validação.       |
| 3. O sistema exibe uma mensagem de erro ao paciente e solicita que ele tente novamente. | 4. O paciente tenta submeter o questionário novamente ou entra em contato com o suporte técnico. |
| 5. O suporte técnico resolve o problema, e o paciente consegue submeter o questionário corretamente. | 6. O sistema segue o fluxo principal a partir do passo 4. |

---

### 3.2 Fluxo de Exceção – Nutricionista não responde

| **Ações do Ator**                                                      | **Ações do Sistema**                                                                       |
|------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| 1. O paciente preenche o questionário e solicita um plano nutricional ou agendamento de consulta. | 2. O sistema envia uma notificação ao nutricionista, mas o nutricionista não responde dentro do prazo esperado. |
| 3. O sistema envia uma notificação de lembrete ao nutricionista.        | 4. O nutricionista ainda não responde, então o sistema oferece ao paciente a opção de escolher outro nutricionista. |
| 5. O paciente escolhe outro nutricionista disponível.                  | 6. O sistema notifica o novo nutricionista, e o fluxo principal continua. |

---

### 3.3 Fluxo de Exceção – Paciente não consegue acessar o plano

| **Ações do Ator**                                                      | **Ações do Sistema**                                                                       |
|------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| 1. O nutricionista finaliza o plano nutricional e salva no sistema.    | 2. O sistema notifica o paciente de que o plano está disponível, mas o paciente não consegue acessá-lo. |
| 3. O paciente entra em contato com o suporte técnico.                  | 4. O suporte técnico identifica o problema e corrige o erro de acesso no sistema. |
| 5. O paciente tenta novamente e consegue visualizar o plano nutricional. | 6. O fluxo principal segue com a visualização e feedback do plano. |



---

## Regras de Negócio Casos de Uso

| Número | Regra de Negócio                                                                 |
|--------|----------------------------------------------------------------------------------|
| RN1    | O plano deve ser ajustado periodicamente de acordo com o progresso do paciente.   |
| RN2    | O plano deve seguir as diretrizes de nutrição estabelecidas pela plataforma.      |
| RN3    | O nutricionista deve ter acesso às respostas do questionário preenchido pelo paciente. |

---
# Diagrama de Sequencia Inicial

![Digrama Sequencia Inicial Plano Nutricional](https://github.com/user-attachments/assets/ad0b7cf7-a8a4-4017-8d81-af83c56af9e4)

---
# Diagrama de Sequencia Completo

![image](https://github.com/user-attachments/assets/95081240-94bf-412a-9d26-d6ba7396b517)

---

# Diagrama de Classes

![image](https://github.com/user-attachments/assets/3c1d1467-1e0d-4fee-bd6b-8b69615f5610)

---
# Telas feitas no figma

Home:

![image](https://github.com/user-attachments/assets/b93fc71e-4bf3-4411-9a78-9c0c67a35e69)

Login:

![image](https://github.com/user-attachments/assets/19d9270f-b660-458e-937d-503fb1d6d01c)

Cadastro:

![image](https://github.com/user-attachments/assets/33778e2d-e449-4659-9947-56146c6f5973)

Central de notificações:

![image](https://github.com/user-attachments/assets/a6df16a2-9504-4abe-9e1e-2bc05528d785)

Responder Questionario(Paciente):

![image](https://github.com/user-attachments/assets/e966ac7d-35a1-4837-944a-326d601d9fd1)

Acessar Plano Nutricional(Paciente):

![image](https://github.com/user-attachments/assets/e66b3ab3-842d-4127-8eca-7ad226b16780)

Ver Resultados dos Questionarios(Nutricionista):

![image](https://github.com/user-attachments/assets/caa6fbdf-2bd5-434e-8775-13efa959c0fc)

Elaborar Plano(Nutricionista):

![image](https://github.com/user-attachments/assets/af68c42f-d3de-4894-882c-cfe1292d95a3)



