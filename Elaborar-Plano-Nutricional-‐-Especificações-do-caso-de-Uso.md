# Plataforma de Monitoramento de Refeições e Nutrição

# CASO DE USO - Elaborar Plano Nutricional (Luis Felipe Basacchi Darre - 10419477)

## Especificação de Requisitos de Software 

### Versão 1.0

### Histórico de Revisão

| Data       | Versão | Descrição                | Autor                        |
|------------|--------|--------------------------|------------------------------|
| 19/09/2024 | 1.0    | Especificação do Cenário  | Luis Felipe Basacchi Darre    |
| 21/09/2024 | 1.1    | Alteração nos requisitos  | Luis Felipe Basacchi Darre    |

---

### Sumário

- Objetivo do Documento
- Definições Acrônimos e Abreviações
- Caso de Uso – Elaborar Plano Nutricional
- Regras de Negócio Casos de Uso

---

## Objetivo do Documento

O objetivo deste documento é definir e descrever os requisitos funcionais do sistema de nutrição, incluindo os casos de uso que envolvem a interação entre os clientes, nutricionistas e o sistema. Este documento serve como um guia para o desenvolvimento e validação das funcionalidades, garantindo que as necessidades dos usuários sejam atendidas.

---

## Definições Acrônimos e Abreviações

- **Cliente**: Pessoa que utiliza a plataforma para gerenciar sua alimentação e acompanhar seu progresso nutricional.
- **Nutricionista**: Profissional responsável por criar e ajustar planos nutricionais para os clientes com base em suas metas.
- **Plano Nutricional**: Conjunto de recomendações alimentares elaborado pelo nutricionista para ajudar o cliente a atingir suas metas de saúde.
- **Progresso**: Medição dos resultados alcançados pelo cliente ao seguir o plano nutricional monitorado tanto pelo cliente quanto pelo nutricionista.
- **Sistema**: Plataforma online onde os clientes e nutricionistas interagem para gerenciar e acompanhar planos nutricionais e objetivos.

---

## Especificação do Cenário

### Caso de Uso – Elaborar Plano Nutricional

| Identificador | UC004                     |
|---------------|----------------------------|
| Nome          | Elaborar Plano Nutricional  |
| Atores        | Nutricionista               |

**Sumário**  
Este caso de uso descreve o processo no qual o nutricionista elabora ou ajusta o plano nutricional para um cliente com base nos objetivos definidos pelo próprio cliente. O plano pode incluir recomendações alimentares diárias e ajustes com base no progresso do cliente.

- **Complexidade**: Média

### Regras de Negócio
- **RN1**: O plano deve ser ajustado periodicamente de acordo com o progresso do cliente e suas metas nutricionais.
- **RN2**: O plano deve seguir as diretrizes de nutrição estabelecidas pela plataforma.
- **RN3**: O nutricionista deve ter acesso às informações de refeições publicadas pelo cliente.

---

### Pré-condições
- O nutricionista deve estar afiliado e autenticado na plataforma.
- O cliente já deve ter definido seus objetivos nutricionais.
- O cliente deve ter publicado ao menos uma refeição para análise.

### Pós-condição
- O cliente terá um plano nutricional atualizado de acordo com seus objetivos e progresso.
- O cliente será notificado sobre o novo plano.

### Pontos de Inclusão
- **Ajustar Metas**: Este ponto de inclusão ocorre quando o nutricionista precisa ajustar as metas do cliente ao elaborar ou revisar o plano nutricional.

### Pontos de Extensão
- **Acompanhamento de Progresso**: Este ponto de extensão permite que o nutricionista modifique o plano ao observar o progresso do cliente.

---

## Fluxo Principal

| Ações do Ator                      | Ações do Sistema                              |
|------------------------------------|-----------------------------------------------|
| 1. O nutricionista acessa o perfil do cliente. | 2. O sistema exibe o perfil e os dados de progresso do cliente. |
| 3. O nutricionista analisa os objetivos definidos pelo cliente. | |
| 4. O nutricionista revisa as refeições publicadas pelo cliente. | |
| 5. O nutricionista elabora ou ajusta o plano nutricional com base nos dados do cliente. | 6. O sistema valida o plano criado ou ajustado. |
| 7. O nutricionista salva o plano no sistema. | 8. O sistema salva o plano e envia uma notificação para o cliente. |

---

### Fluxo Alternativo – Passo 4

| Ações do Ator                      | Ações do Sistema                              |
|------------------------------------|-----------------------------------------------|
| 4. O nutricionista não encontra refeições publicadas pelo cliente. | 5. O sistema avisa que o cliente não possui refeições registradas. |

---


---

## Regras de Negócio Casos de Uso

| Número | Regra de Negócio                                                                 |
|--------|----------------------------------------------------------------------------------|
| RN1    | O plano deve ser ajustado periodicamente de acordo com o progresso do cliente.   |
| RN2    | O plano deve seguir as diretrizes de nutrição estabelecidas pela plataforma.      |
| RN3    | O nutricionista deve ter acesso às informações de refeições publicadas pelo cliente. |
