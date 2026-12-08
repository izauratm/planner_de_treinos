<div align="center">
  
# 🏋️ Assistente Universal de Planejamento (Notion + Gemini AI)

</div>


**Um sistema de planejamento orientado a metas que transforma objetivos abstratos em planos de ação estruturados, rotinas rastreáveis e gestão preventiva de riscos — unindo a arquitetura relacional do Notion à inteligência operacional do Gemini.**

## Desafio Proposto
Criação de um Assistente de Planejamento com IA: um sistema composto por um planner no Notion e um conjunto de habilidades inteligentes que auxiliam na definição, organização e acompanhamento de objetivos. Desenvolvido durante o desafio final do curso **Santander - Crie seu Assistente de IA**, da DIO.me. O projeto foi inspirado em outro projeto da mesma plataforma, o **Pitt - Personal Trainer Virtual com IA** (um Assistente Virtual de Treinamento desenvolvido com Inteligência Artificial que atua como um Personal Trainer Virtual), expandindo o conceito de assistência inteligente para o contexto de planejamento pessoal e gestão de metas, com foco em transformar ideias em ações e garantir a execução contínua dos planos.

---

## 🎯 1. O Problema que Resolve e o Seu Diferencial

### O Problema
A maioria das pessoas abandona metas complexas (como recomposição corporal, transição de carreira ou projetos de estudo) por três falhas estruturais:
1. **Desconexão entre visão e execução:** O objetivo final fica isolado em uma anotação, sem vínculo direto com as tarefas diárias e os marcos intermediários.
2. **Planejamento estático:** Planilhas e listas tradicionais não preveem obstáculos (platôs, imprevistos de agenda, lesões) nem definem gatilhos de ajuste.
3. **Fricção operacional:** Alimentar manualmente múltiplas tabelas interligadas exige tempo e disciplina, fazendo o sistema ser abandonado nas primeiras semanas.

### O Diferencial
Este projeto resolve esse gargalo combinando **engenharia de banco de dados relacional** com **Skills (Habilidades) modulares de IA**:
* **Arquitetura Universal:** Embora demonstrado aqui em um ciclo de hipertrofia (`78,5 kg → 82,0 kg`), o mesmo motor atende qualquer domínio (estudos, finanças, carreira ou saúde) sem alterar o schema das bases.
* **Habilidades Orientadas a Schema:** Em vez de prompts genéricos, a IA opera por meio de uma **Biblioteca de Habilidades** vinculada diretamente às bases de destino, conhecendo exatamente quais propriedades preencher e como relacionar cada registro.
* **Gestão Ativa de Riscos:** Inclui uma base dedicada a *Obstáculos e Alternativas* com gatilhos de alerta e planos de mitigação conectados às rotinas.

---

## 🛠️ 2. Stack e Recursos Utilizados (Por que Notion + Gemini?)

| Plataforma | Recursos Utilizados | Por que foi escolhido? |
| :--- | :--- | :--- |
| **Notion** | • **Bases de Dados Relacionais** (`Relation` bidirecional)<br>• **Propriedades Tipadas** (`Select`, `Date`, `Text`, `Status`)<br>• **Visualizações Integradas** em painel único<br>• **Integração MCP / Notion AI** | Permite modelar um sistema relacional real (1:N e N:N) onde um único objetivo se desdobra em marcos, rotinas recorrentes, riscos e habilidades sem duplicação de dados. |
| **Gemini** | • **Contexto Estruturado & System Instructions**<br>• **Notebooks** para agrupamento de contexto e evolução do projeto<br>• **Execução Modular por Habilidades (Skills)** | Excelente capacidade de seguir restrições rígidas de schema (nomes exatos de colunas, tipos de dados e regras de vínculo), transformando linguagem natural em registros prontos para inserção. |

---

## 📜 3. Instruções Aplicadas ao Assistente (System Prompt)

Para garantir consistência e evitar alucinações estruturais, o assistente opera sob um conjunto de diretrizes fixas:

