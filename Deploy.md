# 🚀 Instruções de Deploy

Esta página documenta o processo completo de deploy do LM Conciliation.

---

## Visão Geral da Infraestrutura

| Componente | Serviço AWS | Endereço |
|------------|-------------|----------|
| Frontend | S3 + CloudFront | https://d1tbkb02om326z.cloudfront.net |
| Backend | EC2 + Nginx | https://lm-conciliation.duckdns.org |
| Banco de Dados | PostgreSQL (EC2) | localhost:5432 |
| SSL Backend | Let's Encrypt | Auto-renovação |
| SSL Frontend | CloudFront | Gerenciado AWS |
| DNS | DuckDNS | Gratuito |

---

## Pré-requisitos

- Conta AWS com Free Tier
- Conta GitHub
- Conta DuckDNS (gratuita)
- AWS CLI configurado localmente
- Chave SSH para EC2

---

## 1. Deploy do Backend (EC2)

### 1.1 Criar Instância EC2

1. Acesse AWS Console → EC2 → Launch Instance
2. Configure:
   - **Nome:** lm-conciliation-backend
   - **AMI:** Ubuntu 22.04 LTS
   - **Tipo:** t2.micro (Free Tier)
   - **Key pair:** Criar nova ou usar existente
   - **Security Group:**
     - SSH (22) - Seu IP
     - HTTP (80) - Anywhere
     - HTTPS (443) - Anywhere

### 1.2 Configurar Servidor

```bash
# Conectar via SSH
ssh -i "sua-chave.pem" ubuntu@SEU_IP_EC2

# Atualizar sistema
sudo apt update && sudo apt upgrade -y

# Instalar dependências
sudo apt install -y python3.10 python3.10-venv python3-pip postgresql postgresql-contrib nginx git
```

### 1.3 Configurar PostgreSQL

```bash
sudo -u postgres psql
CREATE DATABASE lm_conciliation;
CREATE USER lm_user WITH PASSWORD 'sua_senha_segura';
GRANT ALL PRIVILEGES ON DATABASE lm_conciliation TO lm_user;
\q
```

### 1.4 Clonar e Configurar Aplicação

```bash
cd ~
git clone https://github.com/seu-usuario/lm-conciliation.git
cd lm-conciliation/backend

python3.10 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 1.5 Criar arquivo .env

```env
DATABASE_URL=postgresql://lm_user:sua_senha_segura@localhost:5432/lm_conciliation
SECRET_KEY=sua-chave-secreta-muito-longa-e-aleatoria
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=1440
SENDGRID_API_KEY=SG.xxx
SENDER_EMAIL=noreply@lmconciliation.com
SENDER_NAME=LM Conciliation
FRONTEND_URL=https://d1tbkb02om326z.cloudfront.net
BACKEND_URL=https://lm-conciliation.duckdns.org
```

### 1.6 Executar Migrations

```bash
alembic upgrade head
```

### 1.7 Criar Serviço Systemd

```bash
sudo nano /etc/systemd/system/lm-conciliation.service
```

Conteúdo:

```ini
[Unit]
Description=LM Conciliation Backend
After=network.target

