# 🔧 Comandos Git Essenciais

## 🚀 Setup Inicial

### **Configuração global:**
```bash
# Configurar nome e email
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"

# Configurar editor padrão
git config --global core.editor "code --wait"

# Configurar aliases úteis
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.cm commit
git config --global alias.lg "log --oneline --graph --all"
```

### **Clone e setup de projeto:**
```bash
# Clone do repositório
git clone https://github.com/convert-ai/projeto.git
cd projeto

# Verificar remote
git remote -v

# Configurar upstream (se fork)
git remote add upstream https://github.com/original/projeto.git
```

## 📋 Workflow Diário

### **Sincronizar com main:**
```bash
# Ir para main
git checkout main

# Puxar últimas alterações
git pull origin main

# Verificar status
git status
```

### **Nova feature:**
```bash
# Criar e trocar para nova branch
git checkout -b feature/nova-funcionalidade

# Ou criar a partir de branch específica
git checkout -b feature/nova-funcionalidade main

# Verificar branch atual
git branch
```

### **Trabalhar com mudanças:**
```bash
# Ver arquivos modificados
git status

# Ver diferenças
git diff
git diff --staged  # mudanças já em stage

# Adicionar arquivos
git add arquivo.js
git add .  # todos os arquivos
git add -A  # todos incluindo deletados

# Commit
git commit -m "feat: adiciona nova funcionalidade"

# Commit com mais detalhes
git commit -m "feat: adiciona nova funcionalidade

- Implementa função X
- Adiciona testes
- Atualiza documentação"
```

## 🔄 Sincronização

### **Push para origin:**
```bash
# Push da branch atual
git push origin feature/nova-funcionalidade

# Push e configurar upstream
git push -u origin feature/nova-funcionalidade

# Push forçado (cuidado!)
git push --force-with-lease origin feature/nova-funcionalidade
```

### **Atualizar branch com main:**
```bash
# Método 1: Merge
git checkout feature/minha-branch
git merge main

# Método 2: Rebase (mais limpo)
git checkout feature/minha-branch
git rebase main

# Se houver conflitos no rebase:
# 1. Resolva os conflitos
# 2. git add .
# 3. git rebase --continue
```

## 🔍 Investigação e Histórico

### **Ver histórico:**
```bash
# Log básico
git log

# Log compacto
git log --oneline

# Log com graph
git log --oneline --graph --all

# Log de arquivo específico
git log -- arquivo.js

# Log com mudanças
git log -p
```

### **Buscar alterações:**
```bash
# Quem modificou linha específica
git blame arquivo.js

# Buscar por conteúdo
git grep "função"

# Buscar em commits
git log --grep="bug"

# Ver commit específico
git show commit-hash
```

## 🛠️ Correções e Ajustes

### **Desfazer mudanças:**
```bash
# Desfazer mudanças não commitadas
git checkout -- arquivo.js
git restore arquivo.js  # Git 2.23+

# Remover do stage
git reset HEAD arquivo.js
git restore --staged arquivo.js  # Git 2.23+

# Desfazer último commit (mantém mudanças)
git reset --soft HEAD~1

# Desfazer último commit (remove mudanças)
git reset --hard HEAD~1
```

### **Corrigir commits:**
```bash
# Corrigir mensagem do último commit
git commit --amend -m "nova mensagem"

# Adicionar arquivos ao último commit
git add arquivo-esquecido.js
git commit --amend --no-edit

# Reescrever histórico (cuidado!)
git rebase -i HEAD~3  # últimos 3 commits
```

## 🌿 Gerenciamento de Branches

### **Listar e limpar:**
```bash
# Listar branches
git branch  # locais
git branch -r  # remotas
git branch -a  # todas

# Deletar branch local
git branch -d feature/finalizada
git branch -D feature/forcar-delete  # força

# Deletar branch remota
git push origin --delete feature/finalizada

# Limpar branches remotas órfãs
git remote prune origin
```

### **Comparar branches:**
```bash
# Ver diferenças entre branches
git diff main..feature/minha-branch

# Ver commits que estão em uma branch mas não na outra
git log main..feature/minha-branch
git log feature/minha-branch..main
```

## 🔄 Stash (Guardar Temporariamente)

```bash
# Guardar mudanças temporariamente
git stash

# Guardar com mensagem
git stash save "trabalho em progresso"

# Listar stashes
git stash list

# Aplicar último stash
git stash pop

# Aplicar stash específico
git stash apply stash@{1}

# Deletar stash
git stash drop stash@{1}

# Limpar todos os stashes
git stash clear
```

## 🏷️ Tags e Releases

```bash
# Criar tag
git tag v1.0.0

# Tag com mensagem
git tag -a v1.0.0 -m "Versão 1.0.0"

# Push tags
git push origin v1.0.0
git push origin --tags  # todas as tags

# Listar tags
git tag
git tag -l "v1.*"

# Deletar tag
git tag -d v1.0.0
git push origin --delete v1.0.0
```

## 🚨 Comandos de Emergência

### **Quando algo deu errado:**
```bash
# Ver o que aconteceu
git reflog

# Voltar para estado anterior
git reset --hard HEAD@{2}

# Recuperar commit "perdido"
git cherry-pick commit-hash

# Criar branch de backup
git branch backup-branch

# Limpar working directory
git clean -fd
```

### **Resolver conflitos:**
```bash
# Durante merge/rebase com conflitos:
# 1. Editar arquivos conflitantes
# 2. Remover markers: <<<<<<< ======= >>>>>>>
# 3. Adicionar arquivos resolvidos
git add arquivo-resolvido.js

# Continuar merge
git commit

# Continuar rebase
git rebase --continue

# Abortar operação
git merge --abort
git rebase --abort
```

## 📊 Aliases Úteis

```bash
# Adicionar no ~/.gitconfig ou via comando
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.cm commit
git config --global alias.lg "log --oneline --graph --all"
git config --global alias.unstage "reset HEAD --"
git config --global alias.last "log -1 HEAD"
git config --global alias.visual "!gitk"
```

## 🔧 Configurações Avançadas

```bash
# Configurar VS Code como merge tool
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait $MERGED'

# Configurar linha endings
git config --global core.autocrlf true  # Windows
git config --global core.autocrlf input  # Mac/Linux

# Ignorar mudanças de permissão
git config --global core.filemode false

# Configurar push padrão
git config --global push.default simple
```

---

*Mantenha este guia sempre atualizado com novos comandos úteis!*