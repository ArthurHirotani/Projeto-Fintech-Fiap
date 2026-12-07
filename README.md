# MoneyNote — Projeto Fintech (FIAP)

Tela **Visão geral** (dashboard) do MoneyNote, app de controle financeiro pessoal do projeto Fintech.
Recriada a partir do protótipo da Fase 2 com **HTML**, **CSS** e **Tailwind CSS**.

**Ver online:** https://arthurhirotani.github.io/Projeto-Fintech-Fiap/

| Computador | Celular |
|---|---|
| <img src="img/prints/desktop.png" alt="Tela no computador" width="560"> | <img src="img/prints/celular.png" alt="Tela no celular" width="220"> |

## Como abrir

**Extraia o ZIP primeiro** (botão direito > Extrair tudo) e abra o arquivo `index.html` da pasta extraída no navegador (duplo clique). Aberto direto de dentro do ZIP, o navegador não encontra a pasta `css` e usa a cópia publicada no GitHub Pages (precisa de internet).
O Tailwind já está compilado em `css/tailwind.css`, então a página funciona **sem internet** e sem instalar nada.

## Estrutura

```
index.html          # a tela (HTML)
css/tailwind.css    # Tailwind CSS compilado (classes usadas no layout)
css/style.css       # estilos próprios da identidade visual MoneyNote
img/logo.svg        # logotipo (ícone da aba)
img/prints/         # prints da tela (computador e celular)
src/input.css       # fonte do Tailwind (cores da marca no @theme)
package.json        # script para recompilar o Tailwind
```

## O que a tela mostra

- Saldo atual, receitas e despesas do mês
- Gastos por categoria com barras de progresso
- Metas com acompanhamento
- Últimas transações

## Responsividade

- **Desktop/tablet (≥ 768px):** menu lateral fixo e cartões lado a lado.
- **Celular:** cabeçalho no topo, menu inferior, cartões empilhados e tabela compacta
  (categoria e data aparecem embaixo da descrição).

## Recompilar o Tailwind (opcional)

```bash
npm install
npm run build
```

## Autor

Arthur Hirotani - RM576411
