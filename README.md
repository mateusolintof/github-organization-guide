# 🏢 Guia de Organização GitHub - Convert

> Passo a passo completo para estruturar projetos pessoais e empresariais

## 📊 **SITUAÇÃO ATUAL**

### ✅ **Já Criado:**
- 🤖 `convert-prompts` - Biblioteca de prompts organizados
- 🧪 `personal-experiments` - Experimentos pessoais  
- 🚀 `portfolio` - Portfolio profissional
- 📖 `github-organization-guide` - Este guia

### 🔄 **Existente (para migrar):**
- `convert_site` → `convert-ai/convert-site`
- `convert_briefing` → `convert-ai/convert-briefing`
- `projeto_spk` → `convert-ai/convert-sdr-agent`
- `ConvertAI` (privado) → `convert-ai/convert-projects`

---

## 🎯 **ESTRUTURA FINAL DESEJADA**

### 🏢 **Organização Convert (`github.com/convert-ai/`)**
```
convert-ai/
├── convert-site          # Site institucional
├── convert-briefing      # Sistema de briefing
├── convert-sdr-agent     # Agente SDR (ex: projeto_spk)
├── convert-projects      # Projetos internos (ex: ConvertAI)
├── convert-prompts       # Biblioteca de prompts
├── convert-docs          # Documentação geral
└── convert-templates     # Templates reutilizáveis
```

### 👤 **Perfil Pessoal (`github.com/mateusolintof/`)**
```
mateusolintof/
├── portfolio             # ✅ Portfolio pessoal
├── personal-experiments  # ✅ Experimentos e testes
├── learning-projects     # Projetos de estudo
└── github-organization-guide # ✅ Este guia
```

---

## 📋 **PASSO A PASSO IMPLEMENTAÇÃO**

### **Fase 1: Criar Organização Convert**

1. **Acesse:** https://github.com/organizations/new

2. **Configurações recomendadas:**
   ```
   Organization name: convert-ai
   Contact email: [email da Convert]
   This organization belongs to: My personal account (ou empresa)
   ```

3. **Configurações iniciais:**
   - ✅ Allow members to create repositories
   - ✅ Allow members to create teams
   - ❌ Require two-factor authentication

### **Fase 2: Transferir Repositórios**

**Para cada repo da Convert:**

1. **Acesse** o repositório (ex: `convert_site`)
2. **Settings** → **General** → **Transfer ownership**
3. **Digite:** `convert-ai` (nome da organização)
4. **Confirme** a transferência

**Lista de transferências:**
- [ ] `convert_site` → `convert-ai/convert-site`
- [ ] `convert_briefing` → `convert-ai/convert-briefing`  
- [ ] `projeto_spk` → `convert-ai/convert-sdr-agent`
- [ ] `ConvertAI` → `convert-ai/convert-projects`

### **Fase 3: Reorganizar Nomenclatura**

Após transferir, **renomear** os repositórios:

```bash
# No GitHub, em cada repo: Settings → General → Repository name
convert_site → convert-site
convert_briefing → convert-briefing
projeto_spk → convert-sdr-agent
ConvertAI → convert-projects
```

### **Fase 4: Mover Biblioteca de Prompts**

```bash
# Transferir convert-prompts para a organização
mateusolintof/convert-prompts → convert-ai/convert-prompts
```

---

## 🔧 **CONFIGURAÇÕES RECOMENDADAS**

### **Organização Convert:**

**Branch Protection (para repos principais):**
```
Settings → Branches → Add rule
- Branch name pattern: main
- ✅ Require pull request reviews
- ✅ Require status checks
- ✅ Include administrators
```

**Teams sugeridos:**
- `admins` - Acesso total
- `developers` - Develop + Write
- `collaborators` - Read only

### **Templates de Issues/PR:**

**`.github/ISSUE_TEMPLATE/bug_report.md`**
```markdown
**Descreva o bug**
[Descrição clara do problema]

**Passos para reproduzir**
1. Faça X
2. Clique em Y
3. Veja o erro

**Comportamento esperado**
[O que deveria acontecer]

**Screenshots**
[Se aplicável]

**Ambiente**
- OS: [Windows/Mac/Linux]
- Browser: [Chrome/Firefox/Safari]
- Versão: [ex: 22]
```

---

## 📦 **FLUXO DE TRABALHO RECOMENDADO**

### **Para novos projetos Convert:**

1. **Criar** repo direto na organização `convert-ai`
2. **Nomenclatura:** `convert-[nome-descritivo]`
3. **README** seguindo template padrão
4. **Branch** `main` protegida
5. **Issues/Projects** para organização

### **Para projetos pessoais:**

1. **Criar** no perfil `mateusolintof`
2. **Usar** prefixos: `learn-`, `experiment-`, `tool-`
3. **Documentar** no README o propósito
4. **Tags** para versioning

### **Git Flow simplificado:**

```bash
# Clone
git clone https://github.com/convert-ai/convert-site.git
cd convert-site

# Nova feature
git checkout -b feature/nova-funcionalidade
# [trabalho aqui]
git add .
git commit -m \"feat: adiciona nova funcionalidade\"
git push origin feature/nova-funcionalidade

# Pull request no GitHub
# Merge após review
```

---

## 🎯 **PRÓXIMAS AÇÕES**

### **Imediato (hoje):**
- [ ] Criar organização `convert-ai`
- [ ] Transferir `convert_site`
- [ ] Transferir `convert_briefing`
- [ ] Renomear repositórios

### **Esta semana:**
- [ ] Transferir todos os repos
- [ ] Configurar teams e permissões
- [ ] Criar templates de issues
- [ ] Documentar processos

### **Futuro:**
- [ ] CI/CD com GitHub Actions
- [ ] Automações com bots
- [ ] Integração com ferramentas Convert
- [ ] Backup automatizado

---

## 📞 **SUPORTE**

**Se precisar de ajuda:**
1. **Documentação GitHub:** https://docs.github.com
2. **Este guia:** Sempre atualizado
3. **Claude:** Para dúvidas específicas
4. **GitHub Support:** Para problemas técnicos

---

*Guia criado em: 15/08/2025*  
*Última atualização: 15/08/2025*  
*Versão: 1.0*