# Benjamin Gás & Água — Design System v1.0

Guia de uso do `design-tokens.json`. Use este documento como contexto fixo em qualquer prompt para Claude Design, Canva, ou geração de LP/posts.

---

## 1. Hierarquia de cor (a decisão mais importante)

| Cor | Função | Onde usar | Onde NÃO usar |
|---|---|---|---|
| **Azul #0057B8** | Identidade primária | Logo, links, ícones de marca, headers de seção | Botão de ação principal |
| **Navy #0E3A5B** | Institucional | Fundos escuros premium, footer, textos | Fundos claros de conteúdo |
| **Laranja #F58220** | Destaque secundário | Badges, chama do ícone, títulos de promoção | CTA de conversão |
| **Amarelo #FDB913** | Acento pontual | Selos, "novo", detalhes pequenos | Grandes áreas, texto |
| **Verde WhatsApp #25D366** | **Ação/conversão** | **Único uso: botão "Pedir no WhatsApp"** | Elementos de marca/decoração |

**Regra de ouro:** se o elemento leva à conversão (clique → WhatsApp), é verde. Se é institucional/identidade, é azul/navy. Nunca misturar as duas funções na mesma cor.

## 2. Tipografia — quando usar cada uma

- **Montserrat ExtraBold** → só títulos H1/H2, headlines de impacto. Peso alto = poucas palavras.
- **Poppins SemiBold** → subtítulos, botões, badges, destaques curtos.
- **Inter** → todo o corpo de texto, listas, descrições. É a fonte de leitura — nunca usar as outras para blocos longos.

## 3. Grid e Landing Page

- Container máximo: **1280px**, 12 colunas, gutter 24px
- Mobile-first obrigatório: 70%+ do tráfego de gás/água local é mobile
- Margem lateral mínima: 16px mobile / 64px desktop
- Espaçamento entre seções da LP: `spacing.4xl` (96px) desktop, `spacing.2xl` (48px) mobile

## 4. Botões — regra de decisão

```
É a ação de converter (pedir gás/água)?
├── SIM → button.primary-cta (verde WhatsApp, pill, com ícone)
└── NÃO → 
    ├── Sobre fundo claro → button.secondary (outline azul)
    └── Sobre fundo navy/escuro → button.ghost-dark
```

Nunca mais de 1 CTA verde por viewport (evita poluição visual e dilui a ação).

## 5. Componentes prontos para reuso

- **Card de produto** (botijão 13kg, galão de água): fundo branco, radius lg, shadow.md, borda sutil
- **Card de depoimento**: fundo `surface-alt` (cinza muito claro), sem sombra pesada
- **Badge de promoção**: sempre laranja, pill, caption uppercase

## 6. Ícones

Estilo linear, stroke 1.5–2px, sem preenchimento sólido (exceto quando ativo/selecionado). Set principal: gás, água, entrega, confiança, WhatsApp, PIX, rapidez — já mapeado no JSON (`components.iconography`).

## 7. Logo — regras críticas

- Espaço de proteção = altura do símbolo "B" em todo o entorno
- Tamanho mínimo digital: 32px de altura (abaixo disso, usar só o símbolo)
- 4 variantes obrigatórias: colorida, negativa (branca), monocromática navy, símbolo isolado
- **Nunca**: distorcer, recolorir fora da paleta, aplicar sombra 3D, usar sobre fundo de baixo contraste

## 8. Como usar isso com Claude Design

Ao pedir uma peça (post, LP, mockup), sempre inclua no prompt:

```
Use o design system Benjamin Gás & Água:
- Cores: Azul #0057B8 (identidade), Navy #0E3A5B (institucional),
  Laranja #F58220 (destaque), Verde #25D366 (CTA/WhatsApp apenas)
- Tipografia: Montserrat ExtraBold (títulos), Poppins SemiBold (subtítulos), Inter (corpo)
- Botões: formato pill, CTA sempre verde com ícone WhatsApp
- Estilo: minimalista, muito espaço em branco, ícones lineares, fotografia real
- Grid: 12 colunas, mobile-first, radius lg em cards
```

Isso garante consistência peça a peça sem reexplicar o briefing toda vez.

---

## Próximos entregáveis (na fila)

1. ~~Design System~~ ✅
2. Brand Book condensado (10–15 páginas, PDF)
3. Landing Page (wireframe + prompt estruturado para Claude Design)
