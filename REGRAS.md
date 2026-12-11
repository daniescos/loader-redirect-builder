# Regras — LoaderScreenGenericRedirect

Fonte: `MA-Redirecionamento Logado Para Sites Externos-081026-124847.pdf` (guia geral, mesma pasta) + `MA-Redirecionamento Logado via Campanhas Externas-030826-142938.pdf` (guia específico do fluxo de campanha externa pra Claro Store, mesma pasta). Este arquivo é o resumo em markdown usado como referência pra manter o `index.html` consistente.

## O que é

`LoaderScreenGenericRedirect` é tela invisível do app que:
1. Recebe parâmetros via deep link (query string).
2. Descobre pelo `type` o domínio/URL base de destino.
3. Monta URL final: `URL_base + path + "?" + parâmetros_extras`.
4. Abre em WebView (padrão) ou navegador externo (`external=true`).

Regra não seguida → tela de erro genérica ("Não conseguimos concluir o seu redirecionamento").

## Dois formatos equivalentes

| Formato | Uso | Exemplo |
|---|---|---|
| Deep link nativo | Dentro do app, push | `minhaclaro://LoaderScreenGenericRedirect?type=residencial&path=minhas-assinaturas` |
| Smart link universal | Canais externos (SMS, e-mail, WhatsApp) | `https://app-minhaclaro.clarobrasil.mobi/?deeplink=LoaderScreenGenericRedirect?type=residencial&path=minhas-assinaturas` |

Mesmos parâmetros e regras nos dois — só muda o envelope. No smart link o `?` interno **não** é escapado (não vira `%3F`).

Scheme `minhaclaro://` deve ser sempre minúsculo — diferente do valor de `type` (case-insensitive), o esquema da URI é case-sensitive no app (`Minhaclaro://` com M maiúsculo dá erro). A ferramenta já monta sempre em minúsculo.

## Parâmetros de configuração

| Parâmetro | Tipo | Obrigatório | Padrão | Descrição |
|---|---|---|---|---|
| `type` | string (seção "Valores de type") | **Sim** | — | Domínio/serviço de destino. Case-insensitive. |
| `path` | string | Não | `""` | Concatenado logo após URL base. Não deve começar com `/`. |
| `external` | boolean | Não | `false` | `true` = navegador externo. `false`/omitido = WebView. |
| `tokenAA` | boolean | Não | `true` | Injeta cookie "Token AA". Só com `external=false`. Omitido do link quando fica no valor padrão (`true`) — só aparece explícito se mudado pra `false`. |
| `tokenPing` | boolean | Não | `false` | Injeta cookie "Token Ping". Só com `external=false`. |
| `contractSession` | boolean | Não | `false` | Injeta cookie sessão de contrato. Só com `external=false`. |

Booleanos devem ser literalmente `true`/`false` na query string — qualquer outro valor é ignorado e o padrão aplicado.

## Regra específica de `type=residencial`

Pra redirecionamento logado pro site residencial funcionar, é **obrigatório** incluir na URL:

```
&origin=minhanetapp&tokenPing=true&contractSession=true
```

Na ferramenta (`index.html`), sempre que `type=residencial` e `external=false`, `origin=minhanetapp` é injetado (fixo, não editável) e `tokenPing=true` + `contractSession=false` são forçados (toggles da seção 2 travados). **Divergência consciente do guia:** o PDF manda `contractSession=true`, mas o time confirmou (09/10/2026) que com `tokenPing=true` o `contractSession` deve ser `false` — confirmado de novo pelos devs do app em 11/12/2026. Não precisa (e não deve) mexer manualmente. Ao trocar de `type` ou ligar `external`, os toggles voltam pro padrão (`false`).

**Link residencial com query string (instrução direta dos devs do app, 11/12/2026 — substitui a regra de 22/10 e 29/10/2026):** depois de `type=residencial` **nunca se usa `?`**, tudo é ligado por `&`. A query do link do site vai como parâmetros normais, e `tokenPing`/`contractSession` ficam **por último**. Receita: `type=residencial&path=<página sem barra inicial>` + `&<query do site>` + `&tokenPing=true&contractSession=false`.

