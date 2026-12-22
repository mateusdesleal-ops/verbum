LOJA VERBUM - como colocar no ar
================================
1. Publique esta pasta inteira (index.html, admin.html, config.js, img/ e products_seed.json)
   num servidor de sites estáticos: Netlify (arraste a pasta em app.netlify.com/drop),
   Vercel, GitHub Pages ou a hospedagem do seu domínio.
2. Abra  seu-site/admin.html  ->  "Primeiro acesso: criar senha" com criamente3d@gmail.com.
   Confirme o e-mail recebido e volte para entrar.
3. Na aba "Pagamento e frete", cole o token da SuperFrete e o Access Token do Mercado Pago.
   Com os dois salvos, o cliente paga peça + frete juntos e o pedido aparece na aba Pedidos.
4. Na aba Peças, ajuste preços, textos e fotos. O link de pagamento de cada peça só é usado
   enquanto o Mercado Pago não estiver ativado.
Tudo o que a loja usa no Supabase tem o nome "verbum" (tabelas verbum_*, funções verbum-frete, verbum-checkout e verbum-mp-webhook,
pasta de arquivos "verbum") e não mexe nos outros projetos.
