# Habitat Arquitetura e Construção

Landing page institucional desenvolvida para o escritório **Habitat Arquitetura e Construção**, liderado por **Roosevelt Ferreira Teixeira**, em Paraisópolis/MG e região do Sul de Minas.

O projeto foi construído sem frameworks e sem backend, priorizando carregamento rápido, manutenção simples e hospedagem gratuita com deploy automático.

**Site no ar:** [habitatarquitetura.netlify.app](https://habitatarquitetura.netlify.app/)

## Sobre o projeto

A página apresenta o escritório, seus diferenciais, serviços prestados e canais diretos de contato para solicitação de orçamento.

### Seções e funcionalidades
- **Topo (Hero):** apresentação principal com identidade visual inspirada na logo (formas geométricas angulares e grade técnica de fundo) e chamadas para ação.
- **Indicadores:** faixa de destaque com números e áreas de atuação do escritório.
- **Quem somos:** trajetória profissional e cards com os principais diferenciais.
- **Nossos serviços:** apresentação com ícones geométricos em SVG inline para:
  - Projeto Residencial
  - Projeto Comercial
  - Projeto de Loteamento
  - Regularização de Imóveis
  - Levantamento de Área
- **Contato:** endereço (`R. Marechal Deodoro, 887 - Paraisópolis, MG, 37660-000`), e-mail, links diretos para WhatsApp (incluindo botão fixo) e mapa interativo incorporado via Google Maps.
- **Responsividade:** layout adaptado para desktop, tablet e celular com CSS Grid, Flexbox e *media queries*.
- **SEO e indexação:** metadados configurados (`<title>` e `<meta name="description">`) e propriedade verificada no Google Search Console via meta tag HTML.

## Tecnologias e ferramentas

- **HTML5** (estrutura semântica e metadados de SEO)
- **CSS3** (variáveis em `:root`, Grid, Flexbox, `clip-path`, transições, animação `@keyframes` e *media queries*)
- **SVG inline** (ícones geométricos dos serviços)
- **Google Fonts** (`Sora` e `Inter`)
- **Google Maps Embed** (mapa de localização)
- **Git & GitHub** (versionamento)
- **Netlify** (hospedagem estática e deploy contínuo via branch `main`)
- **Google Search Console** (verificação e indexação)

## Estrutura de arquivos

```text
Site-Habitat-Arquitetura/
├── img/          # Logotipo e imagens do site
├── index.html    # Estrutura da página e metadados de SEO
├── styles.css    # Tema, layout, formas geométricas e responsividade
└── README.md     # Documentação do projeto
```

## Como executar localmente

1. Clone o repositório:
   ```bash
   git clone [https://github.com/Thay2512/Site-Habitat-Arquitetura.git](https://github.com/Thay2512/Site-Habitat-Arquitetura.git)
   ```
2. Entre na pasta do projeto:
   ```bash
   cd Site-Habitat-Arquitetura
   ```
3. Abra o arquivo `index.html` diretamente no navegador ou utilize a extensão **Live Server** no VS Code para recarregamento automático durante a edição.

## Deploy

O deploy é feito automaticamente pelo **Netlify** a partir da branch `main` no GitHub — qualquer novo `push` atualiza a versão em produção sem necessidade de etapa de *build*.

> **Observação:** a tag `<meta name="google-site-verification">` no `<head>` do `index.html` não deve ser removida, pois mantém a verificação ativa no Google Search Console.

## Autoria

Desenvolvido por **Thayane Araujo de Castro** ([@Thay2512](https://github.com/Thay2512)) para **Habitat Arquitetura e Construção**.

© 2026 Habitat Arquitetura e Construção. Todos os direitos reservados.
