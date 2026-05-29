# A Voz do Consumidor Digital

## Análise de Sentimento como Ferramenta Estratégica para a Gestão de Marca no Setor Aéreo

Repositório contendo o código-fonte e os procedimentos de análise de dados do Trabalho de Conclusão de Curso do Programa de Pós-Graduação em Gestão e Ciência de Dados do Instituto de Computação da Universidade Federal de Mato Grosso (UFMT).

### Objetivo
Este projeto aplica técnicas de Processamento de Linguagem Natural (PLN) para analisar a percepção de consumidores sobre companhias aéreas norte-americanas na plataforma Twitter, demonstrando a viabilidade da conversão de dados textuais não estruturados em inteligência estratégica de mercado.

### Fonte de Dados
O estudo utiliza o *dataset* público [Twitter US Airline Sentiment](https://www.kaggle.com/datasets/crowdflower/twitter-airline-sentiment), composto por 14.640 *tweets* coletados em fevereiro de 2015. A base possui rotulagem prévia manual de sentimento (positivo, negativo, neutro) e categorias estruturadas de motivos de reclamação.

### Tecnologias e Bibliotecas
* Python 3
* Pandas (Estruturação e manipulação de dados)
* RegEx e NLTK (Pré-processamento textual e filtragem de *stopwords*)
* WordCloud (Análise qualitativa de tópicos textuais)
* Matplotlib e Seaborn (Análise quantitativa e visualização gráfica)

### Estrutura do *Pipeline* de Análise
O *script* disponibilizado implementa as seguintes etapas metodológicas:
1. **Análise Exploratória de Dados (AED):** Quantificação de volume e distribuição da polaridade de sentimentos.
2. **Pré-processamento Textual:** Limpeza sistemática de ruídos (remoção de URLs, menções, pontuações e dígitos numéricos) preservando o conteúdo lexical autêntico.
3. **Análise Qualitativa:** Extração de temas e identificação de gargalos operacionais e diferenciais humanos por meio de nuvens de palavras.
4. **Análise Quantitativa Estratégica:** Tabulação cruzada (*crosstab*) de companhias aéreas *versus* motivos específicos de reclamação.

### Como Executar
1. Clone este repositório ou realize o *download* do código-fonte.
2. O *script* foi otimizado para execução no ambiente [Google Colaboratory](https://colab.research.google.com/).
3. Realize o *upload* do arquivo `Tweets.csv` (disponível no *link* do Kaggle supracitado) para o diretório de execução do Colab.
4. Execute as células do código de forma sequencial.

### Autor
Carlos Henrique Aguiar Gontijo

### Licença
Este projeto encontra-se disponibilizado sob a Licença MIT.
