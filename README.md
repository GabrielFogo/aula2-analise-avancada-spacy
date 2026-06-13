# Aula 2 — Análise Avançada de Texto com spaCy

Aprofundamento na análise sintática e semântica de documentos, explorando o pipeline
completo do spaCy e modelos maiores com vetores de palavras.

## Tópicos abordados
- Pipeline de processamento do spaCy (tok2vec, morphologizer, parser, lemmatizer, attribute_ruler, ner)
- Análise completa de sentenças
- Extração e contagem de entidades por tipo
- Cálculo de similaridade entre documentos inteiros
- Word embeddings com o modelo maior `pt_core_news_lg`
- Aplicações práticas em documentos jurídicos e notícias

## Tecnologias
- spaCy (modelos `pt_core_news_sm` e `pt_core_news_lg`)
- `collections.Counter` para análise de frequência

## Arquivos
- `aula2.ipynb` — notebook da aula

## Como executar
```bash
pip install spacy
python -m spacy download pt_core_news_sm
python -m spacy download pt_core_news_lg
jupyter notebook aula2.ipynb
```
