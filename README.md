# Fofoqueiro-paraense

<div align="center">
  <img width="75%" src="=https://github.com/talitalmeida/fofoqueiro-paraense/blob/master/capa_fp.png"/>
</div>

Este trabalho apresenta o desenvolvimento do "Fofoqueiro Paraense", um sistema voltado à simplificação de textos jornalísticos em português brasileiro com adaptação ao estilo linguístico do Pará. Para isso, construiu-se um corpus de 10 notícias extraídas de portais nacionais e regionais, com exemplos de simplificação. Foram implementadas e comparadas duas abordagens: um baseline baseado em regras léxico-sintáticas e simplificações baseadas em Modelos de Linguagem (LLMs). Os resultados evidenciam que o sistema baseado em regras sofre com limitações de concordância e naturalidade, enquanto a abordagem Few-shot (LLM) obtém mais aderência discursiva e cultural, isso demonstra que a simplificação regionalizada exige mais do que a mera substituição lexical por gírias.

### Requisitos e Instalação 🛠️

1. Para este projeto, eu utilizei a IDE Pycharm, mas você pode utilizar qualquer IDE, ou simplesmente copiar os notebooks e testar no Google Colab.
2. Instale a biblioteca oficial do Google Gemini (necessária apenas para a etapa de LLM):
```bash
pip install google-genai
```

### Como executar

1. Baseline Baseado em Regras</br>
Execute cada célula, os resultados são salvos em resultados/saida_regras.json
2. Simplificação com LLM (Zero-Shot vs. Few-Shot)</br>
Configure sua chave da API do Google AI Studio como variável de ambiente
```bash
API_KEY = ""
```
e execute o script, a chave gemini é gratuita e eu deixei assim para ser usada localmente.

