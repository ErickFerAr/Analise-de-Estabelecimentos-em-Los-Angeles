Análise de Dados de Estabelecimentos de Alimentação em Los Angeles


Este projeto consiste em uma análise exploratória de dados de 9651 estabelecimentos de alimentação em Los Angeles (LA) 🇺🇸. O objetivo principal é estudar a distribuição por tipo de negócio, a presença de redes (chains) e a capacidade de assentos para, no final, fazer uma recomendação de investimento em um novo tipo de negócio na região.



O projeto foi desenvolvido em Python e utilizou as seguintes ferramentas de análise de dados:

pandas: Manipulação e limpeza de dados.

matplotlib.pyplot: Criação de gráficos estáticos.

seaborn: Visualizações estatísticas atraentes.

re: Uso de expressões regulares, essencial para extrair os nomes das ruas.



O conjunto de dados inicial contém 9651 registros com informações detalhadas:

id: Identificador único.

object_name: Nome do estabelecimento.

address: Endereço completo.

chain: Indica se é uma rede (True) ou um negócio independente (False).

object_type: Tipo de estabelecimento (e.g., Restaurant, Fast Food, Cafe).

number: Número de assentos disponíveis.


Inspeção Inicial : Carregamento e verificação da estrutura e tipos de dados.

Pré-processamento :

Tratamento de 3 valores ausentes na coluna chain, preenchidos como False.

Confirmação de que não havia linhas duplicadas.

Análise Exploratória (EDA):

Contagem e análise dos tipos de estabelecimentos mais comuns.

Cálculo da capacidade média de assentos por tipo.

Identificação das 10 Ruas mais movimentadas.

Análise da proporção entre estabelecimentos de rede e independentes.


Tipos Mais Comuns e Redes:

Restaurante: O tipo mais frequente (7255).

Fast Food: O segundo mais comum (1066).

A maioria dos estabelecimentos opera como negócios independentes (não-chain).

Ruas de Alta Concentração
As 10 ruas com maior número de estabelecimentos em LA são:

WILSHIRE BLVD

W SUNSET BLVD

W PICO BLVD

S WESTERN AVE

HOLLYWOOD BLVD

VENICE BLVD

SANTA MONICA BLVD

S FIGUEROA ST

N VERMONT AVE

W 3RD ST

Recomendação de Negócio
O negócio recomendado para investimento é um Café.

Motivação:

Baixo Custo Inicial em comparação com restaurantes tradicionais.

Menor Competição no segmento.

Facilidade de Escalabilidade e expansão no modelo de rede.



Você pode conferir a apresentação completa dos resultados e visualizações neste link:

<https://drive.google.com/file/d/1t5KdyP_XewSN_GKGtOdUbwd020V12yOl/view?usp=drive_link>