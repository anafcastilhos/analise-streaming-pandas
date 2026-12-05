# Análise de dados de uma plataforma de streaming

Projeto de análise exploratória em Python (pandas e Matplotlib) sobre uma base fictícia de streaming de música e vídeo, com 50 usuários, 28 conteúdos e 1.792 reproduções.

Esta é a segunda versão de uma análise que eu havia tinha feito em SQL puro com a mesma base. Aqui refiz o caminho em pandas.

## Perguntas respondidas
1. Quais gêneros e tipos de conteúdo concentram mais reproduções e mais tempo assistido?
2. Como o consumo evolui ao longo do tempo?
3. Como as avaliações se distribuem entre os gêneros?
4. Como o consumo muda conforme o plano de assinatura?
5. Quem são os usuários mais engajados?

## O que foi feito
- Leitura das tabelas do banco SQLite para DataFrames
- Inspeção e limpeza (nulos, duplicatas, conversão de datas)
- Criação de colunas (mês/ano, dia da semana) e junção de tabelas (`merge`)
- Agregações com `groupby`
- Quatro gráficos com Matplotlib
- Conclusão com recomendações

## Principais resultados
- Música lidera em número de reproduções (754), mas filme e série concentram o tempo assistido: 63,36 minutos por reprodução em filme, contra 2,20 em música.
- O consumo cresceu de 3 reproduções em fev/2024 até 102 em out/2025 e depois estabilizou.
- Ação é o gênero mais assistido, mas tem uma das menores notas médias (2,94).
- Quanto mais alto o plano, maior a média de reproduções por usuário (31,95 no Básico, 41,88 no Premium).

## Arquivos
- `analise_streaming.ipynb`: notebook com a análise completa
- `streaming.db`: banco SQLite com os dados

## Ferramentas
Python, pandas, Matplotlib, Jupyter Notebook, SQLite
