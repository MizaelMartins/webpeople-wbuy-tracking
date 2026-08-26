# WebPeople — WBuy Tracking (GTM Web + Server)

Template pronto para produção de tracking de e-commerce pra **WBuy**: **GA4, Meta Pixel +
Conversions API, Google Ads, TikTok Ads e Pinterest**, com Web Container e Server-Side
Container do Google Tag Manager, deduplicação por `event_id`, dados de usuário tratados e
uma cascata própria de captura de dado do comprador — construída porque a WBuy não expõe
isso de forma confiável no dataLayer.

Construído por engenharia reversa de um container real de e-commerce WBuy, testado em
produção — não é um container genérico feito do zero.

Licença MIT — use, copie, modifique e redistribua como quiser, inclusive uso comercial.

## Quer isso implementado na sua loja?

Este repositório entrega a arquitetura pronta, mas colocar no ar numa loja real envolve
validar seletores de formulário, contas de anúncio, tokens de API e testes de disparo. A
WBuy tem uma particularidade que pega muita gente: **quando o cliente loga com Google ou
Facebook, o formulário de checkout nunca é preenchido — então a captura tradicional por
input fica vazia**, e o nome/e-mail/telefone que chegam pro Meta e pro Google Ads somem.
Resolver isso direito exige a cascata de captura descrita mais abaixo, não só instalar um
pixel.

Se você é dono de loja WBuy e vem enfrentando:

- **duplicação de compra** no Meta Ads, Google Ads ou GA4 (o mesmo pedido contado 2x);
- **cobertura baixa de telefone/e-mail/nome** no Gerenciador de Eventos da Meta (login social
  sem formulário preenchido);
- falta de **Conversions API** funcionando de verdade, não só o pixel do navegador;
- ROAS que não bate entre o que a plataforma de anúncio reporta e o que a loja realmente
  vendeu;

e prefere não resolver isso sozinho, fala com a gente:

### WebPeople — Mizael Martins

