# Desafio 02 — Análise Exploratória do Consumo de Energia na Indústria Siderúrgica

**Aluno:** [Cesar Luis C. S. Junior]

## Sobre o projeto
Análise exploratória completa em Python utilizando a base pública **Steel Industry Energy Consumption** (35.040 registros de medições a cada 15 minutos ao longo de 2018), investigando padrões de consumo elétrico, eficiência energética e diferença de demanda entre dias úteis e finais de semana.

## Perguntas investigadas
1. Em quais horários do dia ocorre o maior consumo médio de energia elétrica?
2. Como o consumo de energia e o fator de potência se comportam em cada regime de carga (`Light_Load`, `Medium_Load` e `Maximum_Load`)?
3. O consumo médio de energia elétrica é significativamente diferente entre dias úteis e finais de semana? *(teste de hipótese)*

## Principais conclusões
- **Horários de pico:** o consumo concentra-se no horário comercial, com picos médios às **9h (58,55 kWh)**, **11h (57,10 kWh)** e **14h (56,16 kWh)**. Na madrugada (2h às 6h), cai para cerca de 4,3 kWh.
- **Fator de potência em carga leve:** embora `Light_Load` tenha o menor consumo médio (8,63 kWh), apresenta o pior fator de potência médio (**69,68%**), indicando maior risco de multas por energia reativa nesse regime.
- **Dias úteis vs. Finais de semana:** dias úteis consomem, em média, **21,89 kWh a mais** por intervalo de 15 minutos (33,62 kWh contra 11,73 kWh nos fins de semana). A diferença é estatisticamente significativa (teste t de Welch e Mann-Whitney U, valor-p < 0,001).

## Arquivos do repositório
- `analise_energia_siderurgica.ipynb`: notebook com a análise completa, comentada e executada
- `dados/Steel_industry_data.csv`: base original, sem alterações
- `requirements.txt`: bibliotecas necessárias para reproduzir a análise

## Como rodar localmente
1. Clone ou baixe este repositório.
2. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
3. Abra o notebook `analise_energia_siderurgica.ipynb` no VS Code ou Jupyter Lab (mantendo a pasta `dados/` no mesmo diretório) e execute **Reiniciar e executar tudo**.