Ordem gerada pela ferramenta: `path` → extras (query do site, na ordem original) → `origin=minhanetapp` → presets (`affiliateId`/`utm_*`) → `tokenPing` → `contractSession`. Exemplo — link original `.../mudeseuplano/checkout-exclusivo?additionalId=695&origin=minhanetapp&affiliateId=ebtVS154B` (funcionou no app, logado):

```
minhaclaro://LoaderScreenGenericRedirect?type=residencial&path=mudeseuplano/checkout-exclusivo&additionalId=695&origin=minhanetapp&affiliateId=ebtVS154B&tokenPing=true&contractSession=false
```

**Histórico:** a regra antiga embutia a query no `path` com `?` (`path=...checkout-exclusivo?CA=1&...`), porque o formato "tudo como parâmetro extra" dava erro em 22/10/2026. Com o `?` no `path`, o parâmetro embutido não chegava no site (caso `additionalId=695`, 11/12/2026). Hipótese, não confirmada: o erro de 22/10 vinha da ordem (tokens antes da query), não do formato. O guia dos devs resolve com `&` + tokens no fim, e o truque de repetir o 1º parâmetro no fim também não é necessário.

O campo "colar link de campanha" já monta nesse formato automaticamente.

## Valores válidos de `type`

| `type` | URL base | Precisa login? |
|---|---|---|
| `residencial` | `https://minhaclaroresidencial.claro.com.br/` | Sim — Token Ping |
| `flex` | `https://flex.claro.com.br/` | Sim — Token AA/Flex |
| `minha_claro` | `https://minhaclaro.claro.com.br/` | Sim — token de autenticação |
| `claro_tv_mais` | `https://www.clarotvmais.com.br/` | Sim — Token Ping |
| `claro_store` | URL de marketplace gerada dinamicamente (já vem com `?origin=MINHA_CLARO_MOVEL`). Ao colar link, detectado pelo domínio `promoclarostore.com.br` (e subdomínios, ex: `promo.`) | Sim (login por MSISDN) |
| `planos_celular` | `https://planoscelular.claro.com.br/` | Não |
| `claro_site` | `https://claro.com.br/` | Não — mas hoje só usado pro fluxo de campanha externa (ver seção abaixo); deeplink real sempre sai com `type=claro_store` |

Únicos 7 valores válidos. Qualquer outro (erro de grafia, ou `type` ausente) → tela de erro. Para os que precisam login: sem token no momento do redirect, também cai em erro mesmo com URL correta.

## Parâmetros extras

Qualquer parâmetro fora da lista acima (`type`, `path`, `external`, `tokenAA`, `tokenPing`, `contractSession`) é repassado direto pra URL final sem transformação de nome, só URL-encode do valor. Parâmetros repetidos são passados como estão, sem tratamento de array.

Exemplos: `affiliateId`, `redirect-feature`, `redirect`/`action`, `utm_*`, `q`.

Na UI (`index.html`), os seis mais usados (`affiliateId`, `utm_source`, `utm_medium`, `utm_campaign`, `utm_id`, `utm_term`) aparecem como campos fixos com toggle na seção 3 — liga só o que for preencher. Qualquer outro nome de parâmetro vai em "+ adicionar parâmetro".

Campo "colar link de campanha" (topo da página): cola a URL de campanha original e a ferramenta detecta `type` (pelo domínio), `path` e distribui os parâmetros da query string automaticamente entre os presets acima e "+ adicionar parâmetro" — é só um atalho de preenchimento, os campos continuam 100% editáveis manualmente depois. Não traz `campaign` nem o comportamento da seção 2 (`external`/`tokenAA`/`tokenPing`/`contractSession` não fazem parte da URL original, são comportamento do app) — esses continuam manuais mesmo depois de colar, exceto `tokenPing`/`contractSession` no `residencial` (forçados `true`, ver regra acima).