**Site:** [agenciawebpeople.com.br](https://agenciawebpeople.com.br/)
**WhatsApp:** [+55 41 98531-1545](https://wa.me/5541985311545)
**Instagram:** [@eumizaelmartins](https://instagram.com/eumizaelmartins)

> Este template foi montado e é mantido por mim, Mizael Martins, da WebPeople. Se você chegou
> até aqui tentando implementar isso na sua própria loja WBuy e travou em algum ponto — seletor
> que não bate, token que não autentica, evento que não dispara — me chama no WhatsApp acima.
> É basicamente garantido que, se você tem uma loja WBuy rodando ads, algum desses problemas já
> está te custando dinheiro sem você perceber.

## Arquivos

- `gtm-web-wbuy_tracking_v1-26-08-2026.json` — importar num container **Web** do GTM
- `gtm-server-wbuy_tracking_v1-26-08-2026.json` — importar num container **Server** do GTM

## Como importar

GTM → Admin → Import Container → escolher o arquivo → "Existing workspace" ou "New workspace"
→ **Merge** (não "Overwrite", pra não apagar nada que já exista no container de destino).
`accountId`/`containerId` do arquivo são placeholders — o GTM substitui pelos IDs reais do
container de destino automaticamente na importação.

## Placeholders a preencher

Depois de importar, edite as variáveis abaixo (todas do tipo Constante, fáceis de achar
pela busca do GTM) e troque o valor `PLACEHOLDER_*` pelo dado real da sua conta:

| Variável | Onde | O que é |
|---|---|---|
| `id_ga4` | Web + Server | Measurement ID do GA4, formato `G-XXXXXXXXXX` |
| `id_meta` | Web + Server | Pixel ID do Meta |
| `id_meta_access_token` | Server | Access Token da Conversions API (Events Manager → Configurações → Conversions API) |
| `id_tiktok` | Web + Server | Pixel ID do TikTok |
| `id_tiktok_access_token` | Server | Access Token da Events API do TikTok |
| `id_pinterest` | Web + Server | Tag ID do Pinterest |
| `id_pinterest_access_token` | Server | Conversion Access Token da Conversions API do Pinterest |
| `id_google_ads_conversion_id` | Server | `AW-XXXXXXXXX` |
| `id_google_ads_label_purchase` | Server | Label da conversão de compra |
| `id_google_ads_label_begin_checkout` | Server | Label da conversão de remarketing de checkout |
| `id_google_ads_label_view_content` | Server | Label da conversão de remarketing de visualização de produto |
| `id_google_ads_label_add_to_cart` | Server | Label da conversão de remarketing de carrinho |
| `server_transport_url` | Web | URL do seu container Server (Stape, TrackGO ou domínio próprio) |

Além das variáveis, **dois lugares têm o domínio da loja escrito direto no texto** (não dá
pra virar variável nesses dois pontos específicos) — troque `sua-loja.com.br` pelo domínio
real:

1. Tag `Vinculador de conversões` (Web) → campo `linkerDomains`.
2. Tag `[GeoAPI Fallback] Coleta de Geolocalização` (Web) → array `allowedDomains` no início
   do código.

## Arquitetura

**Web**: 43 tags, 23 triggers, 121 variáveis, organizadas em pastas (`Identificação`,
`TikTok`, `Pinterest`).

**Server**: 42 tags, 11 triggers, 76 variáveis, organizadas em pastas (`GA4`, `TikTok Ads`,
`Pinterest`, `Integrações`).

Nomenclatura das tags: `[Plataforma] N | Evento` — número = estágio do funil, igual entre
plataformas quando o evento existe nas duas (ex: `4` é sempre AddPaymentInfo/InitiateCheckout,
o número por si não é fixo por evento, é só ordem dentro da própria plataforma). As tags GA4
do lado Web seguem o padrão `[API] N | evento` porque enviam pro Server via Measurement
Protocol, não direto pro GA4.

| Evento | GA4 | Meta Ads | Google Ads | TikTok Ads | Pinterest |
|:--|:--:|:--:|:--:|:--:|:--:|
| page_view | ✅ | ✅ | ✅ | ✅ | ✅ |
| view_item | ✅ | ✅ | ✅ | ✅ | ✅ |
| add_to_cart | ✅ | ✅ | ✅ | ✅ | ✅ |
| view_cart | ✅ | ✅ | — | — | — |
| begin_checkout | ✅ | ✅ | ✅ | ✅ | — |
| add_shipping_info | ✅ | ✅ | — | — | — |
| add_payment_info | ✅ | ✅ | ✅ | ✅ | — |
| purchase | ✅ | ✅ | ✅ | ✅ | ✅ |
| generate_lead | ✅ | ✅ | — | ✅ | ✅ |

Google Ads e Pinterest não têm evento nativo de `view_cart`/`add_shipping_info` nas contas de
referência usadas pra montar isso — o funil de conversão real das duas plataformas some por
Purchase, o resto é remarketing (Google Ads) ou não tem valor de otimização equivalente
(Pinterest). Se sua conta precisa desses estágios, é só clonar a tag mais próxima do mesmo
padrão de nome.

Pinterest tem também um evento de `WhatsApp` (clique em contato) e TikTok tem `Search` e
`Lead WhatsApp` — conversões de contato direto, fora do funil de compra tradicional, incluídas
porque WBuy costuma ter volume real de venda fechada por WhatsApp.

## Camada de dados (`ecommerce.*`)

Lê direto do `dataLayer.ecommerce` que a WBuy dispara nativamente:
`transaction_id`, `value`, `currency`, `coupon`, `shipping`, `tax`, `payment_type`,
`items[].item_id/item_name/item_category/price/quantity`. As tags de plataforma nunca leem o
dataLayer bruto diretamente — só essa camada, o que facilita adaptar pra outra plataforma no
futuro sem reescrever tudo.

Também é lido o evento nativo `orderPlaced` (não documentado oficialmente pela WBuy, mas
presente no dataLayer real), que carrega `buyer.name`/`buyer.email` estruturados — usado como
mais uma fonte de dado do comprador, sem depender de scraping de DOM.

## Dados do usuário — cascata de 3 camadas

Esta é a parte que resolve o problema real da WBuy: login social sem formulário preenchido.

1. **`user-input-*`** — lê direto do campo do formulário (`document.querySelector`) no momento
   do clique/submit em 6 pontos diferentes do site: modal de cadastro, modal de login, gate de
   e-mail do checkout, etapa de informações do checkout, newsletter do rodapé, e a página "Meus
   Dados" da área logada (`central/dados`) — cobre quem nunca passou pelo checkout digitando
   nada, mas já tem conta.
2. Grava em **cookie primário `lead_<campo>`** (365 dias) assim que qualquer um desses pontos
   captura o dado — sobrevive entre páginas e sessões.
3. **`user-consulta-<campo>`** — o que as tags de fato usam: cookie primeiro; se vazio, cai pra
   página de confirmação do pedido (`js-user-poscompra-*`, que exibe endereço/cidade/estado
   como texto renderizado, funciona independente de como a pessoa logou); se ainda vazio,
   geolocalização por IP só pra cidade/estado/país/CEP (nunca nome/e-mail/telefone).

Tratamento: e-mail lowercase+trim; nome/sobrenome/cidade/estado lowercase + remove acento +
espaço; telefone só dígitos com DDI 55 se faltar. Telefone tem duas variáveis separadas —
uma no formato que a Meta espera (dígitos + país, sem `+`) e outra no formato E.164 do Google
Ads (com `+`) — não são intercambiáveis, os dois formatos são exigidos assim pelas specs
oficiais de cada plataforma.

## Geolocalização (`[GeoAPI Fallback] Coleta de Geolocalização`)

Só dispara se o cookie de cidade ainda não existir — nunca sobrescreve dado real do checkout
ou do formulário. Tenta 4 APIs gratuitas de IP em cascata (ipapi.co → ipinfo.io → ipwho.is →
get.geojs.io), passando pra próxima só se a anterior falhar ou estourar cota, e atrasa 2s a
execução pra não pesar o carregamento inicial da página.

## `event_id` — deduplicação

Cada evento carrega um `event_id` único, o mesmo no Pixel (navegador) e na API server-side —
Meta, TikTok e Pinterest deduplicam automaticamente dentro de uma janela de horas quando os
dois lados mandam o mesmo ID. Além disso, o Purchase tem uma trava própria: a variável
`js-purchase-ja_enviado` consulta o `localStorage` por `transaction_id` antes de disparar
qualquer tag, e um campo `already_sent` viaja até o servidor como backstop — protege mesmo se
a página disparar o evento de compra mais de uma vez (acontece na prática, não é só teórico).

## Pontos de atenção antes de ativar numa loja real

1. **Confira se sua loja já tem apps nativos de conversão ativos** (Ferramentas → Google Ads /
   Marketing → Facebook Pixel, no painel da WBuy — veja [Central de Ajuda: Pixel e Conversions
   API](https://ajuda.wbuy.com.br/marketing/como-instalar-o-pixel-e-configurar-a-api-de-conversoes)
   e [app nativo de Google Ads](https://www.wbuy.com.br/aplicativos/google-ads)). Se estiverem
   ativos ao mesmo tempo que este container, a mesma venda pode ser contada duas vezes por um
   caminho que nenhuma trava de `event_id` enxerga — desative um dos dois lados.
2. Validar os seletores DOM reais dos formulários da sua loja (`user-input-*`) — os seletores
   atuais vêm da loja de referência usada pra montar isso, WBuy costuma manter o mesmo tema
   entre lojas mas pode variar.
3. TikTok e Pinterest não têm cobertura de `view_cart`/`add_shipping_info` nesta versão (ver
   tabela acima) — extensível seguindo o mesmo padrão de nome das tags existentes.
4. O evento `orderPlaced` é lido como fonte extra de dado, não como evento âncora de conversão
   — o `purchase` continua sendo o evento oficial em todas as plataformas.

## Documentação oficial

- [WBuy — Central de Ajuda](https://ajuda.wbuy.com.br/) — guias gerais da plataforma
- [WBuy — Como instalar o Pixel e configurar a API de Conversões](https://ajuda.wbuy.com.br/marketing/como-instalar-o-pixel-e-configurar-a-api-de-conversoes) — o app nativo que pode conflitar com este container se os dois estiverem ativos
- [WBuy — App nativo Google Ads](https://www.wbuy.com.br/aplicativos/google-ads)
- [Meta — Conversions API](https://developers.facebook.com/docs/marketing-api/conversions-api/)
- [Meta — Deduplicação entre Pixel e Conversions API](https://developers.facebook.com/documentation/ads-commerce/conversions-api/deduplicate-pixel-and-server-events)
- [Google Ads — Usar transaction ID pra minimizar conversões duplicadas](https://support.google.com/google-ads/answer/6386790)
- [GA4 — Minimizar eventos-chave duplicados com transaction ID](https://support.google.com/analytics/answer/12313109)
- [TikTok — Sobre deduplicação de eventos](https://ads.tiktok.com/help/article/event-deduplication?lang=en)
- [Pinterest — Rastrear eventos de conversão na API](https://developers.pinterest.com/docs/track-conversions/track-conversions-in-the-api/)

## Como adaptar pra outra plataforma (Nuvemshop, Shopify, WooCommerce, Tray)

Só a camada `ecommerce.*` e a cascata `user-input-*`/`user-consulta-*` mudam — são as únicas
que leem a plataforma de origem diretamente. Todo o resto (tags de GA4/Meta/Google Ads/
TikTok/Pinterest, `event_id`, cookies, geolocalização) não muda. Veja também o
[template equivalente pra Nuvemshop](https://github.com/MizaelMartins/webpeople-nuvemshop-tracking).

## Licença

MIT — veja [LICENSE](LICENSE).
