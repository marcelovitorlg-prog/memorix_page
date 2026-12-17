# Mentorix

Aplicativo web (PWA) para registro e análise de tempo de estudo.

## Funcionalidades
- **3 Modos de Estudo:** Livre (Manual), Regressivo (Meta) e Pomodoro configurável.
- **Organização por Cores:** Paleta de 24 cores + seletor livre, com herança automática para subassuntos.
- **Estatísticas Interativas:** Filtros (1d, 7d, 30d, 1 ano, intervalo personalizado e mês), gráfico de rosca com *drill-down* e gráfico de barras.
- **Ambiente de Simulados:** Temporizador regressivo dedicado com histórico e observações.
- **Contagem Regressiva:** Acompanhamento de dias restantes até seus concursos-alvo.
- **Tema Claro / Escuro:** Salvo automaticamente no navegador.
- **Offline / PWA:** Suporte a instalação na tela inicial e funcionamento offline via Service Worker (`sw.js`).
- **Backup Local:** Exportação e importação em JSON.

## Arquivos do Repositório
- `index.html` — Aplicação principal.
- `manifest.json` — Manifesto PWA.
- `sw.js` — Service Worker para cache offline.
- `apple-touch-icon.png` — Ícone iOS (180x180).
- `icon-192.png` — Ícone PWA (192x192).
- `icon-512.png` — Ícone PWA (512x512).
