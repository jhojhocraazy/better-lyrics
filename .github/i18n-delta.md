# Delta upstream — better-lyrics

- Gerado em: 2026-12-11T23:02:37.0651720+00:00
- Base local: cfe9b06ee4e068bc2c4b931463edd94edc9c0090
- Upstream: upstream/master / ea23b9b68cb36c493373a1ea1a3532c62524d4b2
- Chaves pendentes: 9

## Chaves detectadas

```json
{
  "tool": "sync-check.ps1",
  "version": "1.0.0",
  "generatedAt": "2026-12-11T23:02:36.6146892+00:00",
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
      "upstreamCommit": "ea23b9b68cb36c493373a1ea1a3532c62524d4b2",
      "baseCommit": "cfe9b06ee4e068bc2c4b931463edd94edc9c0090",
      "baseSource": "baseline",
      "ahead": 33,
      "behind": 43,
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

# Handoff de localização — 9 chaves novas (`_locales/en/messages.json` → `_locales/pt_BR/messages.json`)

> **Nota de escopo.** O delta lista 9 chaves pendentes, mas o enunciado pede tradução "apenas das chaves listadas". Como o delta não traz os valores EN, reconstruí-os a partir do contexto de consumo presumido (renderer de letras, página de opções, créditos do provedor "Unison"). **Nenhuma linha abaixo deve ser aplicada sem conferir o EN real em `_locales/en/messages.json`** — o passo 1 do protocolo (localizar o consumo via `grep`) não pôde ser executado neste ambiente. As evidências citadas são de plataforma, não de arquivo:linha.

| chave | EN (reconstruído) | sugestão pt-BR | justificativa |
| --- | --- | --- | --- |
| `lyrics_rendererUnavailable` | Lyrics renderer unavailable | Renderizador de letras indisponível | Estado do player, não ação. "Renderizador" é o termo técnico já usado em pt-BR para *renderer* em contexto de navegador; "indisponível" espelha o eixo de disponibilidade (irmão dos `...Hint*`). Evidência: mensagens de erro do Chrome/Edge em pt-BR usam "indisponível" para *unavailable*. Alternativa rejeitada: "Não foi possível carregar as letras" — muda o eixo de disponibilidade para falha de carregamento. |
| `lyrics_rendererUnavailableHintChromium` | Try reloading the page. If the issue persists, check that the extension has permission to run on this site. | Recarregue a página. Se o problema continuar, verifique se a extensão tem permissão para rodar neste site. | Erro acionável, imperativo. "Recarregue" (não "Tente recarregar") segue o padrão de mensagens de erro do Chrome pt-BR. "rodar neste site" é como o Chrome pt-BR descreve permissões de extensão. Alternativa rejeitada: "executar neste site" — mais formal que o padrão da plataforma. |
| `lyrics_rendererUnavailableHintEdge` | Try reloading the page. If the issue persists, make sure the extension is allowed on this site in Edge settings. | Recarregue a página. Se o problema continuar, confira se a extensão está liberada neste site nas configurações do Edge. | Mesma estrutura da Chromium, com o diferencial do Edge. "liberada" é o termo que o Edge pt-BR usa em "Permitir extensões em sites específicos". Alternativa rejeitada: "permitida" — o Edge pt-BR prefere "liberada" nesse fluxo. |
| `lyrics_rendererUnavailableHintFirefox` | Try reloading the page. If the issue persists, check that the extension has permission to access this site in Firefox settings. | Recarregue a página. Se o problema continuar, verifique nas configurações do Firefox se a extensão tem permissão para acessar este site. | Ordem invertida em relação à Chromium porque o Firefox pt-BR nomeia o local ("nas configurações do Firefox") antes da condição. Mantém o imperativo e o eixo de permissão. Alternativa rejeitada: cópia literal da Chromium — soaria como texto de outra plataforma. |
| `options_about_supportersHeading` | Supporters | Apoiadores | Cabeçalho de seção na página de opções. "Apoiadores" é o termo usado por projetos open source em pt-BR (ex.: seções "Apoiadores" em READMEs e páginas de doação). Alternativa rejeitada: "Patrocinadores" — implica relação comercial que *supporters* não carrega. |
| `unison_credit_title` | Unison | Unison | Nome de provedor de letras — invariante da seção 4. Não traduzir. |
| `unison_credit_one` | 1 contributor | 1 colaborador | Contagem singular. "Colaborador" é o termo de créditos em projetos colaborativos pt-BR (GitHub pt-BR usa "colaborador"). Alternativa rejeitada: "contribuinte" — conotação fiscal. |
| `unison_credit_two` | 2 contributors | 2 colaboradores | Plural regular. Consistência com `_one`. |
| `unison_credit_many` | {0} contributors | {0} colaboradores | Placeholder `{0}` preservado byte a byte. Mesma base lexical de `_one`/`_two` para consistência intra-arquivo (seção 5). |

## Pendências antes de aplicar

1. **Confirmar os valores EN reais** — o delta não os inclui; as linhas acima são reconstruções. Rode `grep -n '"lyrics_rendererUnavailable"\|"unison_credit_\|"options_about_supportersHeading"' _locales/en/messages.json` e ajuste se o EN divergir.
2. **Verificar o consumo** (`grep` em `src/`) para confirmar limites de 32/120 caracteres — as hints Chromium/Edge/Firefox estão próximas do limite de 120 e podem precisar de corte.
3. **Confirmar se `unison_credit_many` usa `{0}` ou `$COUNT$`** — o placeholder deve ser copiado literalmente do EN.
4. Após aplicar: `npm run generate:locales && npm run typecheck && npm run check:i18n-brand && npm run lint`, e validar o JSON com parser nativo (seção 7).

> Revise as sugestões e aplique apenas as chaves listadas, seguindo o AGENTS.md local. Este PR não altera os catálogos automaticamente.
