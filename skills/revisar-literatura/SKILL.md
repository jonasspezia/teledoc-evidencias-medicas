---
name: revisar-literatura
description: Faz uma revisão rápida da literatura mundial no PubMed e na SciELO, responde em português e entrega uma tabela de estudos com PMID ou DOI, limitações e a estratégia de busca. Use quando a pessoa pedir artigos, evidências, revisão de literatura, estado da arte, referências para TCC, artigo ou aula, ou perguntar o que os estudos mostram sobre um tema de saúde.
---

# Revisar a literatura

1. Transforme o pedido em uma pergunta com população, intervenção ou exposição, comparação e desfecho. Se faltar um elemento que muda a busca, escolha o mais provável e diga qual foi.
2. Busque em duas passagens:
   - primeiro revisões sistemáticas e metanálises: `study_type: "revisao-sistematica"` e depois `"metanalise"`;
   - depois ensaios clínicos ou estudos observacionais mais novos do que a melhor revisão, com `since_year`.
   Use de dois a quatro termos por busca. Busque no mundo todo; acrescente `brazil_only: true` ou `source: "scielo"` só quando a pergunta tratar do Brasil.
3. Se vierem poucos resultados, retire um termo por vez. Se vierem muitos fora do tema, acrescente um.
4. Leia com `fetch` o resumo de cada artigo que entrar na resposta. Descarte artigo retratado e diga que o descartou.
5. Entregue:
   - a conclusão em até três frases, com o grau de certeza e o motivo;
   - uma tabela: estudo e ano, tipo, população, resultado principal, limitação, PMID ou DOI;
   - o que os estudos não respondem;
   - a estratégia: termos, filtros, data e a consulta devolvida em `pubmed_query`, para a busca poder ser repetida.

## Cuidados

- Todo número precisa estar no resumo lido. O texto completo não foi lido: diga isso quando a pergunta depender dele.
- Escreva em português e mantenha o título original na referência.
- Não complete a lista com artigo lembrado de memória.
- Esta é uma revisão rápida e não substitui revisão sistemática com dois revisores e outras bases.
