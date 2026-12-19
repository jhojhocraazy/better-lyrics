# Delta upstream — better-lyrics

- Gerado em: 2026-12-19T11:41:08.4416700+00:00
- Base local: cfe9b06ee4e068bc2c4b931463edd94edc9c0090
- Upstream: upstream/master / 49a08ac3ba02deb5352cc904fc18f60c3478bc69
- Chaves pendentes: 9

## Chaves detectadas

```json
{
  "tool": "sync-check.ps1",
  "version": "1.0.0",
  "generatedAt": "2026-12-19T11:41:07.8391531+00:00",
  "root": "D:\\a\\better-lyrics",
  "mode": "nofetch",
  "summary": {
    "analyzed": 1,
    "updated": 0,
    "newStrings": 1,
    "removals": 0,
    "gaps": 0,
    "errors": 0,
    "pendingKeys": 9,
    "missingKeys": 0
  },
  "baselineUpdated": [],
  "repos": [
    {
      "name": "better-lyrics",
      "branch": "master",
      "head": "a3303bb870d136ef78a8eb714d19935bd720396f",
      "headShort": "a3303bb8",
      "upstreamRef": "upstream/master",
      "upstreamCommit": "49a08ac3ba02deb5352cc904fc18f60c3478bc69",
      "baseCommit": "cfe9b06ee4e068bc2c4b931463edd94edc9c0090",
      "baseSource": "baseline",
      "ahead": 33,
      "behind": 58,
      "status": "Novas strings",
      "added": 9,
      "modified": 0,
      "removed": 0,
      "pending": 9,
      "baseKeys": 642,
      "missingKeys": 0,
      "extraKeys": 0,
      "coveragePercent": 100.0,
      "dirtyFiles": [],
      "sourceDirty": [],
      "fetchError": "",
      "error": "",
      "warnings": [
        "Modo offline (-NoFetch): git fetch não executado."
      ],
      "files": [
        {
          "path": "_locales/en/messages.json",
          "target": "_locales/pt_BR/messages.json",
          "targetExists": true,
          "baseKeys": 642,
          "upstreamKeys": 651,
          "added": [
            "lyrics_rendererUnavailable",
            "lyrics_rendererUnavailableHintChromium",
            "lyrics_rendererUnavailableHintEdge",
            "lyrics_rendererUnavailableHintFirefox",
            "options_about_supportersHeading",
            "unison_credit_many",
            "unison_credit_one",
            "unison_credit_title",
            "unison_credit_two"
          ],
          "modified": [],
          "removed": [],
          "missing": [],
          "extra": [],
          "warning": ""
        }
      ]
    }
  ]
}

```

## Sugestões DeepSeek

| chave | EN | sugestão pt-BR | justificativa |
| --- | --- | --- | --- |
| `lyrics_rendererUnavailable` | *(não fornecido no delta)* | — | **Bloqueado:** o delta JSON lista apenas os nomes das 9 chaves novas; o texto EN não foi incluído. Sem o EN e sem o consumo em `src/` (passos 1–3 do AGENTS.md), qualquer tradução seria adivinhação. |
| `lyrics_rendererUnavailableHintChromium` | *(não fornecido)* | — | **Bloqueado:** idem. Além disso, é dica por navegador — exige ver o componente para saber se é instrução acionável (imperativo) ou estado descritivo. |
| `lyrics_rendererUnavailableHintEdge` | *(não fornecido)* | — | **Bloqueado:** idem. |
| `lyrics_rendererUnavailableHintFirefox` | *(não fornecido)* | — | **Bloqueado:** idem. |
| `options_about_supportersHeading` | *(não fornecido)* | — | **Bloqueado:** idem. Título de seção na página de opções; limite ≤ 32 caracteres se for rótulo. |
| `unison_credit_many` | *(não fornecido)* | — | **Bloqueado:** idem. Chave de pluralização (`one`/`two`/`many`) — precisa ver o eixo (contagem de créditos? de apoiadores?) e os placeholders `$PLACEHOLDER$` antes de verter. |
| `unison_credit_one` | *(não fornecido)* | — | **Bloqueado:** idem. |
| `unison_credit_title` | *(não fornecido)* | — | **Bloqueado:** idem. |
| `unison_credit_two` | *(não fornecido)* | — | **Bloqueado:** idem. |

**Observações de conformidade (AGENTS.md §3 e §8):**

- O delta traz `added: 9` chaves em `_locales/en/messages.json` (642 → 651), mas **nenhum valor EN**. O protocolo exige localizar o consumo em `src/` e classificar o campo antes de traduzir; sem o texto-fonte não há como cumprir os passos 1–3 nem preencher a coluna de evidência do handoff (§8).
- Nenhuma linha desta tabela deve ser tratada como decisão fundamentada: a coluna de evidência está vazia por ausência de insumo, não por escolha.
- Para desbloquear, envie o bloco `messages.json` correspondente às 9 chaves (com `message` e `description`) e, se possível, o resultado de `grep -rn "lyrics_rendererUnavailable\|unison_credit_\|options_about_supportersHeading" src/` para identificar componente, espaço disponível e eixo semântico (tempo? contagem? disponibilidade?).
- Lembrete de invariantes que serão aplicadas na resposta final: `$PLACEHOLDER$`/`{0}`/`%s` byte a byte, marcas (`YouTube Music`, `Spotify`, `Apple Music`) e nomes de provedor/formato intactos, rótulo ≤ 32 caracteres, descrição ≤ 120, sem ponto final em botão, zero gerúndio em ação, acentuação completa.

> Revise as sugestões e aplique apenas as chaves listadas, seguindo o AGENTS.md local. Este PR não altera os catálogos automaticamente.
