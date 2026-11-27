---
name: deploy-vps
description: Esta skill deve ser usada ao publicar páginas e previews GMB na VPS Oracle Cloud (Nginx + Traefik) — upload via rsync sobre SSH, criação de pastas por cliente, verificação da URL pública com HTTPS. Acione quando o usuário disser "publicar", "subir o site", "colocar no ar", "deploy", "vps" ou executar a publicação de páginas.
---

# Deploy na VPS Oracle Cloud

Publica cada página de cliente em `~/clientes-prospector/[slug]/index.html` na VPS, acessível publicamente via HTTPS em `https://[dominio]/clientes/[slug]/`.

## Credenciais & Configuração
Obter de `~/Projetos_/prospector-clientes/prospector-config.json` (chave `vps`):
- `ip`: IP público da VPS (ex: `163.176.189.158`)
- `usuario`: Usuário SSH (`ubuntu`)
- `chave_ssh`: Caminho local da chave privada (ex: `~/.ssh/ssh-key-2026-05-06.key`)
- `dominio`: Domínio do Traefik (`r2csolucoes.com.br`)
- `pasta_remota`: Diretório base na VPS (padrão `~/clientes-prospector`)

> [!SECURITY]
> A chave SSH NUNCA é exibida em texto claro ou commitada — utilize somente o caminho do arquivo no parâmetro `-i` do SSH/rsync.

## Pré-requisito na VPS
Container Docker `clientes-prospector` rodando na VPS com volume apontado para `~/clientes-prospector` e conectado à rede do Traefik:
```yaml
  clientes-prospector:
    image: nginx:alpine
    container_name: clientes-prospector
    restart: unless-stopped
    volumes:
      - ~/clientes-prospector:/usr/share/nginx/html/clientes:ro
    networks:
      - r2c-network
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.clientes.rule=Host(`r2csolucoes.com.br`) && PathPrefix(`/clientes`)"
      - "traefik.http.routers.clientes.entrypoints=websecure"
      - "traefik.http.routers.clientes.tls.certresolver=letsencrypt"
      - "traefik.http.services.clientes.loadbalancer.server.port=80"
```

## Publicação via rsync

Para cada site em `~/Projetos_/prospector-clientes/sites/[slug]/`:

```bash
rsync -avz --delete \
  --exclude '*-editor.html' \
  --exclude '.DS_Store' \
  -e "ssh -i ~/.ssh/ssh-key-2026-05-06.key -o ConnectTimeout=15" \
  ~/Projetos_/prospector-clientes/sites/[slug]/ \
  ubuntu@163.176.189.158:~/clientes-prospector/[slug]/
```

> **Atenção à barra final (`/`)**: Garante que o conteúdo vá diretamente para dentro da pasta remota do cliente, evitando subpastas duplicadas.

### Publicação de Previews GMB
Para cada preview em `~/Projetos_/prospector-clientes/gmb/preview-[slug].html`:

```bash
ssh -i ~/.ssh/ssh-key-2026-05-06.key ubuntu@163.176.189.158 "mkdir -p ~/clientes-prospector/[slug]-gmb"
rsync -avz \
  -e "ssh -i ~/.ssh/ssh-key-2026-05-06.key" \
  ~/Projetos_/prospector-clientes/gmb/preview-[slug].html \
  ubuntu@163.176.189.158:~/clientes-prospector/[slug]-gmb/index.html
```

## Verificação Obrigatória (HTTPS)

Após a cópia, validar que a URL retorna HTTP 200:
```bash
curl -sS -o /dev/null -w "%{http_code}" "https://r2csolucoes.com.br/clientes/[slug]/"
```

Se retornar `200`, a publicação está concluída e validada. Caso contrário, verificar se o container `clientes-prospector` está ativo na VPS.
