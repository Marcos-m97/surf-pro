# Surf Pro – Landing Page (HTML + CSS + Flexbox)

# PTI Web Standards - SENAC EAD 

## Aluno: Marcos Martins | CPF: 48511602836 

Landing page responsiva para **Professor de Surfe**. O site foi desenvolvido apenas com **HTML e CSS puros**, utilizando **Flexbox** para todo o layout. Não há dependências externas de JS (exceto 1 linha para atualizar o ano no rodapé).

---

## ✅ Requisitos atendidos (PTI)
- **Ramo de pequeno porte**: professor autônomo de surfe (serviço local).
- **≥ 5 faixas/seções**: Hero, Sobre, Planos (Serviços), Benefícios, Depoimentos, Contato (+ Footer).
- **Chamada para contato**: formulário com campos obrigatórios (`required`), `pattern` para WhatsApp e CTA para WhatsApp.
- **Responsivo / Mobile-first**: layout fluido, breakpoints em `900px` e `640px`.
- **HTML + CSS + Flexbox**: navbar, cards, grids, carrossel de depoimentos, formulário e footer.
- **Boas práticas**: variáveis CSS, tipografia web (`Inter`), contraste adequado, `aria-labels` para acessibilidade.
- **SEO básico**: `<title>` e `<meta name="description">` prontos para buscadores.


---

## 🧱 Tecnologias Utilizadas
- **HTML5**
- **CSS3** com **Flexbox**
- Fonte Google Fonts: **Inter**

---

## 🧭 Como executar
1. Baixe a pasta do projeto.
2. Abra o arquivo `index.html` no navegador **ou** use a extensão **Live Server** no VS Code.
3. A página estará funcionando localmente.

---

## 📱 Responsividade
- **Mobile-first**: colunas empilham em telas menores.
- Breakpoints:
  - `@media (max-width: 900px)` → ajustes de espaçamento no Hero.
  - `@media (max-width: 640px)` → navegação simplificada e grids empilhados.
- Larguras fluidas com `width: min(100%, var(--maxw))` e fontes com `clamp(...)`.

---

## 🧩 Onde o Flexbox é usado
- **Navbar** (`.nav`) – alinhamento da marca e menu.
- **Hero** (`.hero-wrap`) – texto + cartão lateral.
- **Planos/Serviços** (`.cards`) – cards com quebra de linha automática.
- **Benefícios** (`.benefits`) – grade responsiva.
- **Depoimentos** (`.testi-wrap`) – carrossel horizontal com `overflow-x: auto`.
- **Formulário** (`.contact`, `.form-row`) – colunas ajustáveis.
- **Footer** (`.footer`) – distribuição de elementos sociais.

---

## ✉️ Formulário
- Implementação atual via `mailto:` (abre o cliente de e-mail do usuário).
- Alternativas futuras: **Formspree**, **Netlify Forms** ou backend próprio para capturar envios.

---

## 🎨 Personalização rápida
- Cores e espaçamentos em `:root` no `style.css`:
  ```css
  :root{
    --primary:#60a5fa;     
    --primary-600:#3b82f6; 
  }
# surf-pro
