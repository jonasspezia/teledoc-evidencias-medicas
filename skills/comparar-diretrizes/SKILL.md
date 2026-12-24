---
name: comparar-diretrizes
description: Encontra e compara diretrizes médicas atuais de sociedades internacionais e brasileiras e o protocolo do SUS, com resposta em português. Use quando a pessoa perguntar o que se recomenda para uma condição, qual é a conduta de primeira linha, meta, rastreamento ou critério diagnóstico, citar diretriz, guideline, consenso, AHA, ACC, ESC, ADA, IDSA, GINA, GOLD, OMS, SBC, SBD ou outra sociedade.
---

# Comparar diretrizes

1. Busque em três passagens, com um ou dois termos do tema:
   - internacionais: `search` com `study_type: "diretriz"`;
   - brasileiras: a mesma busca com `brazil_only: true`;
   - SUS: `source: "sus"` com a pergunta inteira.
2. Escolha a edição mais recente de cada entidade. Descarte comentário, resumo de terceiros e estudo sobre adesão à diretriz.
3. Leia com `fetch` cada documento que entrar na resposta.
4. Responda em português, nesta ordem:
   - a recomendação em comum, em até três frases;
   - tabela: entidade, ano, recomendação, PMID ou página, link;
   - onde divergem e o motivo provável, se a fonte disser;
   - o que o SUS oferece, quando houver documento.

## Cuidados

- O resumo de uma diretriz raramente traz todas as recomendações. Se o ponto perguntado não estiver no texto lido, diga isso e dê o link do texto completo. Não complete de memória sem avisar.
- Diferencie recomendação de entidade, resultado de estudo e regra de acesso do SUS.
- Informe o ano de cada documento. Se a brasileira for anterior à internacional, diga.
- Guidelines de GINA, GOLD e ADA às vezes saem só no site da entidade: se não aparecerem na busca, avise e indique o site.
- A escolha para um paciente é do profissional.
