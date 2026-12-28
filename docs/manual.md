# Manual do Site — Auto Fish Albion

## Estrutura do Projeto
- `index.html`: Página de vendas principal.
- `favicon.svg`: Ícone (favicon) temático do site.
- `AUTO FISHING ALBION.mp4`: Vídeo de demonstração exibido na seção **"Veja a Relíquia em Ação"**.
- `vercel.json`: Configuração de hospedagem estática e cache de vídeo para a Vercel.
- `.gitignore`: Arquivos e pastas ignorados no controle de versão e deploy.
- `server.js`: Servidor local Node.js (com suporte a streaming `Range` para o vídeo `.mp4`).
- `package.json`: Configuração e script de inicialização (`npm start`).

## Como Configurar o Contato do Telegram
1. Abra o arquivo `index.html`.
2. Procure pela constante `TELEGRAM_CONTATO` (próximo ao final do arquivo, na seção `<script>`).
3. Atualmente está configurada para `https://t.me/AutofishAlbion_bot`, mas aceita link completo (`https://t.me/...`), `@usuário` ou número com DDI + DDD (ex: `"+5511999999999"`).
4. Todos os botões de compra e contato do site serão atualizados automaticamente.

## Como Executar Localmente
No terminal, dentro da pasta do projeto:

```bash
npm start
```

Depois acesse no navegador: `http://127.0.0.1:3000`.

## Como Subir na Vercel
O projeto está pronto para hospedagem estática na Vercel (sem necessidade de etapa de build):

1. **Via GitHub (recomendado)**:
   - Suba esta pasta para um repositório no GitHub.
   - Na Vercel, clique em **Add New Project** e importe o repositório.
   - Mantenha **Framework Preset** como `Other` (o `vercel.json` já define `outputDirectory: "."` e `buildCommand: ""`).
   - Clique em **Deploy**.

2. **Via Vercel CLI**:
   - Instale a CLI (`npm i -g vercel`) e execute `vercel` na raiz do projeto.
