# Comandos Básicos do Git

Este guia apresenta os comandos básicos do Git utilizados no projeto.  
O Git é usado apenas como **controle de versão**, sem dependência de GitHub ou plataformas similares.

---

## Inicialização e Configuração

`git init`  
Inicializa um novo repositório Git no diretório atual.

`git clone ENDERECO_DO_REPOSITORIO`  
Clona um repositório existente para a máquina local.

`git config --global user.name "Seu Nome"`  
Define o nome do usuário que aparecerá nos commits.

`git config --global user.email "seu@email.com"`  
Define o e-mail do usuário que aparecerá nos commits.

`git config --list`  
Exibe todas as configurações do Git ativas.

---

## Verificação de Estado e Histórico

`git status`  
Mostra o estado atual do repositório, incluindo arquivos modificados, adicionados ou não rastreados.

`git log`  
Exibe o histórico completo de commits do repositório.

`git log --oneline`  
Exibe o histórico de commits de forma resumida (uma linha por commit).

---

## Adição de Arquivos

`git add arquivo.ext`  
Adiciona um arquivo específico à área de stage.

`git add .`  
Adiciona todos os arquivos modificados e novos à área de stage.

---

## Commit

`git commit -m "Mensagem do commit"`  
Cria um commit com os arquivos que estão na área de stage.

As mensagens de commit devem ser claras e descrever o que foi alterado.

---

## Branches

`git branch`  
Lista todas as branches do repositório.

`git branch nome-da-branch`  
Cria uma nova branch.

`git checkout nome-da-branch`  
Troca para a branch informada.

`git checkout -b nome-da-branch`  
Cria uma nova branch e já troca para ela.

---

## Mesclagem de Branches

`git merge nome-da-branch`  
Mescla a branch informada com a branch atual.

---

## Repositório Remoto

`git remote -v`  
Lista os repositórios remotos configurados.

`git remote add origin ENDERECO_DO_REPOSITORIO`  
Adiciona um repositório remoto ao projeto.

`git pull origin nome-da-branch`  
Baixa e mescla as alterações do repositório remoto para a branch atual.

`git push origin nome-da-branch`  
Envia os commits locais para o repositório remoto.

---

## Desfazer Alterações

`git checkout -- arquivo.ext`  
Descarta alterações locais em um arquivo que ainda não foi commitado.

`git reset arquivo.ext`  
Remove um arquivo da área de stage, mantendo as alterações no diretório local.

---

## Arquivos Ignorados

O arquivo `.gitignore` define quais arquivos ou diretórios o Git deve ignorar.

Exemplo:
node_modules/
dist/
.env
*.log

---

## Fluxo Básico de Trabalho

1. Verificar alterações  
   `git status`

2. Adicionar arquivos  
   `git add .`

3. Criar commit  
   `git commit -m "Descrição da alteração"`

4. Atualizar repositório local  
   `git pull`

5. Enviar alterações  
   `git push`