# README
Integrante : Clara Kimura RA - 2402864
Decisão pelo múltiplas collections

Acredito que com múltiplas collections vamos ter mais informações, seremos mais precisos e obeteremos mais detalhes.
Teremos consultas analiticas (ex.: top produtos por estado, média de vendas por estado) são mais simples e performáticas se orders e customers estiverem modeladas para análises.
Evolução do catálogo: products pode crescer com atributos por categoria (livro/CD/eletrodoméstico) sem poluir eventos.
Eventos (clicks) são muito volumosos: guardá-los em events facilita particionamento por tempo e TTL/arquivamento.
Orders serve como fonte da verdade para vendas; events serve para comportamento/engajamento.

1-products — catálogo canônico (dados do produto).

2-customers — informação do cliente (endereço, estado).

3-orders — compras/ordens (itens comprados, valores, data).

4-events — fluxos de clique/visualização (eventos de navegação e interação).


Esquemas propostos (campos + justificativa)
1) products (collection)

Documento exemplo (campos obrigatórios vs opcionais):

{
  "_id": "prod_0001",               // string ou ObjectId - id do catálogo (stable)
  "sku": "BK-9780143127796",        // SKU / código de barras / ISBN
  "title": "Sapiens: Uma Breve História da Humanidade",
  "category": "books",              // "books" | "cds" | "kitchen_appliances" | ...
  "brand": "Editora X",
  "attributes": {                   // atributos específicos por categoria (flexível)
    "author": "Yuval Noah Harari",
    "pages": 464,
    "format": "paperback"
  },
  "price_retail": 49.90,            // preço base (number)
  "currency": "BRL",
  "active": true,
  "created_at": {"$date": "2024-01-10T12:00:00Z"},
  "tags": ["historia","bestseller"]
}


Por que: catálogo centralizado permite joins (via product_id) com orders/events; attributes flexível para crescer com novas categorias.

2) customers
{
  "_id": "cust_1001",
  "email": "ana@exemplo.com",
  "name": "Ana Silva",
  "created_at": {"$date":"2023-07-01T10:00:00Z"},
  "address": {
    "street": "Av. Paulista, 1000",
    "city": "São Paulo",
    "state": "SP",
    "postal_code": "01310-100",
    "country": "BR"
  },
  "phone": "+55 11 99999-0000",
  "segment": "frequente"  // opcional: segmento precomputado
}


Por que: ter o estado no documento do cliente facilita agregações por estado sem lookup caro; mas mantenha id do cliente no order para referência.

3) orders

Documento principal para vendas:

{
  "_id": "order_5001",
  "customer_id": "cust_1001",
  "order_date": {"$date":"2025-09-01T14:12:00Z"},
  "status": "completed",          // completed, refunded, cancelled, etc.
  "items": [
    {
      "product_id": "prod_0001",
      "sku": "BK-9780143127796",
      "title": "Sapiens: Uma Breve História da Humanidade",
      "category": "books",
      "quantity": 2,
      "unit_price": 49.90,
      "total_price": 99.80
    },
    {
      "product_id": "prod_0020",
      "sku": "CD-AB123",
      "title": "Album X",
      "category": "cds",
      "quantity": 1,
      "unit_price": 29.90,
      "total_price": 29.90
    }
  ],
  "sub_total": 129.70,
  "shipping_fee": 15.00,
  "taxes": 0.00,
  "grand_total": 144.70,
  "currency": "BRL",
  "payment_method": "credit_card",
  "shipping_address": {
    "city": "Campina Grande",
    "state": "PB",
    "postal_code": "58400-000",
    "country": "BR"
  }
}


Por que: Embutir items evita joins para análises de vendas por produto; repetir category/title em items garante imutabilidade histórica (preço/título no momento da compra).

4) events (fluxo de cliques / pageviews)

Eventos granularíssimos, guardar em alta taxa:

{
  "_id": {"$oid":"..."},
  "event_type": "product_click",   // product_view, product_click, add_to_cart, checkout_start, purchase (opcional duplicate), search
  "user_id": "cust_1001",          // pode ser null para guest
  "anonymous_id": "anon-uuid-abc", // rastreamento para usuários não logados
  "product_id": "prod_0001",
  "sku": "BK-9780143127796",
  "category": "books",
  "page": "/product/prod_0001",
  "referrer": "/search?q=sapiens",
  "timestamp": {"$date":"2025-09-10T11:23:05Z"},
  "metadata": { "position": 4, "button": "buy_now", "session_id": "sess_zz" },
  "client": { "ip": "1.2.3.4", "user_agent": "Mozilla/5.0", "device": "mobile" }
}


Por que: events é otimizado para ingestão (sharding por timestamp ou anonymous_id), TTL/archival; formato flexível no metadata.
