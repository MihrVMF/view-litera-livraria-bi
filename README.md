# Litera: Perfil de Clientes e Vendas em Livraria Digital

Painel de Power BI para uma livraria digital (B2B e B2C) que vende
livros e eBooks por site, telefone e mensagens.

🔗 [Ver relatório publicado](https://app.powerbi.com/view?r=eyJrIjoiMDFhYTk3Y2ItNDQxYy00NWEyLWIzYzAtYzM3ODY3YmVkZmIzIiwidCI6IjY1OWNlMmI4LTA3MTQtNDE5OC04YzM4LWRjOWI2MGFhYmI1NyJ9)

---

## O Problema

Vendas, cadastro de clientes e atendimento viviam em sistemas
separados (loja virtual, CRM, SAC). Dava pra saber o que vendia, mas
não pra quem: não havia como cruzar título vendido com idade,
profissão ou canal de compra do cliente. Resultado: campanhas de
marketing genéricas, sem segmentação nenhuma.

## Dados

- **Loja virtual**: histórico de vendas, títulos e categorias
- **CRM**: cadastro de clientes (idade, profissão)
- **SAC**: canal de atendimento usado em cada interação (site,
  telefone, mensagens)

## Tratamento e Modelagem

Consolidação das três bases num modelo único no Power BI, com
relacionamento entre clientes, canais, produtos e perfil demográfico.
Medidas em DAX para:

- Distribuição etária e média de idade dos clientes
- Vendas por canal (site, telefone, mensagens)
- Ranking dos livros mais vendidos, com corte por profissão e faixa etária
- Comparativo de canal x categoria de livro

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Modelagem | Power BI Service, DAX |
| Fontes de dados | Excel, banco SQL |

## Dashboard

Visualizações em barras, pizza e mapa de calor, com filtro cruzado
por profissão, idade, canal e título, pra dar pra fatiar o público
de qualquer ângulo sem precisar pedir relatório novo pro BI.

## Principais Insights

Ficou claro que o grosso da base tem entre 30 e 45 anos, concentrado
em profissionais da educação e da área jurídica, informação que não
existia antes de forma nenhuma. Isso permitiu direcionar campanha por
profissão e canal, em vez de campanha ampla, e ajustar estoque com
base no que cada perfil realmente compra.

## Imagens

![Visão E-commerce: acessos e livros mais vendidos](imagens/ecommerce.png)

![Visão Vendas: progresso da meta e evolução semanal](imagens/vendas.png)

## Como Reproduzir

Este painel foi construído no Power BI a partir de dados internos da
loja virtual, CRM e SAC (não públicos). Não há pipeline de código
associado — o relatório publicado acima permite exploração interativa
completa dos filtros e visualizações.
