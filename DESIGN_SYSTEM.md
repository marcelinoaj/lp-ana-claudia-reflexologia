# Design System — LP Terapeuta Ana Claudia de Jesus

> Gerado via **ui-ux-pro-max** | Padrão: *Hero-Centric + Social Proof* | Estilo: *Soft UI Evolution*

---

## 1. Padrão de Landing Page (Pattern)

| Item | Definição |
|------|-----------|
| **Nome** | Hero-Centric + Social Proof |
| **CTA Principal** | Above the fold (Hero) + Sticky WhatsApp + Pós-depoimentos |
| **Ordem das Seções** | 1. Hero → 2. Problema/Solução → 3. Benefícios → 4. Prova Social → 5. Sobre a Terapeuta → 6. FAQ → 7. CTA Final → 8. Rodapé |
| **Otimização Conversão** | Prova social antes do CTA final; 3-5 depoimentos com foto+nome+resultado; CTA WhatsApp sempre visível |

---

## 2. Estilo Visual (Style)

| Item | Definição |
|------|-----------|
| **Nome** | **Soft UI Evolution** |
| **Palavras-chave** | Evolved soft UI, melhor contraste, estética moderna, profundidade sutil, foco em acessibilidade, sombras melhoradas, híbrido |
| **Ideal para** | Apps enterprise modernos, SaaS, **saúde/bem-estar**, ferramentas profissionais |
| **Performance** | ⚡ Excelente |
| **Acessibilidade** | ✓ WCAG AA+ |

### Características Visuais
- Sombras suaves (mais suaves que flat, mais claras que neumorfismo)
- Bordas sutis com `border-gray-200` / `border-emerald-100`
- Cards com `bg-white/80` + `backdrop-blur-sm` (glass sutil)
- Radius: `rounded-2xl` (cards), `rounded-full` (botões/pills)
- Transições: `duration-200 ease-out` (entrada), `duration-150 ease-in` (saída)

---

## 3. Paleta de Cores (Colors)

| Role | Hex | Tailwind Token | Uso |
|------|-----|----------------|-----|
| **Primary** | `#10B981` | `emerald-500` | Botões primários, links, destaques, ícones ativos |
| **Primary Dark** | `#059669` | `emerald-600` | Hover botões primários |
| **Primary Light** | `#D1FAE5` | `emerald-100` | Backgrounds de chips, badges, cards de destaque |
| **Secondary** | `#34D399` | `emerald-400` | Gradientes, hover secundário |
| **CTA / Accent** | `#8B5CF6` | `violet-500` | **Botão WhatsApp principal**, CTAs de alta conversão |
| **CTA Dark** | `#7C3AED` | `violet-600` | Hover CTA |
| **CTA Light** | `#EDE9FE` | `violet-100` | Background badges WhatsApp |
| **Background** | `#ECFDF5` | `emerald-50` | **Background principal da página** |
| **Surface** | `#FFFFFF` | `white` | Cards, modais, formulários |
| **Surface Elevated** | `#F0FDF4` | `green-50` | Cards alternados, seções |
| **Text Primary** | `#064E3B` | `emerald-950` | **Títulos, textos principais** (contraste 7.2:1) |
| **Text Secondary** | `#047857` | `emerald-700` | Subtítulos, textos de apoio |
| **Text Muted** | `#6B7280` | `gray-500` | Labels, placeholders, metadados |
| **Border** | `#D1D5DB` | `gray-300` | Divisores, inputs, bordas de cards |
| **Border Light** | `#E5E7EB` | `gray-200` | Bordas sutis, separadores de seção |

### Pastéis de Apoio (Accents)
| Cor | Hex | Tailwind | Uso |
|-----|-----|----------|-----|
| **Pink** | `#FFB6C1` | `pink-300` | Ícones decorativos, elementos femininos sutis |
| **Sage** | `#90EE90` | `green-300` | Ícones de natureza/bem-estar |
| **Cream** | `#FEF9E7` | `yellow-50` | Background de avisos, cards quentes |
| **Gold** | `#FBBF24` | `amber-400` | Estrelas de avaliação, highlights premium |

---

## 4. Tipografia (Typography)

