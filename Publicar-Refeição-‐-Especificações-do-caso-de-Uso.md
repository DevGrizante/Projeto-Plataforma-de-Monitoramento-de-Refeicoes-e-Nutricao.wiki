# Plataforma de Monitoramento de Refeições e Nutrição

## CASO DE USO - Publicar Refeição (Danilo Yui Honda - 10419625)

### Especificação de Requisitos de Software

#### Versão 1.0

### Histórico de Revisão

| Data       | Versão | Descrição                | Autor                        |
|------------|--------|--------------------------|------------------------------|
| 19/09/2024 | 1.0    | Especificação do Cenário  | Danilo Yui Honda              |
| 22/09/2024 | 1.1    | Alteração nos requisitos  | Danilo Yui Honda              |

---

### Sumário

- Objetivo do Documento
- Definições Acrônimos e Abreviações
- Caso de Uso – Publicar refeição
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

### Caso de Uso – Publicar Refeição

| Identificador | UC005                |
|---------------|----------------------|
| Nome          | Publicar Refeição     |
| Atores        | Cliente               |

**Sumário**  
Este caso de uso descreve o processo no qual o cliente publica uma refeição na plataforma. O cliente pode registrar os detalhes da refeição, como alimentos consumidos, quantidades e horários, para que o nutricionista possa acompanhar o progresso e ajustar o plano nutricional, se necessário.

- **Complexidade**: Baixa

### Regras de Negócio

- **RN1**: A refeição deve ser publicada com informações suficientes para análise do nutricionista, como data, hora e alimentos consumidos.
- **RN2**: O sistema deve validar se todas as informações obrigatórias foram preenchidas corretamente antes de permitir a publicação.
- **RN3**: O cliente pode adicionar fotos opcionais da refeição publicada.

---

### Pré-condições

- O cliente deve estar autenticado na plataforma.
- O cliente deve possuir um plano nutricional ativo.

### Pós-condição

- A refeição será publicada e ficará disponível para o nutricionista revisar.
- O cliente poderá visualizar a refeição publicada e seu histórico de refeições.

### Pontos de Inclusão

- **Ajustar Refeição**: Este ponto de inclusão ocorre quando o cliente deseja editar ou corrigir uma refeição publicada anteriormente.

### Pontos de Extensão

- **Adicionar Foto da Refeição**: Este ponto de extensão permite ao cliente adicionar uma foto da refeição para uma melhor análise pelo nutricionista.

---

## Fluxo Principal

| Ações do Ator                      | Ações do Sistema                              |
|------------------------------------|-----------------------------------------------|
| 1. O cliente acessa a seção de refeições na plataforma. | 2. O sistema exibe a interface para registrar uma nova refeição. |
| 3. O cliente insere as informações da refeição (alimentos, porções, horário, etc.). | 4. O sistema valida os dados inseridos. |
| 5. O cliente publica a refeição.   | 6. O sistema salva a refeição e a disponibiliza para o nutricionista. |
|                                    | 7. O sistema envia uma notificação ao nutricionista informando sobre a nova refeição publicada. |

---

### Fluxo Alternativo – Passo 3

| Ações do Ator                      | Ações do Sistema                              |
|------------------------------------|-----------------------------------------------|
| 3. O cliente não insere todas as informações obrigatórias. | 4. O sistema alerta o cliente sobre os campos obrigatórios que faltam ser preenchidos. |

---

## Regras de Negócio Casos de Uso

| Número | Regra de Negócio                                                                 |
|--------|----------------------------------------------------------------------------------|
| RN1    | A refeição deve ser publicada com informações suficientes para análise do nutricionista.   |
| RN2    | O sistema deve validar se todas as informações obrigatórias foram preenchidas corretamente antes de permitir a publicação. |
| RN3    | O cliente pode adicionar fotos opcionais da refeição publicada. |
