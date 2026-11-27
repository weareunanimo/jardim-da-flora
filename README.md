# Jardim da Flora

Jogo de 2 minutos para conhecer a STXBP1. Site estático em um único arquivo (`index.html`), sem build e sem dependências, além das fontes do Google Fonts.

## Publicação automática por FTP

A cada push na branch `main`, o GitHub Actions envia o `index.html` para a hospedagem (`.github/workflows/deploy.yml`).

Secrets necessários (Settings > Secrets and variables > Actions):

- `FTP_SERVER`: endereço do servidor FTP, por exemplo `ftp.seudominio.com.br`
- `FTP_USERNAME`: usuário do FTP
- `FTP_PASSWORD`: senha do FTP
- `FTP_DIR`: pasta de destino no servidor, por exemplo `public_html/jardim/` (com barra no final)
