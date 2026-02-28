# Projekt — Site Institucional

> **Inteligência que move projetos.**
> Consultoria especializada em Gestão de Projetos de Tecnologia, Transformação Digital e IA Aplicada.
> Curitiba, PR — presencial na Grande Curitiba, remoto para todo o Brasil.

---

## Sobre o Projeto

Site institucional da **Projekt Consultoria**, desenvolvido com HTML5, CSS3 puro e JavaScript vanilla.
Design inspirado na linguagem visual da [Nothing.tech](https://intl.nothing.tech) — dark, minimalista, geométrico e premium.

Totalmente compatível com **GitHub Pages** (zero dependências de servidor, todos os assets com caminhos relativos).

---

## Tecnologias Utilizadas

| Tecnologia | Descrição |
|---|---|
| **HTML5** | Semântico, acessível, com atributos `aria-*` e `role` |
| **CSS3 puro** | Variáveis CSS, glassmorphism, animações, responsivo (mobile-first) |
| **JavaScript vanilla** | Intersection Observer, scroll, menu mobile, contadores animados |
| **[Google Fonts](https://fonts.google.com)** | Space Grotesk + Inter + Space Mono |
| **[Font Awesome 6](https://fontawesome.com)** | Ícones via CDN |
| **[Formspree](https://formspree.io)** | Formulário de contato sem backend |

---

## Estrutura de Arquivos

```
/
├── index.html              ← Página principal (raiz — obrigatório para GitHub Pages)
├── README.md
└── assets/
    ├── css/
    │   └── style.css       ← Todos os estilos (variáveis, layout, componentes, responsivo)
    ├── js/
    │   └── main.js         ← Comportamentos: navbar, menu, animações, formulário
    └── images/             ← Pasta para assets adicionais (logo exportado, etc.)
```

---

## Seções do Site

| Seção | Conteúdo |
|---|---|
| **Hero** | Headline, subheadline, CTAs (formulário + WhatsApp), estatísticas animadas |
| **Ticker** | Faixa animada com especialidades |
| **Sobre** | História, missão, métricas da empresa |
| **Serviços** | 6 cards: Gestão de Projetos, Transformação Digital, IA Aplicada, PMO, Agilidade, Inovação |
| **Metodologia** | 5 etapas visuais: Diagnóstico → Planejamento → Execução → Entrega → Evolução |
| **Cases** | 3 cases fictícios B2B tech (Rede Alfa Varejo, Beta Metais, LogTech Brasil) |
| **Depoimentos** | 3 depoimentos com avatar, nome, cargo e empresa |
| **Portfólio Técnico** | Badges por categoria: Metodologias, Ferramentas, BI, IA & Cloud |
| **Contato** | Formulário Formspree + botão WhatsApp + informações de contato |
| **Footer** | Logo, links de navegação, redes sociais, copyright |

---

## Deploy no GitHub Pages

### 1. Criar o repositório

```bash
# Clone ou crie um repositório no GitHub
git init
git remote add origin https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git
```

### 2. Fazer o commit inicial

```bash
git add .
git commit -m "feat: initial commit — Projekt website"
git push -u origin main
```

### 3. Ativar o GitHub Pages

1. Acesse seu repositório no GitHub
2. Vá em **Settings** → **Pages**
3. Em **Source**, selecione **Deploy from a branch**
4. Selecione a branch `main` e a pasta `/ (root)`
5. Clique em **Save**

O site ficará disponível em:
```
https://SEU_USUARIO.github.io/SEU_REPOSITORIO/
```

> **Importante:** O `index.html` deve estar na raiz do repositório — já está configurado assim.

---

## Configurar o Formulário Formspree

### 1. Criar conta e formulário

1. Acesse [formspree.io](https://formspree.io) e crie uma conta gratuita
2. Clique em **+ New Form**
3. Dê um nome (ex: "Contato Projekt") e informe o e-mail de destino
4. Copie o **Form ID** gerado (formato: `xxxxxxxx`)

### 2. Atualizar o HTML

No arquivo `index.html`, localize o atributo `action` do formulário e substitua o ID:

```html
<!-- Antes -->
<form action="https://formspree.io/f/YOUR_FORM_ID" ...>

<!-- Depois -->
<form action="https://formspree.io/f/abcdefgh" ...>
```

### 3. Configurar no Formspree (recomendado)

- Ative **reCAPTCHA** para evitar spam
- Configure **Reply-to** para o campo `email`
- Adicione o domínio do GitHub Pages nos **Allowed Domains**

---

## Configurar o WhatsApp

Substitua o número nos links `https://wa.me/5541999999999` pelo número real:

```
https://wa.me/55[DDD][NUMERO]
```

Exemplo para Curitiba (41):
```
https://wa.me/5541998765432
```

Busque por `wa.me/5541999999999` no `index.html` e substitua todas as ocorrências.

---

## Personalização

### Paleta de cores

Em `assets/css/style.css`, edite as variáveis CSS na seção `:root`:

```css
:root {
  --bg-primary: #0a0a0a;   /* Fundo principal */
  --accent: #ff3333;        /* Cor de destaque */
  --text-primary: #ffffff;  /* Texto principal */
  /* ... */
}
```

### Conteúdo

Todo o conteúdo (textos, casos, depoimentos, contatos) está diretamente no `index.html`.
Busque pelas classes ou IDs das seções para localizar e editar.

---

## Acessibilidade

O site foi desenvolvido com foco em acessibilidade:

- Atributos `alt` em todas as imagens
- `aria-label` nos elementos interativos
- `role` semânticos (`navigation`, `contentinfo`, `dialog`)
- Navegação por teclado funcional
- Contraste adequado WCAG AA
- `prefers-reduced-motion` respeitado

---

## Créditos

- **Design:** Inspirado na linguagem visual da [Nothing.tech](https://intl.nothing.tech)
- **Tipografia:** [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk), [Inter](https://fonts.google.com/specimen/Inter), [Space Mono](https://fonts.google.com/specimen/Space+Mono) via Google Fonts
- **Ícones:** [Font Awesome 6](https://fontawesome.com)
- **Formulário:** [Formspree](https://formspree.io)

---

## Licença

© 2025 Projekt Consultoria. Todos os direitos reservados.

Este código foi desenvolvido exclusivamente para uso da Projekt Consultoria.
Para uso comercial ou redistribuição, entre em contato em [contato@projekt.com.br](mailto:contato@projekt.com.br).
