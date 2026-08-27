# Galcid's Lanches — Site + Cardápio Online + Painel Admin

Site completo para a lanchonete **Galcid's Lanches** (Rochedo - MS): página institucional, cardápio digital com carrinho de compras e finalização de pedido pelo WhatsApp, além de um painel administrativo demonstrativo.

## Como abrir

Não precisa instalar nada. Duas opções:

1. **Mais simples:** dê duplo clique em `index.html` para abrir direto no navegador.
2. **Com servidor local** (opcional, útil se for editar e recarregar sempre): rode `node serve.js` na pasta do projeto e acesse `http://localhost:8080`.

Estrutura de arquivos:

```
galcids-lanches/
├── index.html          → site principal (cardápio, carrinho, checkout)
├── admin.html           → painel administrativo
├── css/
│   ├── styles.css        → estilos do site
│   └── admin.css         → estilos do painel admin
├── js/
│   ├── products-data.js  → catálogo padrão de produtos (fallback)
│   ├── settings.js       → configurações (taxa de entrega, horários, WhatsApp, cupons) + acesso a produtos
│   ├── cart.js            → lógica do carrinho
│   ├── menu.js             → cardápio: filtros, busca, favoritos, modal de produto
│   ├── checkout.js          → checkout e geração da mensagem de WhatsApp
│   ├── main.js               → header, carrinho lateral, animações, galeria, avaliações, horário
│   └── admin.js                → painel administrativo (CRUD de produtos, pedidos, cupons, config.)
└── serve.js              → servidor local opcional para desenvolvimento
```

## ⚙️ Configuração importante: número do WhatsApp

O número usado para receber os pedidos fica em `js/settings.js`:

```js
whatsappNumber: '5567999999999',       // troque pelo número real (DDI 55 + DDD + número, só dígitos)
restaurantPhoneDisplay: '(67) 99999-9999', // como o telefone aparece no site
```

Você também pode alterar esse número **pelo próprio Painel Administrativo** (`admin.html` → Configurações), sem mexer no código — a mudança é salva no navegador e passa a valer no site.

## 🖼️ Imagens

As fotos usadas no cardápio, hero e galeria são **imagens de banco de imagens livre (Unsplash)**, usadas apenas como placeholder para o layout ficar completo. Troque pelas fotos reais dos produtos assim que possível:

- Edite a URL de cada imagem em `js/products-data.js` (objeto `IMG` ou campo `image` de cada produto), ou
- Use o Painel Administrativo → Produtos → editar produto → campo "URL da imagem".

## 🛒 Como funciona o pedido

1. Cliente navega pelo cardápio, filtra por categoria ou busca, adiciona itens ao carrinho (com quantidade e observações).
2. Abre o carrinho lateral, pode aplicar cupom (`GALCID10` ou `BEMVINDO5` por padrão) e clica em **Finalizar Pedido**.
3. Preenche dados pessoais, endereço (se for delivery) e forma de pagamento.
4. Ao confirmar, o site monta automaticamente uma mensagem formatada com todos os dados do pedido e **abre o WhatsApp** (`wa.me`) com o número configurado, pronta para envio.

## 🔑 Painel Administrativo (`admin.html`)

Painel **demonstrativo front-end**: não tem login/autenticação e todos os dados ficam salvos no `localStorage` do navegador (ou seja, local a cada navegador/computador — não sincroniza entre dispositivos). Permite:

- **Dashboard:** pedidos do dia, faturamento, ticket médio, clientes únicos, produtos mais vendidos.
- **Produtos:** adicionar, editar, excluir, ocultar/exibir, alterar preço, imagem e badge (Mais vendido / Promoção / Novo). As mudanças aparecem instantaneamente no cardápio do site.
- **Pedidos:** lista os pedidos feitos pelo checkout do site e permite mudar o status (Novo, Em preparo, Saiu para entrega, Entregue, Cancelado). Há um botão para gerar pedidos de exemplo e visualizar o dashboard populado.
- **Promoções:** criar/excluir cupons de desconto usados no carrinho.
- **Configurações:** taxa de entrega, valor mínimo para frete grátis, número de WhatsApp, telefone exibido e horário de funcionamento (usado no card "Aberto agora / Fechado").

> Para uso real em produção com múltiplos atendentes, esse painel precisaria de um backend com banco de dados e autenticação — hoje ele serve como demonstração funcional da experiência de gestão.

## 💳 QR Code Pix no checkout

Quando o cliente escolhe **Pix** como forma de pagamento, o site gera na hora (sem backend) um QR Code Pix "copia e cola" (padrão BR Code / EMV) a partir da **chave Pix** configurada em `js/settings.js` (`pixKey`) ou no Painel Admin → Configurações. O QR já vem com o valor total do pedido preenchido, e há um botão para copiar o código manualmente.

> Importante: troque `pixKey` pela chave Pix real da lanchonete antes de publicar (hoje está com um número de telefone de exemplo). Como é um site estático, não há confirmação automática de pagamento — o cliente paga escaneando o QR e o pedido (recibo) é enviado normalmente para o WhatsApp da loja pelo checkout, para conferência manual.

## ⚡ Performance

Para evitar travamentos: a busca do cardápio usa debounce (não recalcula a cada tecla), o efeito do cabeçalho ao rolar usa `requestAnimationFrame`, o mapa do Google só carrega quando o cliente toca em "Ver localização" (em vez de carregar automaticamente), os efeitos de desfoque (`blur`) foram reduzidos, e o site respeita a preferência do sistema por "movimento reduzido" (`prefers-reduced-motion`).

## 🌐 Publicando o site (hospedagem)

Como é um site 100% estático (HTML/CSS/JS puro, sem backend), pode ser hospedado gratuitamente em:

- **Netlify** ou **Vercel** (arraste a pasta do projeto)
- **GitHub Pages**
- Qualquer hospedagem compartilhada tradicional (é só subir os arquivos)

## Observações técnicas

- Sem frameworks/dependências externas — HTML5, CSS3 e JavaScript puro (vanilla).
- Fontes (Google Fonts) e ícones (Font Awesome) carregados via CDN — é necessário conexão com a internet para exibi-los corretamente, assim como as imagens do Unsplash.
- Carrinho, favoritos, configurações e produtos editados ficam salvos em `localStorage`.
