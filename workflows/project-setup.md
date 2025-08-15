# 🛠️ Setup de Novo Projeto

## 📋 Checklist Inicial

### **Antes de começar:**
- [ ] Definir se é projeto Convert (organização) ou pessoal
- [ ] Escolher nome seguindo convenções
- [ ] Verificar se já existe repo similar

### **Criação do repositório:**
- [ ] Criar repo no local correto (convert-ai/ ou mateusolintof/)
- [ ] Adicionar descrição clara
- [ ] Configurar visibilidade (público/privado)
- [ ] Inicializar com README
- [ ] Adicionar .gitignore apropriado
- [ ] Escolher licença (se aplicável)

### **Configuração inicial:**
- [ ] Clonar repositório localmente
- [ ] Configurar estrutura de pastas
- [ ] Criar README usando template
- [ ] Configurar branch protection rules
- [ ] Adicionar templates de issue/PR

## 🏗️ Estrutura de Pastas

### **Projeto Web:**
```
projeto/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── workflows/
│   └── PULL_REQUEST_TEMPLATE.md
├── docs/
├── src/
│   ├── components/
│   ├── pages/
│   ├── styles/
│   └── utils/
├── public/
├── tests/
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

### **Projeto API:**
```
api-projeto/
├── .github/
├── docs/
├── src/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   └── utils/
├── tests/
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

## 🔧 Comandos Essenciais

### **Setup inicial:**
```bash
# Clone e setup
git clone https://github.com/convert-ai/novo-projeto.git
cd novo-projeto
npm init -y

# Gitignore padrão
echo "node_modules/
.env
.DS_Store
dist/
build/" > .gitignore

# Primeiro commit
git add .
git commit -m "feat: configuração inicial do projeto"
git push origin main
```

### **Branch protection:**
```bash
# Via GitHub CLI (se instalado)
gh api repos/convert-ai/novo-projeto/branches/main/protection \
  --method PUT \
  --field required_status_checks='{"strict":true,"contexts":[]}' \
  --field enforce_admins=true \
  --field required_pull_request_reviews='{"required_approving_review_count":1}'
```

## 📝 Templates Rápidos

### **.env.example:**
```env
# API Configuration
API_URL=http://localhost:3000
API_KEY=your_api_key_here

# Database
DATABASE_URL=your_database_url

# External Services
SERVICE_API_KEY=your_service_key

# Environment
NODE_ENV=development
PORT=3000
```

### **package.json scripts:**
```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "lint": "eslint . --ext .js,.jsx,.ts,.tsx",
    "lint:fix": "eslint . --ext .js,.jsx,.ts,.tsx --fix",
    "format": "prettier --write ."
  }
}
```

## 🔄 Workflow de Desenvolvimento

### **Feature branch:**
```bash
# Nova feature
git checkout -b feature/nome-da-feature

# Trabalho aqui...
git add .
git commit -m "feat: implementa nova funcionalidade"
git push origin feature/nome-da-feature

# Criar PR no GitHub
# Após aprovação e merge:
git checkout main
git pull origin main
git branch -d feature/nome-da-feature
```

### **Hotfix:**
```bash
# Correção urgente
git checkout -b hotfix/corrige-bug-critico

# Correção...
git add .
git commit -m "fix: corrige bug crítico em produção"
git push origin hotfix/corrige-bug-critico

# PR prioritário
```

## 📊 Configurações GitHub

### **Branch Protection Rules:**
- ✅ Require pull request reviews before merging
- ✅ Require status checks to pass
- ✅ Require branches to be up to date
- ✅ Include administrators
- ❌ Allow force pushes
- ❌ Allow deletions

### **Auto-merge settings:**
- ✅ Allow auto-merge
- ✅ Automatically delete head branches

### **Labels padrão:**
- `bug` - Algo não está funcionando
- `enhancement` - Nova feature ou request
- `documentation` - Melhorias na documentação
- `good first issue` - Bom para newcomers
- `help wanted` - Ajuda extra é desejada
- `priority: high` - Alta prioridade
- `priority: low` - Baixa prioridade
- `status: in progress` - Em desenvolvimento
- `status: needs review` - Precisa de revisão

## 🚀 Deploy Automático

### **Vercel (exemplo):**
```yaml
# .github/workflows/deploy.yml
name: Deploy to Vercel

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Setup Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '18'
      - name: Install dependencies
        run: npm ci
      - name: Build
        run: npm run build
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v20
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.ORG_ID }}
          vercel-project-id: ${{ secrets.PROJECT_ID }}
```

---

*Sempre manter este workflow atualizado com as melhores práticas!*