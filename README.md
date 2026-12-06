# Açaví — Açaí Premium

E-commerce de açaí delivery com checkout Mercado Pago, cálculo de frete por distância (CEP), painel admin completo.

## Estrutura

```
├── index.html           # Frontend completo (HTML + CSS + JS modular)
├── api/
│   ├── checkout.js      # Serverless function: cria preferência Mercado Pago
│   └── frete.js         # Serverless function: calcula frete por CEP/distância
├── vercel.json          # Configuração de deploy Vercel
└── README.md            # Este arquivo
```

## Deploy no Vercel

### 1. Preparar o repositório

```bash
# Inicializar git (se não tiver)
git init
git add .
git commit -m "Deploy Açaví"
```

### 2. Conectar ao Vercel

1. Acesse [vercel.com](https://vercel.com) e importe o repositório
2. O Vercel detectará automaticamente a configuração (`vercel.json`)
3. **Não precisa build command** — é um site estático + serverless functions

### 3. Variáveis de Ambiente (OBRIGATÓRIAS)

No painel do Vercel → Settings → Environment Variables, adicione:

| Nome | Valor | Descrição |
|------|-------|-----------|
| `MP_ACCESS_TOKEN` | `APP_USR-xxxxx` ou `TEST-xxxxx` | Access Token do Mercado Pago (produção ou sandbox) |
| `SITE_URL` | `https://seu-dominio.vercel.app` | URL do site (usada nos back_urls do checkout) |
| `AWESOMEAPI_KEY` | *(opcional)* | Chave gratuita da AwesomeAPI para consultas de CEP (100k/mês) |

### 4. Firebase

O projeto usa **Firestore com leitura pública** (sem autenticação no backend). Configure:

1. No Firebase Console → Firestore → Regras:
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Leitura pública para produtos, complementos, config, cupons
    match /{collection}/{document} {
      allow read: if true;
      // Escrita só autenticada (admin loga no frontend)
      allow write: if request.auth != null;
    }
  }
}
```

2. Collections necessárias (criadas automaticamente no primeiro acesso):
   - `produtos` — { nome, tipo, variantes[], preco, precoAnt, descricao, imgUrl, maxComplementos, esgotado, ordem }
   - `complementos` — { nome, descricao, preco, precoAnt, imgUrl, ordem }
   - `cupons` — { codigo, tipo: 'percent'|'fixed', valor, minimo, ativo }
   - `config/site` — { pixChave, horario, banner, logoUrl, sharing, zonas[], frete{} }

### 5. Mercado Pago

1. Crie aplicação em [developers.mercadopago.com](https://developers.mercadopago.com)
2. Gere **Access Token** (produção: `APP_USR-...` / teste: `TEST-...`)
3. Configure **Webhook** (opcional): `https://seu-dominio.vercel.app/api/checkout` para receber notificações de pagamento

### 6. Deploy

```bash
# Push para GitHub/GitLab/Bitbucket
git push origin main

# Vercel fará deploy automático
```

## Funcionalidades

### Frontend (index.html)
- ✅ Cardápio com variantes de tamanho (ex: 300ml, 500ml, 750ml, 1L)
- ✅ Complementos com limite grátis por produto
- ✅ Adicionais do produto (morango, leite condensado, granola...)
- ✅ Cupom de desconto (% ou valor fixo, com mínimo)
- ✅ Frete por CEP (distância real via OSRM + Nominatim)
- ✅ Fallback: frete por regiões (zonas) se CEP desativado
- ✅ PIX (QR Code + copia-e-cola + chave)
- ✅ Cartão (Mercado Pago Checkout Pro)
- ✅ Agendamento de pedido quando loja fechada
- ✅ Horário de funcionamento automático (banner + bloqueio)
- ✅ Banner promocional configurável
- ✅ Open Graph / WhatsApp preview customizável
- ✅ Modo admin completo (login Firebase Auth)

### Admin (dentro do index.html, botão ⚙️)
- ✅ Produtos: CRUD inline + upload imagem Cloudinary
- ✅ Complementos: CRUD inline + upload imagem
- ✅ Cupons: criar/listar/deletar
- ✅ Frete por distância: CEP da loja, coordenadas, faixas de km
- ✅ Zonas de entrega (modo antigo): nome, taxa, frete grátis
- ✅ Horário: dias da semana, abre/fecha, forçar fechado
- ✅ Banner promo: texto, cor, ativo/inativo
- ✅ PIX: chave
- ✅ Compartilhamento: título, descrição, URL, imagem (logo)
- ✅ Backup JSON completo do cardápio

### API (serverless functions)
- `/api/checkout` — POST: valida pedido, recalcula total no servidor, cria preferência MP
- `/api/frete?cep=XXXXX` — GET: calcula frete por distância, retorna cotação assinada (HMAC)

## Desenvolvimento Local

```bash
# Instalar Vercel CLI
npm i -g vercel

# Rodar localmente (precisa das env vars no .env)
vercel dev
```

Crie `.env` na raiz:
```
MP_ACCESS_TOKEN=TEST-xxxxx
SITE_URL=http://localhost:3000
AWESOMEAPI_KEY=sua_chave_opcional
```

## Testes Rápidos

- **Verificar leitura Firestore**: `https://seu-site.vercel.app/api/checkout?verificar=1`
- **Testar frete**: `https://seu-site.vercel.app/api/frete?cep=33202506&debug=1`
- **Modo admin**: Clique em ⚙️ no topo → login com e-mail/senha do Firebase Auth

## Estrutura de Dados (Firestore)

### Produto Simples
```json
{
  "tipo": "simples",
  "nome": "Açaí Premium",
  "titulo": "500ml",
  "tamanho": "500ml",
  "preco": 18.99,
  "precoAnt": 24.99,
  "descricao": "Cremoso, gelado...",
  "imgUrl": "https://res.cloudinary.com/...",
  "maxComplementos": 2,
  "adicionais": [
    { "nome": "Morango", "preco": 3.00, "precoAnt": 0 }
  ],
  "esgotado": false,
  "ordem": 1
}
```

### Produto com Variantes
```json
{
  "tipo": "variantes",
  "nome": "Açaí Premium",
  "titulo": "Açaí Premium",
  "variantes": [
    { "id": "v1", "tamanho": "300ml", "preco": 13.99, "precoAnt": 19.99 },
    { "id": "v2", "tamanho": "500ml", "preco": 18.99, "precoAnt": 24.99 }
  ],
  "maxComplementos": 2,
  "adicionais": [...],
  "esgotado": false,
  "ordem": 1
}
```

## Troubleshooting

| Problema | Solução |
|----------|---------|
| "MP_ACCESS_TOKEN não configurado" | Adicione a env var no Vercel |
| Frete não calcula | Verifique `AWESOMEAPI_KEY` ou aguarde cache (6h) |
| Imagens não carregam | Verifique `CLOUDINARY_CLOUD` e `CLOUDINARY_PRESET` no index.html |
| Login admin falha | Configure Firebase Auth (Email/Password) e use usuário autorizado |
| CORS error no fetch | APIs Vercel já incluem CORS; verifique se está chamando `/api/...` |

## Licença

Projeto privado — Açaví Açaí Premium.