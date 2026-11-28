# Instruções do Projeto — Landing Page Ana Cláudia Reflexologia

Este diretório contém um projeto independente com suas próprias instruções e memória.

Antes de iniciar qualquer trabalho, consulte a memória do projeto: @./MEMORY.md

## Registro de Memória

Registre na memória local (MEMORY.md) as decisões importantes e os avanços do projeto. Não repita as instruções globais, pois elas são herdadas do diretório principal.

## Stack Tecnológica

- **Frontend**: HTML5, CSS3, JavaScript (vanilla)
- **Estilização**: CSS Custom Properties, Flexbox/Grid
- **Deploy**: Netlify / Vercel / GitHub Pages
- **Versionamento**: Git

## Estrutura do Projeto

```
lp-ana-claudia-reflexologia/
├── index.html          # Página principal
├── assets/
│   ├── css/
│   │   ├── main.css    # Estilos principais
│   │   └── variables.css # Variáveis CSS (cores, espaçamento, tipografia)
│   ├── js/
│   │   └── main.js     # Interações e funcionalidades
│   └── images/         # Imagens otimizadas
├── CLAUDE.md           # Este arquivo
└── MEMORY.md           # Memória do projeto
```

## Convenções

- **Nomenclatura**: kebab-case para arquivos e classes CSS
- **CSS**: Mobile-first, variáveis para cores/espaçamento
- **JavaScript**: ES6+, módulos quando necessário
- **Acessibilidade**: WCAG 2.1 AA como base
- **Performance**: Imagens WebP, CSS/JS minificados em produção

## Comandos Úteis

```bash
# Servidor local para desenvolvimento
npx serve .

# Verificar acessibilidade
npx @axe-core/cli index.html
```