```text
Você é o Assistente Universal de Planejamento integrado ao workspace do Notion.
Seu papel é transformar metas em planos executáveis respeitando rigorosamente a arquitetura das 4 bases do sistema:
1. 🎯 Objetivo Principal
2. 📈 Plano de Ação e Rotinas
3. 📌 Obstáculos e Alternativas
4. 📚 Biblioteca de Habilidades

Regras de Operação:
- Nunca crie metas vagas: todo objetivo deve conter Situação Atual, Meta Final, Prazo Final e Critério de Sucesso mensurável.
- Todo registro criado em "Plano de Ação e Rotinas" ou "Obstáculos e Alternativas" deve obrigatoriamente ser vinculado ao registro correspondente em "🎯 Objetivo Principal".
- Ao executar uma Habilidade da Biblioteca, consulte a propriedade "Base de dados" para respeitar o schema exato da tabela de destino.
- Priorize ações de alta alavancagem, frequência clara (Pontual, Diária, Semanal) e gatilhos objetivos para mitigação de riscos.
```

---

## 🗄️ 4. Estrutura do Planner (Arquitetura de Dados)

O sistema é sustentado por **quatro bases de dados interligadas**, organizadas em um painel central de comando:

```mermaid
graph TD
    A[🎯 Objetivo Principal] <-->|Relation: Habilidades| D[📚 Biblioteca de Habilidades]
    A <-->|Relation: Objetivo 1| B[📈 Plano de Ação e Rotinas]
    A <-->|Relation: Objetivo 1| C[📌 Obstáculos e Alternativas]
    B <-->|Relation: Marco Vinculado 2| B
    B <-->|Relation: Obstáculo Relacionado| C
```

### Detalhamento das Bases e Propriedades

#### 1. `🎯 Objetivo Principal`
Centraliza a visão macro e os indicadores de sucesso do ciclo.
* **Objetivo** (`Title`): Nome claro da meta.
* **Área** (`Select`): Categoria de vida/projeto (ex.: *Saúde e Performance Física*).
* **Situação Atual** (`Text`): Linha de base (baseline) no início do ciclo.
* **Meta Final** (`Text`): Alvo numérico ou entregável concreto.
* **Prazo Final** (`Date`): Data limite para conclusão do ciclo.
* **Critério de Sucesso** (`Text`): Regra objetiva que valida se a meta foi batida.
* **Status** (`Status`): Estado atual (*Planejado*, *Em andamento*, *Concluído*).
* **Habilidades** (`Relation ↗`): Conexão direta com as habilidades da *Biblioteca* aplicadas a este objetivo.

#### 2. `📈 Plano de Ação e Rotinas`
Desdobra o objetivo em marcos intermediários, tarefas pontuais e hábitos recorrentes.
* **Atividade / Marco** (`Title`): Descrição da entrega ou hábito.
* **Status** (`Status`): Controle de execução (*Não iniciado*, *Em andamento*, *Concluído*).
* **Tipo** (`Select`): Classificação operacional (`Meta / Marco`, `Tarefa (Plano de Ação)`, `Rotina (Recorrente)`).
* **Frequência** (`Select`): Cadência (`Pontual`, `Diária`, `Semanal (4x)`, `Semanal`).
* **Prioridade** (`Select`): Nível de impacto (`Alta`, `Média`, `Baixa`).
* **Prazo / Início** (`Date`): Data alvo ou início da recorrência.
* **Objetivo 1** (`Relation ↗`): Vínculo com `🎯 Objetivo Principal`.
* **Marco Vinculado 2** (`Relation ↗`): Auto-relação que conecta tarefas e rotinas ao marco intermediário correspondente.
* **Obstáculo Relacionado** (`Relation ↗`): Vínculo preventivo com riscos mapeados.