| Elemento | Fonte | Pesos | Tamanhos (Mobile → Desktop) |
|----------|-------|-------|------------------------------|
| **Headings (H1-H3)** | **Lora** | 400, 500, 600, 700 | H1: `32px → 48px` / H2: `24px → 36px` / H3: `20px → 28px` |
| **Body / UI** | **Raleway** | 300, 400, 500, 600, 700 | Base: `16px → 18px` / Small: `14px` / Large: `20px` |

### Mood
> **calm, wellness, health, relaxing, natural, organic**

### Import CSS (Google Fonts)
```css
@import url('https://fonts.googleapis.com/css2?family=Lora:wght@400;500;600;700&family=Raleway:wght@300;400;500;600;700&display=swap');
```

### Classes Tailwind Personalizadas
```js
// tailwind.config.js
fontFamily: {
  display: ['Lora', 'Georgia', 'serif'],
  body: ['Raleway', 'system-ui', 'sans-serif'],
}
```

### Line Height & Letter Spacing
- **Display (Lora)**: `leading-tight` (1.2) / `tracking-tight` (-0.02em)
- **Body (Raleway)**: `leading-relaxed` (1.625) / `tracking-normal`
- **UI/Buttons**: `leading-normal` (1.5) / `tracking-wide` (0.025em)

---

## 5. Efeitos-Chave (Key Effects)

| Efeito | Especificação | Tailwind |
|--------|---------------|----------|
| **Sombra Card** | `0 4px 24px -4px rgb(16 185 129 / 0.15), 0 2px 8px -2px rgb(16 185 129 / 0.1)` | `shadow-[0_4px_24px_-4px_rgba(16,185,129,0.15),0_2px_8px_-2px_rgba(16,185,129,0.1)]` |
| **Sombra Card Hover** | `0 12px 40px -8px rgb(16 185 129 / 0.2), 0 4px 16px -4px rgb(16 185 129 / 0.15)` | `shadow-[0_12px_40px_-8px_rgba(16,185,129,0.2),0_4px_16px_-4px_rgba(16,185,129,0.15)]` |
| **Sombra Botão Primário** | `0 4px 14px -4px rgb(16 185 129 / 0.4)` | `shadow-[0_4px_14px_-4px_rgba(16,185,129,0.4)]` |
| **Sombra CTA WhatsApp** | `0 6px 20px -4px rgb(139 92 246 / 0.5), 0 2px 8px -2px rgb(139 92 246 / 0.3)` | `shadow-[0_6px_20px_-4px_rgba(139,92,246,0.5),0_2px_8px_-2px_rgba(139,92,246,0.3)]` |
| **Glass Sutil** | `bg-white/80 backdrop-blur-sm border border-emerald-100` | `bg-white/80 backdrop-blur-sm border border-emerald-100` |
| **Transição Padrão** | `200ms ease-out` (entrada) / `150ms ease-in` (saída) | `transition-all duration-200 ease-out` |
| **Focus Visible** | `outline-none ring-2 ring-emerald-500 ring-offset-2` | `focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-emerald-500 focus-visible:ring-offset-2` |
| **Reduced Motion** | Desativa transform/opacity animations | `@media (prefers-reduced-motion: reduce) { * { animation: none !important; transition: none !important; } }` |

---

## 6. Anti-Patterns (O que EVITAR)

| ❌ Não Use | ✅ Use em vez disso |
|------------|---------------------|
| Cores neon/brilhantes | Paleta emerald/violet + pastéis suaves |
| Animações agressivas (bounce, shake, pulse infinito) | Transições suaves 150-300ms; `animate-spin` só em loaders |
| Dark mode | **Light mode only** (conforme design system) |
| Emojis como ícones | **SVG Heroicons/Lucide** (24×24 viewBox) |
| `scale(1.05)` no hover (causa layout shift) | `shadow` + `border-color` + `bg` transition |
| Contraste baixo (texto cinza claro no branco) | **Text Primary #064E3B** (7.2:1) / **Text Secondary #047857** (4.8:1) |
| Padding fixo em todos breakpoints | `px-4 sm:px-6 lg:px-8 xl:px-12` |
| `var(--color-xyz)` no Tailwind | Tokens diretos: `bg-emerald-500`, `text-emerald-950` |

---

## 7. Ícones (Icon System)

