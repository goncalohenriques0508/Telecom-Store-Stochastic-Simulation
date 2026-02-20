# 📊 Simulação de uma Loja de Telecomunicações  
### Modelação Estocástica com Eventos Discretos

Projeto desenvolvido no âmbito da unidade curricular **Modelação Estocástica (2025/2026)**, com o objetivo de simular o processo de atendimento numa loja de telecomunicações e avaliar o impacto de diferentes configurações operacionais na eficiência do sistema, tendo sido classificado em **17 valores**.

A simulação foi implementada em **R**, utilizando o pacote `simmer`, e envolveu a análise comparativa de múltiplos cenários com base em métricas de desempenho.

---

## 🎯 Objetivo

Avaliar como diferentes configurações de:

- Estrutura de filas
- Regras de prioridade
- Mecanismos de preempção
- Número e especialização de colaboradores

influenciam:

- Tempo médio de espera
- Taxa de desistência
- Tempo médio de serviço
- Ocupação dos recursos

---

## 🏪 Contexto do Problema

Simulação de uma loja com quatro tipos de clientes:

- 🛒 Compra  
- 📦 Levantamento  
- 📞 Reclamação  
- 📝 Subscrição  

O sistema apresenta:

- Chegadas estocásticas
- Tempos de serviço variáveis
- Limites máximos de espera por tipo de cliente
- Possibilidade de abandono (reneging)

---

## 🧠 Metodologia

- Simulação de eventos discretos
- 100 réplicas por cenário
- Análise estatística comparativa
- Avaliação por tipo de cliente e por período do dia (Manhã, Tarde, Noite)

Ferramenta utilizada:

```
R + pacote simmer
```

---

## 📈 Cenários Simulados

### 🔹 C0 – Fila Única
Todos os clientes aguardam na mesma fila, sem prioridade.

Resultado:
- Elevadas taxas de desistência
- Recursos operam próximos de 100% de ocupação
- Sistema claramente subdimensionado

---

### 🔹 C1 – Filas Separadas
Separação entre:
- Vendas
- Suporte

Levantamentos escolhem fila mais curta.

Resultado:
- Pequena melhoria para levantamentos
- Sistema continua estruturalmente saturado

---

### 🔹 C2 – Prioridade sem Interrupção
Levantamentos têm prioridade, mas sem interromper atendimentos em curso.

Resultado:
- Redução significativa da desistência de levantamentos
- Penalização dos restantes clientes

---

### 🔹 C3 – Prioridade com Preempção
Levantamentos podem interromper atendimentos.

Resultado:
- Desistência de levantamentos quase residual
- Aumento significativo da variabilidade e dos tempos máximos de espera

---

### 🔹 C4 – Triagem Inicial
Introdução de técnico de triagem que:
- Encaminha clientes
- Apoia vendas quando necessário

Resultado:
- Melhor equilíbrio global
- Redução relevante das desistências de subscrições
- Sistema ainda próximo da saturação

---

### 🔹 C5 – Colaborador Polivalente em Horário de Pico
Adição de colaborador extra entre 13h–17h.

Resultado:
- Pequena melhoria operacional
- Impacto limitado na redução global de desistências

---

### 🔹 C6 – Cenário Recomendado
Reforço estratégico da equipa de Vendas e manutenção de prioridades.

Resultado:
- Redução significativa da taxa global de desistência
- Melhor equilíbrio entre eficiência operacional e satisfação do cliente

---

## 📊 Principais Indicadores Avaliados

- Número de chegadas
- Número de atendidos
- Número de desistentes
- Taxa de desistência (%)
- Espera média e máxima
- Tempo médio e máximo de serviço
- Taxa de ocupação e ociosidade por recurso

---

## 📂 Estrutura do Repositório

```
README.md

Relatório_Santos_Turma2.pdf

C0.Rmd
C1.Rmd
C2.Rmd
C3.Rmd
C4_abordagem1.Rmd
C4_abordagem2.Rmd
C5.Rmd
C6_recomendacao.Rmd
```

---

## 🛠 Tecnologias Utilizadas

- R
- Simulação de Eventos Discretos
- Pacote `simmer`
- Análise Estatística

---

## 📌 Competências Demonstradas

- Modelação estocástica
- Simulação de sistemas de filas
- Implementação de regras de prioridade e preempção
- Avaliação comparativa de cenários
- Interpretação estatística de resultados
- Formulação de recomendações operacionais baseadas em dados

---

## 💡 Conclusão

A análise demonstra que pequenas alterações estruturais (como prioridade ou separação de filas) não são suficientes para resolver problemas de saturação.  

O reforço estratégico de recursos e a correta alocação de colaboradores revelaram-se fundamentais para reduzir desistências e melhorar o desempenho global do sistema.

O projeto evidencia a aplicação prática de modelação estocástica à otimização de sistemas de atendimento reais.