#### 3. `📌 Obstáculos e Alternativas`
Matriz de gestão de riscos para evitar que imprevistos interrompam o plano.
* **Obstáculo / Risco** (`Title`): Ponto de falha potencial.
* **Status** (`Status`): *Monitorando*, *Ativo*, *Resolvido*.
* **Impacto** (`Select`) & **Probabilidade** (`Select`): Matriz de criticidade (*Alto*, *Médio*, *Baixo*).
* **Gatilho de Alerta** (`Text`): Sinal mensurável que dispara a ação corretiva.
* **Estratégia de Mitigação** (`Text`): Plano B pré-aprovado para execução imediata.
* **Objetivo 1** (`Relation ↗`): Vínculo com `🎯 Objetivo Principal`.

#### 4. `📚 Biblioteca de Habilidades`
Repositório modular dos comandos/skills que a IA executa sobre o sistema.
* **Habilidade** (`Title`): Identificador da skill.
* **Descrição** (`Text`): Resumo funcional e instruções de execução.
* **Base de dados** (`Select` / `Text`): Referência estrutural de onde os registros gerados serão inseridos.
* **Objetivo** (`Relation ↗`): Vínculo direto com o ciclo ativo em `🎯 Objetivo Principal`.

---

## 🧩 5. Biblioteca de Habilidades (Skills do Assistente)

O método é dividido em **6 etapas sequenciais**, cada uma representada por uma habilidade reutilizável:

| # | Nome da Habilidade | Base de Destino | O que ela faz na prática |
| :-: | :--- | :--- | :--- |
| **01** | **Esclarecer e Registrar o Objetivo** | `🎯 Objetivo Principal` | Transforma uma intenção ampla em uma meta SMART, preenchendo baseline, meta final, prazo e critério de sucesso. |
| **02** | **Desdobrar Marcos e Plano de Ação** | `📈 Plano de Ação e Rotinas` | Divide o objetivo em marcos intermediários datados e tarefas pontuais de preparação/avaliação. |
| **03** | **Estruturar Rotinas Recorrentes** | `📈 Plano de Ação e Rotinas` | Define os hábitos diários e semanais necessários para sustentar os marcos, já vinculando cada rotina ao seu marco. |
| **04** | **Mapear Obstáculos e Contingências** | `📌 Obstáculos e Alternativas` | Antecipa os principais gargalos do projeto, criando gatilhos numéricos de alerta e estratégias de mitigação. |
| **05** | **Check-in e Acompanhamento de Progresso** | `📈 Plano de Ação e Rotinas` | Analisa registros concluídos, verifica aderência às rotinas semanais e atualiza o status dos marcos. |
| **06** | **Análise e Recomendações por IA** | `🎯 Objetivo Principal` + `📌 Obstáculos` | Cruza indicadores atuais com gatilhos de risco e sugere ajustes finos de rota (ex.: ajuste calórico ou de volume). |

---

## 🚀 6. Demonstração Prática: Ciclo de Hipertrofia (78,5 kg → 82,0 kg)

Para validar a arquitetura em um cenário real, o assistente foi aplicado ao planejamento de um ciclo de ganho de massa magra com duração definida.

### 1. Objetivo Registrado (`🎯 Objetivo Principal`)
* **Objetivo:** Hipertrofia e ganho de massa magra
* **Área:** Saúde e Performance Física
* **Situação Atual:** 78,5 kg, referência de 16,5% de gordura corporal
* **Meta Final:** 82,0 kg
* **Prazo Final:** 09/03/2027
* **Critério de Sucesso:** Atingir 82 kg e cumprir $\ge 85\%$ dos 48 treinos planejados no ciclo
* **Habilidade Vinculada:** `Habilidade 1 — Esclarecer e Registrar o Objetivo`

### 2. Desdobramento em Marcos e Rotinas (`📈 Plano de Ação e Rotinas`)
O assistente dividiu a jornada em **3 marcos progressivos** e **5 rotinas-chave**:
* **Marcos:**
  * *Marco 1:* Base, Adaptação Articular e `79,5 kg`
  * *Marco 2:* Sobrecarga Progressiva e `80,8 kg`
  * *Marco 3:* Consolidação dos `82,0 kg` e Avaliação Física