- **Biblioteca**: **Heroicons v2 (Outline)** + **Lucide** para ícones específicos de saúde
- **Tamanho padrão**: `w-6 h-6` (24×24) inline | `w-8 h-8` (32×32) feature cards | `w-12 h-12` (48×48) hero
- **Cor**: `text-emerald-600` (primário) | `text-emerald-400` (secundário) | `text-gray-400` (muted)
- **Stroke**: `stroke-2` (outline) | `stroke-1.5` (pequenos)

---

## 8. Espaçamento & Layout (Spacing & Layout)

| Token | Valor | Uso |
|-------|-------|-----|
| **Container Max** | `max-w-7xl` (1280px) | Wrapper principal |
| **Section Padding Y** | `py-16 sm:py-24 lg:py-32` | Espaçamento vertical entre seções |
| **Section Padding X** | `px-4 sm:px-6 lg:px-8 xl:px-12` | Espaçamento horizontal responsivo |
| **Card Gap** | `gap-6 sm:gap-8` | Grid de cards |
| **Element Gap** | `space-y-6` | Stack vertical em cards/seções |
| **Inline Gap** | `gap-3 sm:gap-4` | Flex inline (botões, chips) |

### Breakpoints
| Breakpoint | Tailwind | Largura |
|------------|----------|---------|
| Mobile | (padrão) | 375px |
| Tablet | `sm:` | 640px |
| Laptop | `md:` | 768px |
| Desktop | `lg:` | 1024px |
| Large | `xl:` | 1280px |
| XL | `2xl:` | 1440px |

---

## 9. Checklist Pré-Entrega (Validação Final)

### Acessibilidade (CRITICAL)
- [ ] Contraste texto/background ≥ 4.5:1 (Text Primary: 7.2:1 ✓)
- [ ] Focus visible em **todos** elementos interativos
- [ ] Labels em **todos** inputs (`<label for="">` + `id`)
- [ ] ARIA labels em botões só com ícone (WhatsApp flutuante)
- [ ] Alt text descritivo em imagens significativas
- [ ] Ordem de tab = ordem visual
- [ ] `prefers-reduced-motion` respeitado

### Interação (CRITICAL)
- [ ] Touch targets ≥ 44×44px (botões, links, inputs)
- [ ] `cursor-pointer` em **todos** elementos clicáveis
- [ ] Hover states com feedback visual claro (shadow, border, bg)
- [ ] Transições 150-300ms (não instantâneas, não >500ms)
- [ ] Loading state no botão WhatsApp (disable + spinner)

### Visual (HIGH)
- [ ] Sem emojis como ícones (SVG only)
- [ ] Ícones consistentes (Heroicons/Lucide, 24×24 viewBox)
- [ ] Logos corretas (WhatsApp oficial - Simple Icons)
- [ ] Hover não causa layout shift
- [ ] Light mode: textos legíveis, bordas visíveis, glass cards opacos o suficiente

### Layout (HIGH)
- [ ] Elementos flutuantes com espaçamento das bordas (`top-4 right-4`)
- [ ] Conteúdo não escondido atrás de navbar fixa
- [ ] Container `max-w-7xl` consistente
- [ ] Responsivo testado: 375px, 768px, 1024px, 1440px
- [ ] **Zero horizontal scroll** no mobile

### Performance (MEDIUM)
- [ ] Imagens WebP + `srcset` + `loading="lazy"`
- [ ] Fontes com `display=swap` + `preconnect`
- [ ] Tailwind via CDN (produção: build otimizado)

---

## 10. Estrutura de Arquivos do Projeto

```
lp-ana-claudia-reflexologia/
├── index.html              # LP completa (single file)
├── DESIGN_SYSTEM.md        # Este documento
├── COPY.md                 # Textos aprovados (Fase 2)
├── assets/
│   ├── images/             # Fotos da terapeuta, clínica, certificados
│   └── icons/              # SVGs customizados (se needed)
└── README.md               # Instruções de deploy
```

---

## ✅ **Próximo Passo: Fase 2 — Copy/Conteúdo**

> **Aprova este Design System?** Se sim, vou gerar o `COPY.md` com todos os textos otimizados para conversão (headlines, benefícios, depoimentos, FAQ, CTAs, formulário) para sua revisão antes do código.