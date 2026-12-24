---
name: conferir-referencias
description: Confere se cada referência bibliográfica existe, aponta DOI de outro artigo, ano ou autor trocado e artigo retratado, e devolve a lista em ABNT ou Vancouver. Use quando a pessoa colar uma lista de referências, desconfiar de citação gerada por IA, pedir formatação em ABNT ou Vancouver, ou for entregar TCC, artigo, projeto ou dissertação na área da saúde.
---

# Conferir referências

1. Separe a lista em uma referência por item, sem mudar o texto da pessoa.
2. Chame `verify_references` com até dez itens por vez. Lista maior vai em lotes, e o total conferido precisa bater com o total recebido.
3. Mostre primeiro o que exige ação, nesta ordem: retratada, DOI de outro artigo, ano ou autor diferente, não localizada. Em cada uma, diga o que está no registro.
4. Depois, entregue a lista completa e numerada no estilo pedido. Sem pedido, pergunte uma vez se é ABNT ou Vancouver; se não houver resposta, use ABNT.
5. Referência não localizada entra na lista como a pessoa escreveu, marcada para conferência manual.

## Cuidados

- «Não localizada» não quer dizer inventada. Livro, tese, site, lei e revista antiga costumam ficar fora do Crossref e do PubMed. Diga onde procurar: catálogo da biblioteca, repositório da universidade ou site do órgão.
- Não troque uma referência não localizada por outra parecida sem a pessoa aceitar.
- Existir não prova que o artigo sustenta a frase em que foi citado. Se a pessoa enviar o texto, leia o resumo com `fetch` e compare.
- A ABNT pede destaque no título do periódico e, em alguns casos, local de publicação: avise que esses pontos seguem o manual da instituição.
