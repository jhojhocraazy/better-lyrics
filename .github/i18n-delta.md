# Delta upstream — better-lyrics

- Gerado em: 2026-12-05T15:22:50.8966365+00:00
- Base local: cfe9b06ee4e068bc2c4b931463edd94edc9c0090
- Upstream: upstream/master / c7546ba0ad634b9b75fec605609331190f8f797c
- Chaves pendentes: 8

## Chaves detectadas

```json
{
  "tool": "sync-check.ps1",
  "version": "1.0.0",
  "generatedAt": "2026-12-05T15:22:50.3010705+00:00",
  "root": "D:\\a\\better-lyrics",
  "mode": "nofetch",
  "summary": {
    "analyzed": 1,
    "updated": 0,
    "newStrings": 1,
    "removals": 0,
    "gaps": 0,
    "errors": 0,
    "pendingKeys": 8,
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
      "upstreamCommit": "c7546ba0ad634b9b75fec605609331190f8f797c",
      "baseCommit": "cfe9b06ee4e068bc2c4b931463edd94edc9c0090",
      "baseSource": "baseline",
      "ahead": 33,
      "behind": 41,
      "status": "Novas strings",
      "added": 8,
      "modified": 0,
      "removed": 0,
      "pending": 8,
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
          "upstreamKeys": 650,
          "added": [
            "lyrics_rendererUnavailable",
            "lyrics_rendererUnavailableHintChromium",
            "lyrics_rendererUnavailableHintEdge",
            "lyrics_rendererUnavailableHintFirefox",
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

Preciso do conteúdo das 8 chaves em `_locales/en/messages.json` (mensagem e `description`, se houver) para traduzir com base no texto-fonte. O delta JSON lista apenas os nomes das chaves, não os valores. Sem o EN não há como preencher a coluna "EN" nem inferir o eixo semântico (seção 3, passo 3).

Peço que cole o trecho correspondente do `en/messages.json` com estas chaves:

- `lyrics_rendererUnavailable`
- `lyrics_rendererUnavailableHintChromium`
- `lyrics_rendererUnavailableHintEdge`
- `lyrics_rendererUnavailableHintFirefox`
- `unison_credit_many`
- `unison_credit_one`
- `unison_credit_title`
- `unison_credit_two`

Observações preliminares (sem traduzir ainda, apenas para alinhar o protocolo):

1. **`unison_credit_*`** — o prefixo `unison` sugere um recurso de "letras em uníssono"/sincronizadas entre usuários ou provedores. Antes de verter, preciso do EN para saber se é rótulo de seção, contagem (`one`/`two`/`many` indica pluralização com `$COUNT$` provavelmente) ou nome de provedor. Se for nome de provedor/marca, permanece intacto (seção 4).
2. **`lyrics_rendererUnavailable*`** — provável mensagem de erro com variantes por navegador (Chromium/Edge/Firefox). O eixo aqui é "disponibilidade do renderizador de letras", não "renderizador" isolado. Preciso ver se há `$BROWSER$`/`$URL$`/placeholder e se o texto é instrução acionável (seção 3, passo 2: erro acionável).
3. **Limites** — rótulo ≤ 32, descrição ≤ 120 (seção 5). Vou checar contagem na entrega.
4. **Placeholders** — preservarei `$...$`, `{0}`, `%s` byte a byte.

Assim que enviar o EN, devolvo a tabela no formato da seção 8 com evidência (arquivo:linha do `en` + referência de como YouTube Music/Spotify pt-BR nomeiam o conceito) e alternativa rejeitada.

> Revise as sugestões e aplique apenas as chaves listadas, seguindo o AGENTS.md local. Este PR não altera os catálogos automaticamente.
