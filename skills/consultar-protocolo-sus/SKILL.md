---
name: consultar-protocolo-sus
description: Responde o que o SUS ou o Ministério da Saúde recomenda, exige ou oferece, com ano, página e link do documento oficial. Use quando a pessoa citar SUS, PCDT, protocolo ou diretriz brasileira, critério de inclusão, medicamento do componente especializado, calendário de vacinação, pré-natal, dengue, tuberculose, HIV ou outro tema com documento do Ministério da Saúde.
---

# Consultar protocolo do SUS

1. Chame `search` com `source: "sus"` e a pergunta inteira da pessoa. Se ela citou um medicamento e uma doença, mantenha os dois.
2. Escolha o trecho do documento que trata exatamente da condição perguntada. Título parecido não basta: asma e asma grave em criança, por exemplo, podem ter regras distintas.
3. Chame `fetch` na página escolhida. Se a lista de critérios continuar, leia também a página seguinte: troque o número no fim do identificador (`sus:asma:12` vira `sus:asma:13`).
4. Responda nesta ordem:
   - a resposta direta, em uma ou duas frases;
   - os critérios ou passos, em lista, com as palavras e os números do documento;
   - a fonte: título, portaria se houver, ano, página e link.
5. Separe o que está no documento do que é conhecimento geral. Se o documento não tratar do assunto, diga isso e ofereça procurar artigos.

## Cuidados

- Informe o ano. Documento com mais de cinco anos pede o aviso de que pode existir atualização.
- Dose, idade e critério de exclusão só entram se estiverem na página lida.
- Se dois documentos divergirem, mostre os dois com as datas.
- A resposta informa o que o documento diz; a conduta para um paciente é decisão do profissional.
- Não envie nome, número de prontuário nem outro dado que identifique paciente.
