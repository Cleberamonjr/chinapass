# ChinaPASS — site

Landing page multilíngue (PT · EN · ES · FR · DE) da ChinaPASS: acompanhamento comercial presencial na China com Sandro Oliver, planos de 7/10/15 dias, calendário de feiras 2027 e briefing que vai direto para o WhatsApp.

Site estático, sem build. Publicado como Cloudflare Worker com static assets (`wrangler.jsonc`).

## Estrutura

```
public/
  index.html            página inteira (HTML + CSS + JS)
  assets/i18n.js        dicionário de traduções (chave = texto em inglês)
  assets/hero.webp      imagem do topo (desktop) · hero-900.webp (celular)
  assets/chinapass-logo.webp
  assets/og-image.jpg   imagem de compartilhamento (WhatsApp, LinkedIn)
  assets/favicon.png · apple-touch-icon.png
wrangler.jsonc          configuração do Cloudflare
```

## Como editar

1. Edite os arquivos em `public/` (pelo GitHub mesmo: abra o arquivo → lápis → Commit).
2. Cada commit na branch `main` publica automaticamente no Cloudflare (Workers Builds).
3. Commits em outras branches geram uma prévia sem afetar o site no ar.

### Textos e traduções

O HTML está em inglês, e `assets/i18n.js` traduz trecho por trecho usando o texto em inglês como chave.
Se mudar um texto em inglês no `index.html`, atualize a mesma chave em `i18n.js` (bloco `PATCH`, no fim do arquivo) para PT/ES/FR/DE. Caso contrário, aquele trecho aparece em inglês nos outros idiomas.

Idioma inicial: escolha salva do visitante → idioma do navegador → português.

### Calendário de feiras

No fim do `index.html`, array `events`:

```
[mêsInício(0-11), diaInício, mêsFim, diaFim, 'Nome', 'Cidade', 'Foco EN', 'Foco PT', 1 = feira de joias]
```

O calendário ordena por data, formata o mês em cada idioma e destaca as feiras de joias em dourado.

### Planos e preços

Seção `id="plans"` no `index.html` (US$ 350/dia, 1 ou 2 pessoas). Os links de WhatsApp dos planos são gerados por `planPrices` / `planMessages` no script principal. Se mudar o preço, altere nos dois lugares.

## Contato configurado

Sandro Oliver · WhatsApp +86 198 6316 0140 · WeChat `sandro_oliver` (objeto `SITE_CONFIG` no script).

## Observações

- As datas das feiras precisam ser reconfirmadas com cada organizador antes de vender viagens.
- Não há backend: o formulário monta um briefing e envia pelo WhatsApp (ou baixa um .txt).
