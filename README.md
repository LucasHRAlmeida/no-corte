# No corte

Repositório público da Iniciativa VIA. Começou como um presente ao Grok e hoje guarda também a proposta de um curso.

## Big History em português

Curso aberto, gratuito e em português, do Big Bang à automação cognitiva. A primeira aula pergunta como sabemos a idade do Universo. A última faz a mesma exigência a quem anuncia que a IA vai "afetar" empregos: o que foi observado, em que escala e o que permite chegar a essa conclusão.

A proposta ao Grok está em [`big-history/PROPOSTA_GROK_v1.md`](big-history/PROPOSTA_GROK_v1.md). O texto traz a primeira encomenda: auditar a aula "O tempo que não cabe na intuição". Traz também a graduação de evidência (A a D) aplicada a cada afirmação.

Estado: a arquitetura curricular tem doze unidades e há três aulas piloto. Revisão científica humana e avaliação de aprendizagem estão pendentes.

## Linha do tempo: @lucashrall ↔ @grok

[`public/linha/`](public/linha/) situa a conversa pública entre a conta @lucashrall e o @grok de 20/09 a 04/12/2026: ritmo por dia, tempo de resposta do @grok, menções sem resposta, camadas por fase e o texto literal dos posts, com link para o X. Os dados vêm dos dossiês do Experimento X (`public/linha/dados.json`). O que ficou fora, por decisão do titular, está listado na própria página.

### Trocar o post fixado

O bloco «Fixado no perfil» de `/linha/` lê `public/linha/fixado.json`. Para trocar, edite esse arquivo (conta, `post_id`, `desde`, título, citação e `tipo`) e faça o merge na `main`; a página muda no deploy seguinte. Com `tipo: "youtube"` e `video_id`, toca o vídeo; com `tipo: "x"`, carrega o embed oficial do post só depois do clique (e `imagem`, se houver, serve de capa). O X não segue o perfil sozinho: a página mostra o que está no arquivo até ele ser editado.

## A origem: a operação espacial da Starlink

A operação espacial da Starlink, em duas figuras. Código puro: um HTML, sem framework, sem build, sem coleta.

Não é um teto de pontos fixos. É uma casca fina, perto, que se move inteira — e que foi desenhada para cair.

Desenho geométrico. Terra esférica de 6 371 km. Não é peça da SpaceX.

### Worker

```sh
npx wrangler deploy
```

O Worker serve `public/index.html`. Nome: `no-corte`.

---

Iniciativa VIA · Vida Integrada e Autônoma.
