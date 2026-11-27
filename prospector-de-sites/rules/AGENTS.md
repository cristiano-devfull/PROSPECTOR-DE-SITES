# Diretrizes do Prospector de Sites & GMB

1. **Pasta de Trabalho Fixa**:
   A pasta oficial de dados do prospector é `~/Projetos_/prospector-clientes/`.
   - `prospector-config.json` vive nesta pasta.
   - Os sites gerados residem em `~/Projetos_/prospector-clientes/sites/[slug]/`.
   - O banco do CRM vive em `~/Projetos_/prospector-clientes/prospector.db`.
   - O arquivo de leads vive em `~/Projetos_/prospector-clientes/leads.md`.
   - GMB em `~/Projetos_/prospector-clientes/gmb/`.

2. **Segurança de Credenciais e Chaves**:
   - NUNCA exiba, imprima ou transfira chaves SSH ou senhas.
   - Apenas referencie caminhos locais (ex.: `~/.ssh/ssh-key-2026-05-06.key`).
   - Não salve chaves ou senhas em commits ou no chat.

3. **Deploy Seguro na VPS Oracle**:
   - Usar `rsync` via SSH com chave privada e porta padrão.
   - SEMPRE excluir arquivos de edição (`*-editor.html`) e arquivos de sistema (`.DS_Store`) ao publicar.
   - URL pública base: `https://r2csolucoes.com.br/clientes/[slug]/`.

4. **Navegador e Automação**:
   - Para buscas no Google Maps e extração de sites, preferir o subagente browser ou scripts locais em `scripts/` com Node/Playwright.
