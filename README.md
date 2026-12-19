# Ellie Athie — Convite de Aniversário

Convite digital do aniversário da Ellie, com tema das Meninas Superpoderosas, feito em HTML, CSS e JavaScript puros (sem framework) e publicado via GitHub Pages.

## O que tem

- **`index.html`** — página principal do convite, com foto da aniversariante, contagem regressiva para a festa (6 de setembro de 2026, às 14h) e as informações do evento. A partir dela o convidado acessa:
  - **Confirmar presença** — leva para a página de confirmação;
  - **Como chegar** — abre o local da festa no Google Maps;
  - **Sugestões de presentes** — modal com tamanhos de roupa e calçado e ideias de brinquedos educativos.
- **`confirmar.html`** — formulário de confirmação de presença (RSVP): nome, quantidade de adultos e de crianças, restrições alimentares e observações. O envio é feito por `script/confirmar.js` para um endpoint do Google Apps Script.
- **`admin.html`** — painel administrativo com login para acompanhar as confirmações: lista de confirmados, totais de adultos, crianças e famílias, busca, exportação em CSV e opção de apagar registros (`script/admin.js`).
- **`config.json`** — arquivo de configuração do site.
- **`styles/`** — folhas de estilo das páginas; **`src/images/`** — imagens usadas no convite.

## Stack

- HTML, CSS e JavaScript (vanilla)
- Google Fonts (Anton SC, Lavishly Yours e SN Pro)
- Google Apps Script como backend das confirmações de presença
- Publicação: GitHub Pages

## Como rodar

Abra o arquivo `index.html` no navegador — não precisa instalar nada. Para testar a confirmação de presença e o painel administrativo, é necessário que o endpoint do Google Apps Script configurado nos scripts esteja ativo.
