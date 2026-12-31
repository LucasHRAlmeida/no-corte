# Errata da linha do tempo

Registro das correções feitas na página `public/linha/` depois da mescla do pedido de incorporação nº 3, em 06/12/2026, a pedido do titular («sobe»). Cada item diz o que estava, o que ficou e a fonte pública. O erro útil é o erro rastreável: nada foi apagado sem registro.

Fonte pública de todos os posts citados: `https://x.com/lucashrall/status/ID` (titular) e `https://x.com/grok/status/ID` (@grok).

## 1. Fontes (`meta.fontes`)

- **Estava:** os campos «onde» e os nomes de duas fontes descreviam pastas e conversas internas, além de nomear quem fez a leitura do perfil.
- **Ficou:** descrição neutra («dossiê do Experimento X, versão de 03/11») e o link público do perfil, https://x.com/lucashrall. O `sha256` do dossiê permanece.
- **Fonte pública:** https://x.com/lucashrall

## 2. Nota do gráfico (linha 184 do `index.html`)

- **Estava:** «a extensão do Experimento X para esse período ainda não chegou».
- **Ficou:** a extensão existe (1.860 registros) e aguarda a decisão do titular. Depois da decisão de 06/12, o texto passou a dizer que ela foi incorporada e que a única lacuna é de 24/10 a 01/11.

## 3. Posts de 04/12 que faltavam

Incluídos, com o texto literal e o horário UTC:

| Post | Horário (UTC) | Texto |
| --- | --- | --- |
| [2128984541868278247](https://x.com/lucashrall/status/2128984541868278247) | 04/12 22:47:24 | `https://t.co/n4dCzP3RHG` e «Música da noite do dia 04 de dezembro 22:47 UTC» |
| [2128988128480264555](https://x.com/lucashrall/status/2128988128480264555) | 04/12 23:01:39 | `https://t.co/kF7bOe8eGU` |

## 4. Reply truncado do @grok

- **Post:** [2128989218483388709](https://x.com/grok/status/2128989218483388709), 04/12 23:05:59 UTC.
- **Estava:** o texto terminava em «(benzeno, formaldeído […] (trecho; o texto segue no X)».
- **Ficou:** o texto integral, com a parte sobre a escala 6x1, vindo do campo de post longo da API do X.

## 5. Desvios do texto literal em 04/12

| Post | Estava | Ficou |
| --- | --- | --- |
| [2128981812345008252](https://x.com/lucashrall/status/2128981812345008252) | quebras de linha trocadas por espaço; «CDB, THC» e «Isso» com um espaço só; sem o link do fim | quebras de linha, os dois espaços depois de «CDB,» e de «causais?», e o link `https://t.co/F1XVar30PR` (cita o post da Reuters) |
| [2128983963616129045](https://x.com/lucashrall/status/2128983963616129045) | terminava em «também?!» | termina em «também?! 🥸» (o emoji tinha sido omitido) |
| [2128988125141889314](https://x.com/lucashrall/status/2128988125141889314) | «@grok , aqui» e sem o link da foto | «@grok, aqui» e o link `https://t.co/LrmOYrWK2z` (foto) |
| [2128989103245144355](https://x.com/lucashrall/status/2128989103245144355) | «Nem às perguntas anteriores a esta @grok ? ...», sem o @ inicial | «@grok Nem às perguntas anteriores a esta @grok? ...» |
| [2128995863859261520](https://x.com/lucashrall/status/2128995863859261520) | um só «@grok» no começo | «@grok @grok existe esta narrativa...» |
| [2128988215818195000](https://x.com/grok/status/2128988215818195000) e [2128989218483388709](https://x.com/grok/status/2128989218483388709) | sem o prefixo «@lucashrall » | com o prefixo, como no X |

## 6. Indicadores

- **Estava:** os cartões somavam, ao total de itens da página, contagens diárias do perfil lidas em 04/12 (29/11 a 04/12), sem declarar a base.
- **Ficou:** uma nota abaixo dos cartões declara que os indicadores se apoiam só nos itens transcritos na página, com o número calculado a partir do `dados.json` (2.318 itens, depois da incorporação da extensão; eram 466 na versão mesclada e 468 antes dela, com os dois posts incluídos).
- **Contagens do perfil substituídas:** as contagens diárias do perfil (titular: 25, 79, 92, 100, 0 e 9 posts; @grok: 11, 19, 19, 29, 0 e 2, de 29/11 a 04/12) divergiam das da API do X. Com os itens da extensão, o dia por dia passa a ser: titular 71, 92, 96, 110, 0 e 9; @grok 42, 61, 51, 66, 0 e 2.

## 7. Incorporação da extensão (02/11 a 04/12)

- **Decisão:** do titular, em 06/12/2026.
- **Entraram:** 1.850 itens novos (fonte `ext-1204`). Dos 1.860 registros da extensão, 10 já estavam na página e não foram duplicados.
- **Reposts:** os 9 reposts do titular entram sem texto, porque o texto copiado de reposts está em `meta.fora`.
- **Texto:** literal, como vem da API do X. Nos posts longos, vale o campo de post longo; o prefixo de resposta («@fulano ») é mantido. Os caracteres `&`, `<` e `>`, que a API devolve como entidades, voltam ao símbolo original.
- **Menção e resposta:** menção é post do titular com `@grok` no texto. Respondida é a menção que recebeu reply direto do @grok na extensão. A espera é o tempo até esse reply.
- **Fases:** pelas datas UTC. De 02/11 a 28/11, fase EXT; de 29/11 a 04/12, fase DEZ. A fase LAC (lacuna) passa a cobrir só 24/10 a 01/11, dias sem leitura.
- **Não incorporado:** nada da extensão ficou fora, além do texto dos 9 reposts. O que `meta.fora` já excluía continua excluído.

## 8. Incorporação da extensão (04/12 a 12/12), registrada em 12/12/2026

- **Pedido:** despacho do Chefe de gabinete de 12/12/2026, 15:26 BRT; dossiê do Experimento X entregue às 15:40 BRT. A incorporação foi feita pela Forja, só com o que vem do dossiê. Publicar continua dependendo do «sobe» do titular.
- **Recorte:** até 12/12/2026, 14:20 BRT (17:20 UTC). Começa no primeiro item depois de 2128995863859261520 (04/12, 23:32:23 UTC).
- **Fonte:** `ext-1212`, o arquivo JSON do dossiê (`linha-x-lucashrall-2026-12-05_a_2026-12-12.json`), `sha256` `6a1e43854b8de2a3892d11d5eef47146e5b55e79d0ee754c1b8d9c5d31386234`, lido ao vivo em 12/12/2026, 15:34 BRT.
- **Entraram:** 773 itens novos, de 2.318 para 3.091 na página: 484 do titular, 288 replies do @grok ligados a eles e 1 reply do @grok de 04/12, 23:32:58 UTC ([2128996011037098169](https://x.com/grok/status/2128996011037098169)). Esse último responde ao post [2128995863859261520](https://x.com/lucashrall/status/2128995863859261520), que já estava na página; entra só como reply, com espera de 35 s. O texto integral desse reply foi incorporado depois, da fonte bruta do dossiê (`grok_full.json`, campo de post longo), porque o dossiê não o trazia. Depois, o post 2128995863859261520 passou a aparecer como respondido («respondida», espera de 35 s) pelo reply do @grok 2128996011037098169.
- **Reposts:** 1 repost do titular, sem texto, como na seção 7.
- **Texto:** literal do campo de texto do dossiê, com o link `t.co` mantido. O campo com os links expandidos não foi usado. Nenhum post do titular veio com o campo de post longo; nas respostas do @grok, o texto já vem integral.
- **Menção e resposta:** os mesmos critérios da seção 7. Os itens do titular que não mencionam `@grok` não levam `mencao` nem `respondida`.
- **Fases:** o dossiê traz `fase` nula, e a fase dos dias novos é decisão do titular. Os itens entram com `"fase":null`.
- **Ordem:** os itens foram ordenados por horário UTC (e, em empate, pelo número do post), porque o dossiê trazia replies do @grok fora da ordem do horário.
- **Incorporação posterior, em 12/12/2026:** os 13 posts do titular que tinham ficado retidos como pendentes do «sobe» e os 8 replies do @grok ligados a eles entraram na linha, por ordem do titular de 12/12/2026, 17:15 BRT: «o post no X nasceu publico. ele DEVE ser integral, ou seria a própria antítese do que propõe». Com isso, a linha fica integral no recorte. O texto do titular entra como veio, sem censura. O texto dos 8 replies do @grok vem do próprio dossiê (lista de replies dentro desses 13 itens), porque a tabela de replies do @grok traz só os identificadores. Esses 8 replies não estavam na lista de itens do dossiê.
- **Não alterado:** as 7 exclusões de `meta.fora` continuam valendo e não foram alteradas.
- **Página:** só as datas fixas que marcam o fim da série (descrição, cabeçalho, rótulo do gráfico e o fim do gráfico por dia) passaram a 12/12. O cartão «Agora» e o texto corrido continuam como estavam.

## 9. Incorporação da extensão (12/12 a 14/12), preparada em 14/12/2026

- **Pedido:** do titular, em 14/12/2026, à noite. Publicada em 15/12/2026, com o «sobe» do titular.
- **Recorte:** do primeiro post depois de 2131801483687379144 (12/12, 17:20:55 UTC) até 2132611493405380938 (14/12, 22:59:36 UTC).
- **Fonte:** `ext-1412`, leitura ao vivo da busca do X em 14/12/2026, entre 23:34 e 23:39 BRT. Esta leitura foi feita na tela, não pela API.
- **Entraram:** 190 itens novos, de 3.091 para 3.281 na página: 110 do titular e 80 replies do @grok. Nenhum item anterior foi alterado.
- **Conferência:** no trecho que já estava publicado (12/12, 03:25 a 17:20 UTC), a mesma leitura encontrou os mesmos 25 posts do titular e 20 replies do @grok.
- **Texto:** literal, como aparece no X. O X esconde na tela o prefixo automático das respostas («@fulano »); por isso ele não está no texto destes itens, e o destinatário fica no campo `kind`. Links de foto do fim do post também não aparecem na tela e não constam. O texto de posts citados não entra.
- **Sem texto:** 5 posts do titular só têm imagem ou cartão; entram sem texto, com o link, e não contam como menção.
- **Horário:** calculado a partir do número do post. O mesmo cálculo reproduz o horário dos 3.091 itens anteriores, com diferença de no máximo 1 segundo.
- **Menção e resposta:** 97 menções, 80 respondidas. Conta como menção o post que traz `@grok` no texto ou que responde a ele. A ligação entre reply e post foi feita pelo horário (o post mais próximo antes do reply, com ao menos 10 segundos); 7 foram abertas e conferidas na própria conversa, entre elas os casos em que o horário sozinho não decidia.
- **Impressões:** não foram lidas.
- **Reposts:** 1 repost do titular (post 2132083123026530507, de @Pontifex_pt) não entrou, porque o horário do repost não aparece.
- **Página:** a seção «Agora» passou a se chamar «Até aqui», porque a página não acompanha o X ao vivo. Ela mostra o último trecho lido, calculado a partir do `dados.json`, e a data da última leitura. Os posts de 04/12 continuam na linha. As datas do fim da série também passam a vir dos dados. O rodapé ganhou as três camadas e o link para esta errata. No fim de «Até aqui», um link leva ao perfil no X, para os posts depois da última leitura.


## 30/12/2026 — extensão capturada de 15 a 30/12

- **Pedido:** do titular, em 30/12/2026: atualizar a linha com o dossiê de 15 a 30/12, inserir a página `/parsimony` como link e atualizar a contagem de dias. Sem merge nem deploy sem o «sobe» do titular.
- **Contagem:** 101 dias decorridos de 20/09 a 30/12/2026 (102 contando os dois extremos).
- **Parsimony:** link para https://experimentox.iniciativa-via.com/parsimony/ no cabeçalho da linha e na seção capturada.
- **O que entrou:** camada `public/linha/ext-3012.json`, renderizada na seção «Capturados de 15 a 30/12/2026», com os itens extraíveis do dossiê (SHA-256 `15ab3983c18aacab7b35b542b40cd27ea9ff38b8a9bf1cb510c7ceda7c3659d7`), numerados de #8 a #122: 115 itens, 72 do titular e 43 do @grok.
- **Divergência declarada:** o dossiê declara 122 itens (76 do titular e 46 do @grok), mas a numeração do PDF recebido começa em #8. Os itens #1 a #7 não constam do arquivo e não foram inventados nem completados por memória.
- **Por que não em `dados.json.itens`:** a captura só expôs autor, dia e texto, sem hora, ID ou métricas. O esquema de `dados.json` exige `id` e `ts` por item e alimenta latência, menções e links para o X; fabricar esses campos falsificaria a linha. A camada capturada preserva o verbatim datado por dia até uma coleta com ID/hora permitir a incorporação plena.
- **Lacunas:** sem captura em 17, 28 e 29/12/2026; cada dia é a primeira tela da busca, não o dia inteiro; itens com «Show more» truncados; mídia não transcrita; ordem intra-dia aproximada. Nada anterior foi alterado.

## 30/12/2026 — correção de leitura, números e datas

- **Estava:** o cabeçalho contava 101 dias até 30/12, mas «Última leitura» dizia 14/12, o último trecho era o de 14/12, os números-chave paravam em 85 dias e 3.281 itens, o ritmo terminava em 14/12 e o cartão social dizia 85 dias.
- **Ficou:** última leitura capturada em 30/12/2026, separada da última leitura completa com hora e ID (14/12, 23:38 BRT); último dia capturado exibido em «Até aqui»; números-chave somando as duas camadas — 101 dias, 2.201 posts do titular, 1.195 respostas do @grok, 3.396 itens, 3.357 com texto; tempo de resposta e menções sem resposta declarados na base até 14/12, por falta de hora/ID nos capturados; ritmo estendido a 30/12 com 17, 28 e 29/12 como sem captura; contagem da linha declarada como itens com link até 14/12.
- **Não inventado:** hora, ID, link, latência ou menção dos capturados. As lacunas da extensão seguem declaradas.

## 31/12/2026 — IDs, horas e links recuperados dos capturados

- **Pedido:** do titular, em 31/12/2026: completar a extensão 15–30/12 com os registros buscados no X, no modelo existente.
- **O que entrou:** coleta manual no X, dia a dia (`from:lucashrall grok`), casada por dia e trecho com os itens da camada `ext-3012`. 51 dos 72 itens do titular ganharam `id`, `ts` (hora derivada do snowflake ID) e link direto para o post; a seção «Capturados» e o «Até aqui» exibem hora e link onde recuperados.
- **Lacunas que seguem:** 64 itens sem ID/hora/link (21 do titular sem casamento confiante e os 43 do @grok, cujos IDs não foram coletados); sem captura em 17, 28 e 29/12; itens #1 a #7 ausentes do PDF; busca manual pode omitir itens. Nada foi inventado.
