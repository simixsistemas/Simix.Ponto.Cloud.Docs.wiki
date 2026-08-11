Este guia descreve o passo a passo completo para contribuir com a documentação, desde a preparação do ambiente até a aprovação do seu Pull Request.

## 1. Preparando o Ambiente

### 1.1 Pré-requisitos

Antes de começar, certifique-se de ter instalado:

- **Git** — [https://git-scm.com/downloads](https://git-scm.com/downloads)
- **Visual Studio Code** — [https://code.visualstudio.com](https://code.visualstudio.com)
- Uma conta no **GitHub** com acesso ao repositório

### 1.2 Instalando o Git

Após instalar o Git, abra o **terminal integrado do VS Code** (`` Ctrl+` ``) e configure sua identidade:

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu-email@simix.com.br"
```

> **Nota:** Essa configuração é feita apenas uma vez. Após isso, todas as operações de Git serão feitas pela interface gráfica do VS Code.

### 1.3 Configurando o VS Code (**Opcional**)

Abra o VS Code e instale as extensões recomendadas. Para instalar, acesse a aba de extensões (`Ctrl+Shift+X`) e pesquise pelos nomes abaixo:

| Extensão | Descrição |
|----------|-----------|
| **Markdown Preview Enhanced** | Pré-visualização avançada de Markdown com suporte a diagramas e estilos |
| **markdownlint** | Linter que aponta erros de formatação e boas práticas no Markdown |
| **GitLens** | Visualização avançada de histórico, blame e navegação no Git |
| **Code Spell Checker** + **Brazilian Portuguese** | Corretor ortográfico com suporte a pt-BR |

> **Dica:** Após instalar o **Markdown Preview Enhanced**, use `Ctrl+Shift+V` para abrir a pré-visualização lado a lado enquanto edita.

---

## 2. Clonando o Repositório

### 2.1 Clone inicial

1. Abra o VS Code.
2. Pressione `Ctrl+Shift+P` para abrir a **Paleta de Comandos**.
3. Digite `Git: Clone` e pressione Enter.
4. Cole a URL do repositório:
   ```
   https://github.com/simixsistemas/Simix.Ponto.Cloud.Docs.git
   ```
5. Escolha a pasta local onde deseja salvar o projeto.
6. Quando o VS Code perguntar se deseja abrir o repositório clonado, clique em **Open**.

### 2.2 Atualizando a branch `dev`

A branch principal de desenvolvimento é a `dev`. Sempre parta dela para criar suas contribuições:

1. No canto inferior esquerdo do VS Code, clique no **nome da branch atual** (na barra de status).
2. No menu que aparecer, selecione `dev`.
3. Para garantir que está atualizado, clique no ícone de **sincronização (↻)** na barra de status (ao lado do nome da branch), ou abra a Paleta de Comandos (`Ctrl+Shift+P`) e execute `Git: Pull`.

---

## 3. Criando uma Branch de Trabalho

Nunca faça alterações diretamente na `dev`. Crie uma branch específica para sua contribuição:

1. Certifique-se de que está na branch `dev` (verifique no canto inferior esquerdo).
2. Clique no **nome da branch** na barra de status.
3. No menu, selecione **"Create new branch..."**.
4. Digite o nome da branch seguindo a convenção abaixo e pressione Enter.

Exemplos de nomes de branch:

- `adicionar-guia-instalacao`
- `corrigir-tela-configuracoes`
- `novo-cadastro-x`

> **Convenção:** Use uma descrição curta em kebab-case.

---

## 4. Editando a Documentação

### 4.1 Estrutura do repositório

```
Simix.Ponto.Cloud.Docs/
├── pt-BR/            ← Documentação em português
│   ├── ...           ← Arquivos .md organizados por categoria/funcionalidade
│   ├── docs-nav.json ← Arquivo do menu de navegação
├── docs-langs.json   ← Configuração de idiomas
└── README.md
```

Os arquivos de documentação ficam dentro da pasta `pt-BR/` e são escritos em **Markdown** (`.md`).  
O arquivo de navegação fica em [pt-BR/docs-langs.json](https://github.com/simixsistemas/Simix.Ponto.Cloud.Docs/blob/dev/pt-BR/docs-nav.json) e é em formato json hieráquico (``items``) com a descrição (``text``) e caminho/link (``path``) de cada opção do menu lateral. 

### 4.2 Boas práticas ao escrever

- Escreva em linguagem clara e objetiva, voltada ao usuário final.
- Use títulos hierárquicos (`#`, `##`, `###`) para organizar o conteúdo.
- Inclua imagens e capturas de tela quando o assunto envolver telas do sistema. Salve as imagens em uma pasta dentro de `pt-BR/` e referencie com caminho relativo.
- Revise a ortografia e gramática antes de enviar.
- Mantenha consistência com o estilo e tom dos documentos já existentes no repositório.

### 4.3 Pré-visualizando suas alterações

No VS Code, abra o arquivo `.md` e pressione `Ctrl+Shift+V` para ver a pré-visualização. Você também pode usar `Ctrl+K V` para abrir a pré-visualização lado a lado.

---

## 5. Fazendo Commit das Alterações

Após editar, salve todos os arquivos (`Ctrl+S`) e siga os passos:

1. Clique no ícone de **Source Control** na barra lateral esquerda (ícone de ramificação, ou `Ctrl+Shift+G`).
2. Você verá a lista de arquivos modificados em **"Changes"**.
3. Clique no ícone **+** ao lado de cada arquivo (ou no **+** do cabeçalho "Changes") para mover os arquivos para **"Staged Changes"**. Isso equivale ao `git add`.
4. No campo de texto **"Message"** no topo do painel, digite a mensagem de commit.
5. Clique no botão **"✓ Commit"** (ou pressione `Ctrl+Enter`).

---

## 6. Enviando para o GitHub (Push)

Após o commit, envie sua branch para o repositório remoto:

1. No painel de **Source Control**, clique no menu **"..."** (três pontos) no topo.
2. Selecione **"Push"**.
3. Se for a primeira vez que envia essa branch, o VS Code perguntará se deseja publicá-la. Clique em **"OK"** ou **"Publish Branch"**.

> **Atalho:** Você também pode clicar no ícone de **sincronização (↻)** na barra de status inferior. Ele faz pull e push automaticamente.

---

## 7. Criando o Pull Request (PR)

### 7.1 Abrindo o PR

1. Acesse o repositório no GitHub: [https://github.com/simixsistemas/Simix.Ponto.Cloud.Docs](https://github.com/simixsistemas/Simix.Ponto.Cloud.Docs)
2. Após o push, o GitHub exibe um banner com **"Compare & pull request"**. Clique nele.
3. Preencha os campos:
   - **Base:** `dev` (destino da merge)
   - **Compare:** sua branch `descricao-da-alteracao`
   - **Título:** descrição clara da contribuição
   - **Descrição:** explique o que foi alterado e por quê. Se possível, inclua screenshots.

### 7.2 Modelo sugerido de descrição do PR

```markdown
## Objetivo
Motivação da mudança (correção, melhoria, novo conteúdo).

## Alterações
Lista de mudanças.

## Demonstração (se aplicável)
Inclua prints das páginas de documentação afetadas.

## Checklist
- [ ] Revisei a ortografia e gramática
- [ ] Testei a pré-visualização do Markdown
- [ ] As imagens estão com caminho relativo correto
- [ ] Segui a convenção de nomes de branch e commits
```

### 7.3 Solicitando Review

Após criar o PR, solicite a revisão de um colega:

1. Na barra lateral direita do PR, localize **"Reviewers"**.
2. Clique na engrenagem e selecione o(s) revisor(es) da equipe.
3. Selecione o Assignees e Labels (Documentation e Enhancement).
4. Aguarde o feedback. O revisor pode aprovar, solicitar alterações ou comentar.

---

## 8. Respondendo ao Code Review

Se o revisor solicitar alterações:

1. Faça as correções na mesma branch localmente no VS Code.
2. Salve os arquivos, vá ao **Source Control** (`Ctrl+Shift+G`), faça stage dos arquivos alterados (**+**), escreva a mensagem (ex: `docs: ajustes conforme review`) e clique em **"✓ Commit"**.
3. Em seguida, faça **Push** pelo menu **"..." → Push** (ou pelo ícone de sincronização na barra de status).
4. O PR será atualizado automaticamente com os novos commits.
5. Responda aos comentários do revisor no GitHub para manter a comunicação clara.

---

## 9. Merge e Conclusão

Após a aprovação do revisor, o PR pode ser mergeado na `dev`. Dependendo das regras do repositório, o próprio revisor ou um mantenedor fará o merge.

Depois do merge, atualize seu ambiente local:

1. Clique no **nome da branch** na barra de status (canto inferior esquerdo) e selecione `dev`.
2. Clique no ícone de **sincronização (↻)** na barra de status, ou use `Ctrl+Shift+P` → `Git: Pull`.

E pronto — sua contribuição faz parte da documentação!

---

## Resumo Rápido (Cheat Sheet)

| Etapa | Ação no VS Code |
|-------|----------------|
| Clonar o repo | `Ctrl+Shift+P` → `Git: Clone` → colar URL do repositório |
| Trocar para dev | Clicar no nome da branch (barra de status inferior) → selecionar `dev` |
| Atualizar dev | Clicar no ícone ↻ (sincronizar) na barra de status |
| Criar branch | Clicar no nome da branch → **"Create new branch..."** → digitar nome |
| Editar | Editar arquivos `.md` em `pt-BR/` |
| Pré-visualizar | `Ctrl+Shift+V` ou `Ctrl+K V` (lado a lado) |
| Stage (add) | Source Control (`Ctrl+Shift+G`) → clicar **+** nos arquivos |
| Commit | Digitar mensagem no campo "Message" → **✓ Commit** (`Ctrl+Enter`) |
| Push | Source Control → **"..." → Push** (ou ícone ↻ na barra de status) |
| Abrir PR | GitHub → Compare & pull request → base: `dev` |
| Solicitar review | Adicionar reviewer no PR |

