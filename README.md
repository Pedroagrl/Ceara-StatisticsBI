# Sports Analytics – Análise de Performance dos Jogadores do Ceará SC

Este projeto tem como foco a aplicação de **Análise de Dados e Business Intelligence no contexto esportivo**, utilizando dados estatísticos individuais dos jogadores do Ceará Sporting Club ao longo do Campeonato Brasileiro.

O objetivo principal é estruturar um pipeline analítico que permita avaliar a **performance individual**, a **participação em jogo** e a **contribuição ofensiva**, fornecendo insumos quantitativos para a identificação de padrões, gargalos e hipóteses relacionadas ao desempenho coletivo da equipe durante a temporada.

---

## 📌 Contexto Analítico

O rebaixamento do Ceará SC para a Série B motivou a análise dos dados sob a ótica individual dos atletas, buscando compreender, a partir de métricas objetivas, quais aspectos de desempenho podem ter impactado negativamente os resultados esportivos.

O projeto não se propõe a conclusões determinísticas, mas sim à **geração de hipóteses orientadas por dados**, apoiando análises futuras e processos decisórios baseados em evidências.

---

## 🔄 Pipeline de Dados (ETL)

### 1. Coleta
- Extração de dados estatísticos a partir de fontes públicas online  
- Escopo restrito exclusivamente aos jogadores que atuaram pelo Ceará SC no Campeonato Brasileiro  

### 2. Transformação e Limpeza
- Padronização de idioma e nomenclaturas  
- Tratamento de inconsistências, valores ausentes e duplicidades  
- Correção de formatação numérica (pontos, vírgulas e unidades)  
- Normalização de colunas categóricas e métricas numéricas  

**Ferramentas utilizadas:**
- Excel  
- Power Query  

### 3. Modelagem
Estruturação do modelo de dados no Power BI visando:
- Integridade das métricas  
- Redução de redundância  
- Facilidade de expansão analítica  
- Melhor desempenho das visualizações  

<p align="center">
  <img src="assets/img2.png" width="700">
</p>

---

## 📊 Métricas e Variáveis Analisadas

As análises foram desenvolvidas com base nas seguintes variáveis:

### Perfil do Jogador
- Nome  
- Nacionalidade  
- Posição  
- Idade  

### Participação em Jogo
- Jogos disputados  
- Jogos como titular  
- Minutos jogados  
- Minutos por partida (90 min)  

### Produção Ofensiva
- Gols  
- Assistências  
- Gols + Assistências  
- Gols (exceto pênaltis)  
- Gols de pênalti  
- Pênaltis cobrados  

### Disciplina
- Cartões amarelos  
- Cartões vermelhos  

### Métricas Avançadas
- Gols esperados (xG)  
- Assistências esperadas (xA)  
- Conduções progressivas  
- Passes progressivos  
- Recepções progressivas  

<p align="center">
  <img src="assets/img3.png" width="700">
</p>

---

## 📈 Dashboards Desenvolvidos

- **Visão Geral de Performance Individual**  
  Consolidação de métricas de participação, tempo em campo e contribuição ofensiva.

- **Eficiência Ofensiva**  
  Comparação entre produção real (gols e assistências) e métricas esperadas (xG e xA).

- **Progressão de Jogo**  
  Análise da contribuição dos jogadores na construção e avanço das jogadas ofensivas por meio de métricas progressivas.

- **Análise Exploratória Interativa**  
  Filtros por jogador, posição e métricas específicas, permitindo cortes analíticos dinâmicos.

As análises podem ser feitas de forma interativa por jogador, posição e métricas específicas.

---

## 🛠️ Ferramentas Utilizadas

- Excel  
- Power Query  
- Power BI  

---

## 💡 Considerações Finais

Este projeto mostra como dados bem tratados e visualizados podem ajudar a entender melhor o desempenho de um time de futebol. A análise permite levantar hipóteses, identificar possíveis fragilidades e apoiar decisões futuras com base em dados.

A estrutura utilizada pode ser facilmente adaptada para outros clubes, temporadas ou competições.

---