## Regra de concatenação de `path`

```
URL_final = URL_base_do_type + path + "?" + parâmetros_extras
```

Concatenação literal (string + string), sem inserir `/`. Como toda URL base já termina com `/`:

- ✅ `path=minhas-assinaturas` → `.../minhas-assinaturas`
- ❌ `path=/minhas-assinaturas` → `..//minhas-assinaturas` (barra duplicada)

## Parâmetros injetados automaticamente

Sobrescrevem qualquer valor manual com mesmo nome — não enviar manualmente:

| `type` | Parâmetro injetado |
|---|---|
| `flex` | `token=<token do usuário>` |
| `claro_tv_mais` | `accessTokenId=<token do usuário>` |

## Fluxo específico: campanha externa pra Claro Store

Guia à parte (`MA-Redirecionamento Logado via Campanhas Externas-030826-142938.pdf`) pra links de campanha (SMS, e-mail, WhatsApp, mídia paga) que levam o usuário logado direto pra Claro Store. É o mesmo mecanismo `LoaderScreenGenericRedirect`, só com um uso mais restrito:

- `type` sempre `claro_store` — fixo, não mexe.
- `external` e `tokenAA` usam os defaults padrão (`false` e `true`) — na grande maioria das campanhas não precisa alterar nada além do `campaign`.
- `campaign` — **obrigatório** nesse fluxo. Código da campanha, gerado/validado pela equipe responsável (não é algo que o time de negócio define sozinho). Mecanicamente é um parâmetro extra normal (repassado direto, sem transformação), só que aqui é obrigatório em vez de opcional. Na UI (`index.html`), tem campo dedicado na seção 1, com validação: erro se `type=claro_store` e `campaign` vazio.
- Como é redirecionamento **logado**: o link só funciona se o usuário já estiver autenticado no app no momento em que abre o link. Sem login, cai na tela de erro genérica — mesmo com a URL correta.
- Regra de `path` (sem `/` inicial) se aplica igual ao resto do guia.
- `claro_site` (detectado automaticamente ao colar link `claro.com.br/...` no campo "colar link de campanha") é tratado como o mesmo fluxo: na montagem, `type` sai forçado pra `claro_store`, `external=false` fixo, e `path`/`tokenAA`/`tokenPing`/`contractSession` são ignorados. `campaign` obrigatório igual ao `claro_store`. Presets (`affiliateId`, `utm_*`) e parâmetros extras **saem** no link (mesmo comportamento do `claro_store`, ver acima) — adicionado em 27/11/2026 pra preservar UTMs de campanha; validar em homologação, pois o guia de campanha externa só cita `campaign`.
- `claro_store` colado via link `promoclarostore.com.br/...` (ex: `promo.promoclarostore.com.br/lp_marketing/?campaign=...&utm_*=...`): `type` é detectado sozinho, `campaign` vai pro campo dedicado, `utm_*` pros presets e o `path` (`lp_marketing/`) é descartado (ignorado nesse fluxo). Link gerado: `type=claro_store&external=false&campaign=...&utm_source=...&...`.

Checklist de teste pra link novo: gerar o link com o `campaign` correto → enviar pro próprio dispositivo (app precisa estar instalado e logado) → abrir → confirmar que abre o app e redireciona pra Claro Store na campanha certa.

## Checklist pra criar URL nova

1. Escolher `type` válido.
2. Confirmar se exige login — só usar em contexto autenticado.
3. Definir `path` (sem `/` inicial).
4. Definir `external`.
5. Ajustar `tokenAA`/`tokenPing`/`contractSession` só se padrão não servir.
6. Adicionar parâmetros extras necessários (UTMs, filtros, IDs).
7. Gerar as duas versões (deep link + smart link).
8. Testar em homologação antes de produção/campanha.
