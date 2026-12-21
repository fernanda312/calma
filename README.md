# CALMA — Spa e sauna

Site pronto a vender na SITIDY. O site fica na raiz deste repositório.

- `index.html` — spa e sauna: hero, 7 benefícios, terapia segura, uso prolongado, sessões com filtros e reservas, primeira vez, contacto e chat
- `admin.html` — painel do comprador: marca, WhatsApp, horário, textos, imagens por ficheiro, sessões, pedidos, clientes e chat
- `assets/` — imagens reais do site (11)
- `api/checkout-stk.js` — pagamento no site por M-Pesa via Zumbo (função de servidor)
- `supabase/migrations/0001_calma.sql` — tabelas de conteúdo, pedidos, clientes, chat e pagamentos

## Pagamento

Definir no servidor (nunca neste repositório): `ZUMBO_API_KEY`, `ZUMBO_MERCHANT_ID`, `ZUMBO_WALLET_MPESA` e `ZUMBO_WEBHOOK_SECRET`. Sem estas variáveis, o pagamento no site mostra que ainda não está ligado.

## Notas

- Até o Supabase estar ligado, o painel guarda edições, pedidos, clientes e chat no aparelho.
- Sessões, preços, contactos e WhatsApp são editáveis no painel.
