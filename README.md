# Mentorix (v10)

Aplicativo web (PWA) para registro e análise de tempo de estudo com login obrigatório e sincronização na nuvem (Firebase).

## Novidades da v10
- **Esqueci minha senha & verificação de e-mail:** Recuperação de senha na tela de login, selo de e-mail verificado e reenvio de verificação.
- **Alterar senha & desvincular provedores:** Troca de senha diretamente em Configurações e remoção de métodos vinculados (protegendo o último método ativo).
- **Bloqueio rápido por PIN de 4 dígitos:** Hash SHA-256 via Web Crypto API, solicitação automática ao reabrir o app.
- **Zona de Perigo:** Opções para zerar o histórico de estudos ou excluir a conta permanentemente (com dupla confirmação).
- **Preferências centralizadas:** Pomodoro padrão, simulado padrão, início da semana (segunda/domingo) e notificações push do navegador.
- **Status de sincronização & fila offline:** Horário do último sync na nuvem e aviso de alterações pendentes.
- **Lembrete configurável de backup JSON:** A cada 7, 15, 30 dias ou desativado.

## Arquivos do Repositório
- `index.html` — Aplicação principal (v10).
- `manifest.json` — Manifesto PWA.
- `sw.js` — Service Worker (`mentorix-cache-v9`).
- `logo-fox.png` — Mascote oficial.
- `apple-touch-icon.png` — Ícone iOS (180x180).
- `icon-192.png` — Ícone PWA (192x192).
- `icon-512.png` — Ícone PWA (512x512).
