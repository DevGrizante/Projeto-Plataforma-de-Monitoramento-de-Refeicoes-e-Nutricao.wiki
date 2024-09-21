# Plataforma de Monitoramento de Refeições e Nutrição

# CASO DE USO - Definir Objetivo Nutricional (Jackson Barbosa dos Anjos - 10418478)
## Especificação de Requisitos de Software 

### Versão 1.0

**Histórico de Revisão**

| Data       | Versão | Descrição                         | Autor            |
|------------|--------|-----------------------------------|------------------|
| 21/09/2021 | 1.0    | Especificação do caso de uso "Definir objetivo" | Jackson dos Anjos |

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
| Atores        | Cliente e Nutricionista    |

**Sumário:** Este caso de uso descreve o processo no qual o cliente define seu objetivo nutricional na plataforma (como emagrecer, ganhar massa muscular ou melhorar a saúde em geral). Com base no objetivo definido, o sistema poderá sugerir ajustes e monitorar o progresso do cliente.  
**Complexidade:** Média  

### Regras de Negócio

- **RN1:** O sistema deve permitir a escolha de diferentes objetivos nutricionais.
- **RN2:** As recomendações nutricionais devem ser ajustadas com base no objetivo.
- **RN3:** Nutricionistas podem ajustar os objetivos do cliente conforme necessário.

### Pré-condições

- O usuário deve ter um perfil completo com informações como peso, altura, idade, sexo, nível de atividade física e objetivos gerais de saúde.

### Pós-condições

- O sistema deve refletir o novo objetivo definido pelo cliente e ajustar os relatórios de progresso de acordo com o objetivo.

---

## Fluxo Principal:

| Ações do Ator                      | Ações do Sistema                              |
|------------------------------------|-----------------------------------------------|
| 1. O cliente acessa a área de definição de objetivo. | 2. O sistema exibe as opções de objetivos (emagrecer, ganhar músculos, etc.). |
| 3. O cliente seleciona um dos objetivos disponíveis. | 4. O sistema registra o objetivo selecionado e ajusta as recomendações e cálculos nutricionais. |
| 5. O cliente confirma o objetivo escolhido. | 6. O sistema salva o objetivo e começa a monitorar o progresso com base no objetivo definido. |
| 7. O nutricionista pode ajustar o objetivo do cliente de acordo com o acompanhamento do progresso. | 8. O sistema reflete as alterações feitas pelo nutricionista e notifica o cliente. |

---

## Fluxos Alternativos

### Fluxo Alternativo – Passo 3 - O cliente não escolhe um objetivo:
| Ações do Ator                      | Ações do Sistema                              |
|------------------------------------|-----------------------------------------------|
| 3. O cliente não seleciona nenhum dos objetivos. | 4. O sistema exibe uma mensagem solicitando que o cliente escolha um objetivo antes de continuar. |

---

## Fluxos de Exceção

### Fluxo de Exceção – Passo 1 - O cliente não tem um perfil completo:

| Ações do Ator                      | Ações do Sistema                              |
|------------------------------------|-----------------------------------------------|
| 1. O cliente tenta acessar a área de definição de objetivo sem ter preenchido todas as informações necessárias. | 2. O sistema alerta o cliente para completar seu perfil antes de definir um objetivo. |


---

## Regras de Negócio dos Casos de Uso

| Número | Regra de Negócio                                                |
|--------|-----------------------------------------------------------------|
| RN1    | O sistema deve permitir a escolha de diferentes objetivos nutricionais. |
| RN2    | As recomendações nutricionais devem ser ajustadas com base no objetivo. |
| RN3    | Nutricionistas podem ajustar os objetivos do cliente conforme necessário. |
