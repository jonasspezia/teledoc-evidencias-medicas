# Evidências Médicas Teledoc

Pergunte em português e receba a resposta com a fonte, mesmo quando o estudo está em inglês. Reúne diretrizes de sociedades médicas do mundo todo, o PubMed, a SciELO, os protocolos do SUS, a CID-10 e a conferência de referências. Para médicos, outros profissionais, residentes, pesquisadores e estudantes da saúde.

## O que você pode pedir

- «O que as diretrizes atuais recomendam como meta de pressão arterial? Compare a americana, a europeia e a brasileira.»
- «Ache metanálises desde 2022 sobre SGLT2 na insuficiência cardíaca com fração de ejeção preservada.»
- «Quais são os critérios do SUS para omalizumabe na asma grave? Cite a página.»
- «Qual é o CID-10 de asma não especificada?»
- «Confira se estas referências existem e devolva a lista em ABNT.»
- «Faça um caso clínico de dor torácica por etapas e espere a minha hipótese.»

## O que vem no pacote

| Habilidade | Para quê |
|---|---|
| `comparar-diretrizes` | Ver o que recomendam as entidades internacionais, as brasileiras e o SUS |
| `revisar-literatura` | Tabela de estudos com PMID, limitações e a estratégia de busca |
| `consultar-protocolo-sus` | Achar o que o documento do Ministério da Saúde diz, com ano, página e link |
| `consultar-codigos` | CID-10 e procedimentos do SUS, com o nome oficial |
| `conferir-referencias` | Saber se a referência existe, se o DOI é o certo e se o artigo foi retratado |
| `estudar-com-fontes` | Casos fictícios, questões comentadas e cartões de revisão |

O pacote liga o assistente ao servidor da Teledoc, com quatro ferramentas só de leitura: `search`, `fetch`, `lookup_codes` e `verify_references`. Não pede cadastro.

## Como usar

O passo a passo para cada aplicativo está na [página do conector](https://teledocserver.com/doctorai/mcp).

## Dados

O pacote contém apenas instruções em texto. Quando é usado, envia ao servidor da Teledoc somente o texto da busca ou as referências que o assistente mandar conferir. O servidor consulta o PubMed (National Library of Medicine), a Crossref e cópias dos documentos públicos do Ministério da Saúde e da tabela do DATASUS. Para achar o trecho do SUS, o texto da pergunta passa por um provedor de IA fora do Brasil, contratado pela Teledoc, que declara não guardá-lo de rotina. O servidor não vê a conversa e não guarda as buscas em banco. O servidor registra os acessos recusados ou com erro por até 14 dias, por segurança. Não inclua dado que identifique paciente. [Política de privacidade](https://teledocserver.com/privacidade).

## Limites

As respostas são redigidas por inteligência artificial, podem conter erro e precisam ser conferidas na fonte por um profissional. O pacote não diagnostica, não prescreve e não calcula dose. De artigos e diretrizes, lê o resumo, não o texto completo. A Teledoc não tem vínculo com o Ministério da Saúde, a National Library of Medicine ou a SciELO, nem endosso deles.

## In English

Current medical guidelines from international and Brazilian societies, PubMed and SciELO search, protocols of Brazil's public health system (SUS) with the page and official PDF link, ICD-10 codes, and citation checking (existence, DOI mismatch, retraction) in ABNT and Vancouver styles. Ask in Portuguese or English. Read-only, no account. Not medical advice, and not affiliated with or endorsed by the Brazilian Ministry of Health, the National Library of Medicine, SciELO or medical societies.

## Suporte

[Formulário de contato](https://teledocserver.com/contato?perfil=pessoal&assunto=doctorai) · Desenvolvido pela [Teledoc](https://teledocserver.com) · Licença MIT