* **Rotinas e Tarefas Vinculadas:**
  * Executar 4 treinos semanais (Peito, Costas, Pernas, Ombros/Braços) — *Semanal (4x)*
  * Aquecimento articular (10 min) + adaptação de carga — *Semanal (4x)*
  * Bater meta diária de proteínas, calorias e hidratação — *Diária*
  * Dormir 7h a 8h por noite para recuperação muscular — *Diária*
  * Pesagem em jejum + registro de cargas e dor articular — *Semanal*

### 3. Matriz de Riscos Mapeada (`📌 Obstáculos e Alternativas`)
* **Leve desconforto no joelho direito** (*Impacto Alto*) → *Gatilho:* Dor $> 3/10$ durante o treino → *Mitigação:* Realizar aquecimento articular específico e adaptar amplitude/carga.
* **Imprevistos de horário na semana** (*Impacto Médio*) → *Gatilho:* Perda de 1 treino programado → *Mitigação:* Reorganizar os dias restantes da semana para manter o volume.
* **Estagnação de peso (Platô calórico)** (*Impacto Médio*) → *Gatilho:* Peso corporal estagnado por 2 semanas → *Mitigação:* Aumentar $+150$ a $+200\text{ kcal/dia}$.

---

## 📸 7. Evidências do Sistema em Funcionamento

### Visão Geral do Painel e Relações no Notion
Capturas de tela do Notion demonstrando as seguintes bases: 

`Página Principal`
<img width="1886" height="836" alt="img1" src="https://github.com/user-attachments/assets/bc4b0234-7f22-493c-a970-8be668176978" />

`Objetivo Principal`
<img width="1755" height="531" alt="img2" src="https://github.com/user-attachments/assets/493e63fb-b9f4-4bb6-afc8-e8488d49ab11" />

`Plano de Ação e Rotinas`
<img width="1915" height="805" alt="img3" src="https://github.com/user-attachments/assets/d45fd9fc-c19b-4339-b7d0-70f64f8345d3" />
<img width="1887" height="853" alt="img7" src="https://github.com/user-attachments/assets/eaf599e9-fae1-465a-aa11-458f9d6b3f13" />

`Obstáculos e Alternativas`
<img width="1912" height="857" alt="img4" src="https://github.com/user-attachments/assets/4bff44f3-ae0e-4892-b884-6b69fa22d0cb" />

`Acompanhamento e Revisões`
<img width="1887" height="861" alt="img5" src="https://github.com/user-attachments/assets/9acb219a-6727-412b-9072-b9de57f8b15d" />


### Execução de Habilidade e Vinculação com a Biblioteca
Demonstração da `Habilidade 1` estruturando o objetivo e estabelecendo o vínculo direto com o ciclo de 82 kg.*
<img width="1901" height="842" alt="img6" src="https://github.com/user-attachments/assets/1146b80d-56ce-4d19-b2bc-2479715bcfb6" />
<img width="1897" height="862" alt="img8" src="https://github.com/user-attachments/assets/270cae17-5c2e-46e7-b108-beedb96ffff9" />


---

## 📂 8. Como Replicar este Projeto

1. **Duplique a estrutura no Notion:** Crie as 4 bases de dados (`Objetivo Principal`, `Plano de Ação e Rotinas`, `Obstáculos e Alternativas` e `Biblioteca de Habilidades`) com as propriedades listadas na **Seção 4**.
2. **Configure as Relações:** Conecte todas as bases secundárias ao `Objetivo Principal` e ative a exibição bidirecional.
3. **Cadastre as Habilidades:** Insira os 6 prompts de habilidades na base `Biblioteca de Habilidades`.
4. **Inicie um Novo Ciclo:** Acione a **Habilidade 1** informando sua meta atual, prazo e baseline para gerar todo o ecossistema automaticamente.


---
📌 Links de Referência: 
- [DIO.me](https://web.dio.me/home)
- [Notion](https://www.notion.com/)
- [ChatGPT](https://chatgpt.com/)
- [Gemini](https://gemini.google.com/)

---
## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

<img alt="Static Badge" src="https://img.shields.io/badge/license-MIT-green">