[Service]
User=ubuntu
Group=ubuntu
WorkingDirectory=/home/ubuntu/lm-conciliation/backend
Environment="PATH=/home/ubuntu/lm-conciliation/backend/venv/bin"
ExecStart=/home/ubuntu/lm-conciliation/backend/venv/bin/uvicorn app.main:app --host 127.0.0.1 --port 8000
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable lm-conciliation
sudo systemctl start lm-conciliation
```

### 1.8 Configurar Nginx

```bash
sudo nano /etc/nginx/sites-available/lm-conciliation
```

Conteúdo:

```nginx
server {
    listen 80;
    server_name lm-conciliation.duckdns.org;

    client_max_body_size 100M;
    client_body_timeout 600s;
    client_header_timeout 600s;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        proxy_connect_timeout 600s;
        proxy_send_timeout 600s;
        proxy_read_timeout 600s;
        proxy_buffering off;
        proxy_request_buffering off;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/lm-conciliation /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

### 1.9 Configurar DNS (DuckDNS)

1. Acesse https://www.duckdns.org
2. Faça login com Google/GitHub
3. Crie subdomínio: `lm-conciliation`
4. Aponte para IP do EC2

### 1.10 Configurar SSL (Let's Encrypt)

```bash
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d lm-conciliation.duckdns.org
```

---

## 2. Deploy do Frontend (S3 + CloudFront)

### 2.1 Criar Bucket S3

1. AWS Console → S3 → Create bucket
2. Nome: `lm-conciliation-frontend`
3. Região: `sa-east-1`
4. Desmarcar "Block Public Access"

### 2.2 Ativar Static Website Hosting

- Properties → Static website hosting → Enable
- Index document: `index.html`
- Error document: `index.html`

### 2.3 Bucket Policy

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::lm-conciliation-frontend/*"
        }
    ]
}
```

### 2.4 Build e Upload

```bash
cd frontend
echo "VITE_API_URL=https://lm-conciliation.duckdns.org" > .env.production
npm run build
aws s3 sync dist/ s3://lm-conciliation-frontend --delete
```

### 2.5 Criar CloudFront Distribution

1. AWS Console → CloudFront → Create distribution
2. Origin: `lm-conciliation-frontend.s3-website-sa-east-1.amazonaws.com`
3. Viewer protocol: Redirect HTTP to HTTPS
4. Default root object: `index.html`
5. Error pages: 403 e 404 → /index.html (200)

---

## 3. CI/CD (GitHub Actions)

### 3.1 Secrets Necessários

| Secret | Valor |
|--------|-------|
| EC2_HOST | IP do EC2 |
| EC2_SSH_KEY | Conteúdo da chave .pem |
| AWS_ACCESS_KEY_ID | Access Key IAM |
| AWS_SECRET_ACCESS_KEY | Secret Key IAM |
| VITE_API_URL | https://lm-conciliation.duckdns.org |
| CLOUDFRONT_DISTRIBUTION_ID | ID da distribuição |

### 3.2 Pipeline Automático

O deploy é acionado em cada push na branch `main`:

1. Executa testes backend (pytest)
2. Executa testes frontend (vitest)
3. Análise SonarCloud
4. Build frontend
5. Deploy backend via SSH
6. Deploy frontend para S3
7. Invalidar cache CloudFront

---

## 4. Comandos Úteis

```bash
# Ver logs do backend
sudo journalctl -u lm-conciliation -f

# Reiniciar backend
sudo systemctl restart lm-conciliation

# Ver status do Nginx
sudo systemctl status nginx

# Renovar certificado SSL
sudo certbot renew

# Invalidar cache CloudFront
aws cloudfront create-invalidation --distribution-id SEU_ID --paths "/*"
```

---

## 5. Troubleshooting

### Erro 502 Bad Gateway
```bash
sudo systemctl status lm-conciliation
sudo journalctl -u lm-conciliation -n 50
```

### Erro de CORS
Verificar `FRONTEND_URL` no `.env` do backend.

### SSL não renova
```bash
sudo certbot renew --dry-run
```

### Frontend não atualiza
```bash
aws cloudfront create-invalidation --distribution-id SEU_ID --paths "/*"
```

---

## 6. Custos Estimados

| Serviço | Free Tier | Após Free Tier |
|---------|-----------|----------------|
| EC2 t2.micro | 750h/mês (1 ano) | ~$8/mês |
| S3 | 5GB | ~$0.023/GB |
| CloudFront | 1TB/mês | ~$0.085/GB |
| **Total** | **$0** | **~$10-15/mês** |

---

## 7. Monitoramento e Observabilidade

O sistema utiliza **UptimeRobot** para monitoramento de disponibilidade e health check.

### 7.1 Monitores Configurados

| Monitor | URL | Tipo | Intervalo |
|---------|-----|------|-----------|
| Backend API | https://lm-conciliation.duckdns.org/health | HTTP | 5 min |
| Frontend | https://d1tbkb02om326z.cloudfront.net | HTTP | 5 min |

### 7.2 Funcionalidades

- ✅ **Monitoramento 24/7** - Verificação contínua de disponibilidade
- ✅ **Alertas por email** - Notificação em caso de queda
- ✅ **Dashboard de status** - Visualização do uptime
- ✅ **Histórico de incidentes** - Registro de quedas e tempo de resposta

### 7.3 Health Check Endpoint

O backend expõe um endpoint de health check:

```
GET /health
```

Resposta:
```json
{
  "status": "online",
  "message": "LM Conciliation API",
  "version": "1.0.0"
}
```

### 7.4 Métricas de SLA

| Métrica | Meta |
|---------|------|
| Uptime | 99% |
| Tempo de resposta | < 200ms |
| Tempo de recuperação | < 5 min |

### 7.5 Dashboard UptimeRobot

Acesse o dashboard de monitoramento em: https://uptimerobot.com

<img width="1920" height="983" alt="image" src="https://github.com/user-attachments/assets/0dbbbf71-8ff1-4f6f-844f-bd5e50b5b05c" />
