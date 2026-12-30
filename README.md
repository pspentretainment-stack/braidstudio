# Braids Studio by DS

Site minimalista e prático para marcação de tranças, com estética bege creme, dourado e preto. Telemóvel primeiro, textos em português.

**Domínio:** https://braidstudiobyds.pspentertainment.online
**Marcação:** WhatsApp +351 962 514 081 (sem base de dados e sem pagamentos online por agora).

## Estrutura

- `index.html` — site completo (HTML, CSS e JavaScript num só ficheiro, sem build; só Google Fonts).
  - Capa com foto de comprimentos, serviços e preços com pesquisa, filtros por categoria e acordeões, como funciona, comprimentos, formulário de marcação e contactos.
  - Dados de serviços/preços no array `D` no fim do ficheiro: categoria, nota de postiço e subcategorias com preços por comprimento (curtas/médias/longas/extra longas).
  - O formulário monta mensagem pré-preenchida e abre `https://wa.me/351962514081?text=...`. A marcação fica confirmada após resposta do studio.
- `24350_0_65ik.jpg` — logo Braids Studio by DS.
- `23973_1_jhud.jpg` — foto dos comprimentos (capa e secção Comprimentos).

## Como correr localmente

Abrir `index.html` no browser, ou:

```bash
python3 -m http.server 8000
# abrir http://localhost:8000
```

## Deploy (Cloudflare Pages)

1. Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git → `pspentretainment-stack/braidstudio`, branch `main`.
2. Framework preset: **None**. Build command: vazio. Build output directory: `/`.
3. Deploy. No projeto Pages → Custom domains → adicionar `braidstudiobyds.pspentertainment.online` (a Cloudflare cria o registo desse subdomínio; não mexer nos DNS de outros sites).
4. Cada push para `main` publica automaticamente.

## Futuro: agenda / base de dados (ainda não ligado)

Por decisão do Rick, ainda sem base de dados. Depois: substituir o `onsubmit` do formulário por POST para uma API (ex.: Cloudflare Worker + D1) com categoria, serviço/comprimento, preço, data, hora, nome, telefone e notas; manter WhatsApp como confirmação. Nunca colocar segredos no código; chaves nas variáveis de ambiente do Worker/Pages.

## Campos editáveis / por decidir

- Horário de funcionamento: **por preencher** (não constava das imagens).
- Localização/morada: **por preencher** (não constava das imagens).
- Ao preencher, adicionar à secção Contactos do `index.html`.

## Créditos

Site desenvolvido por Paulo Ricardo.
