# Mentorix (v9)

Aplicativo web (PWA) para registro e análise de tempo de estudo com login obrigatório e sincronização na nuvem (Firebase).

## Funcionalidades Principais
- **Acesso Autenticado (Obrigatório):** Login via Google, E-mail/Senha ou Telefone (SMS), sem modo anônimo.
- **Saída Automática por Inatividade:** Encerra a sessão após o período configurado sem uso (padrão: 7 dias; configurável de 1 hora a 30 dias). Cronômetros ativos preservam a sessão.
- **Aba Configurações (no rodapé da barra lateral):** Gerencie modo escuro, som/vibração dos temporizadores, tempo de inatividade, vinculação de múltiplos métodos de login (Google, E-mail/Senha, Telefone), troca de conta, saída do aplicativo, backup JSON, sincronização manual e limpeza de cache PWA.
- **3 Modos de Estudo:** Livre (Manual), Regressivo (Meta) e Pomodoro configurável, além de Modo Foco Total (Zen) e sessão manual.
- **Estatísticas Interativas:** Filtros de período, gráfico de rosca com *drill-down* por subassunto, barras diárias, exportação CSV e relatório para impressão/PDF.
- **Simulados, Edital Verticalizado, Anotações/Post-its, Ofensiva e Metas.**

## Arquivos do Repositório
- `index.html` — Aplicação principal.
- `manifest.json` — Manifesto PWA.
- `sw.js` — Service Worker (`mentorix-cache-v8`).
- `logo-fox.png` — Mascote oficial.
- `apple-touch-icon.png` — Ícone iOS (180x180).
- `icon-192.png` — Ícone PWA (192x192).
- `icon-512.png` — Ícone PWA (512x512).
