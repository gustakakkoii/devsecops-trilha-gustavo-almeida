# devsecops-trilha-gustavo-almeida

[![DevSecOps Pipeline](https://github.com/gustakakkoii/devsecops-trilha-gustavo-almeida/actions/workflows/devsecops-pipeline.yml/badge.svg?branch=main)](https://github.com/gustakakkoii/devsecops-trilha-gustavo-almeida/actions/workflows/devsecops-pipeline.yml)

Repositório de entregas da **Trilha de DevSecOps — Onboarding SACI/UFLA 2026.2**.

Ao longo da trilha este repositório evolui de um código-base vulnerável até uma
**pipeline de CI/CD segura de ponta a ponta**: análise estática (SAST), análise de
dependências e de container (SCA), detecção de segredos e deploy automático —
tudo rodando a cada `push`, no espírito de *shift-left security*.

**Aplicação publicada:** https://devsecops-trilha-gustavo-almeida.onrender.com
(plano Free do Render: depois de 15 min sem acesso o serviço hiberna e a primeira requisição leva cerca de 1 min)

```
push/PR ─► Build ─┐
          Semgrep ┤
          Trivy ──┼─► Deploy no Render (só na main, só se todos os gates passarem)
          Gitleaks┘
```

## Estrutura

| Caminho | Conteúdo | Bloco |
| :--- | :--- | :--- |
| [`app/`](app/) | Código-base fornecido pela mentoria (API de tarefas em Node.js + Express, com `Dockerfile`). É o projeto-alvo dos Blocos 2 e 3. | 1 → 3 |
| [`.github/workflows/`](.github/workflows/) | A pipeline ([`devsecops-pipeline.yml`](.github/workflows/devsecops-pipeline.yml)) que roda a cada push e pull request. | 2 → 3 |
| [`.gitleaks.toml`](.gitleaks.toml) · [`.gitleaksignore`](.gitleaksignore) | Configuração do Gitleaks: regra extra de credencial e achados antigos já tratados. | 3 |
| [`bloco1/`](bloco1/) | Ficha do candidato + explicação de SAST, DAST e SCA. | 1 |
| [`bloco2/`](bloco2/) | Pipeline do GitHub Actions com gate de SAST (Semgrep) + prints da pipeline falhando e passando. | 2 |
| [`bloco3/`](bloco3/) | Pipeline evoluída (Semgrep + Trivy + Gitleaks + deploy no Render), relatório em PDF, link da aplicação e prints. | 3 |
| [`bloco4/`](bloco4/) | Documentação final da pipeline + roteiro da demonstração ao vivo. | 4 |

Cada pasta de bloco tem um `README.md` explicando **o que foi feito, por quê e como funciona** —
é o material de estudo para a defesa oral. Ordem de leitura sugerida: `bloco1` → `bloco2` → `bloco3` →
`bloco4` (o [`bloco4/README.md`](bloco4/README.md) é o resumo de tudo).

## Como rodar o projeto

**Pré-requisitos:** Git, Node.js 24 e Docker. Para rodar os scanners na sua máquina: Semgrep, Trivy e Gitleaks.
Os comandos abaixo funcionam no PowerShell (Windows) e no bash (Linux/macOS), exceto onde indicado.

```bash
git clone https://github.com/gustakakkoii/devsecops-trilha-gustavo-almeida.git
cd devsecops-trilha-gustavo-almeida
```

### 1. A API localmente (Node.js)

```bash
cd app
npm ci       # instala exatamente as versões travadas no package-lock.json
npm start    # API em http://localhost:3000 (Ctrl+C para parar)
```

Nenhuma variável de ambiente é obrigatória: `PORT` tem padrão 3000, e o `JWT_SECRET` (lido do ambiente em
`app/src/config.js`, modelo em `app/.env.example`) não é usado por nenhuma rota hoje. Em produção ele vem das
variáveis de ambiente do Render.

Com a API no ar, em outro terminal (as rotas `GET` também abrem no navegador):

| O que testar | Comando | Resposta esperada |
| :--- | :--- | :--- |
| Healthcheck | `curl.exe http://localhost:3000/health` | `{"status":"ok", ..., "commit":"local"}` |
| Listar tarefas | `curl.exe http://localhost:3000/api/tasks` | as 4 tarefas iniciais |
| Filtrar | `curl.exe "http://localhost:3000/api/tasks/filter?done=true&q=SAST"` | só a tarefa "Estudar SAST vs DAST" |
| Ler arquivo | `curl.exe http://localhost:3000/api/files/bem-vindo.txt` | o texto de boas-vindas |
| Diagnóstico de rede | `curl.exe "http://localhost:3000/api/ping?host=github.com"` | os IPs resolvidos via DNS |

No bash, use `curl` em vez de `curl.exe`. Para criar uma tarefa no PowerShell:

```powershell
Invoke-RestMethod -Method Post -Uri http://localhost:3000/api/tasks -ContentType "application/json" -Body '{"title":"Nova tarefa","owner":"gustavo"}'
```

**Os ataques do código-base original agora são bloqueados** (detalhes no [`bloco2/README.md`](bloco2/README.md)):

| Ataque | Comando | Antes da correção | Agora |
| :--- | :--- | :--- | :--- |
| Injeção de comando | `curl.exe "http://localhost:3000/api/ping?host=;id"` | executava `id` no servidor | `400 Host inválido` |
| Path traversal | `curl.exe "http://localhost:3000/api/files/..%2Fsrc%2Fconfig.js"` | devolvia o `config.js` com as credenciais | `404 Arquivo não encontrado` |
| Eval injection | `curl.exe "http://localhost:3000/api/tasks/filter?expr=process.exit(0)"` | derrubava o servidor | `400`: o parâmetro `expr` não existe mais |

### 2. Com Docker (a mesma imagem que vai para produção)

O Render builda o [`app/Dockerfile`](app/Dockerfile), e o job de build da pipeline faz o mesmo (build, sobe o container e testa o `/health`):

```bash
docker build -t task-api app
docker run --rm -d --name task-api -p 3000:3000 task-api
curl.exe http://localhost:3000/health
docker stop task-api
```

A imagem é *distroless* e roda como `nonroot`: não tem shell nem gerenciador de pacotes (`docker exec task-api sh`
falha), o que reduz a superfície de ataque.

### 3. A pipeline (GitHub Actions)

- **Automática:** roda a cada push e pull request na `main`. A `main` é protegida pelo ruleset `proteger-main`,
  então toda mudança entra por **pull request**, que só pode ser mergeado com os 4 checks verdes:

  ```bash
  git switch -c minha-mudanca
  git add <arquivos>
  git commit -m "mensagem"
  git push -u origin minha-mudanca
  # no GitHub: Compare & pull request → esperar os 4 checks → merge
  ```

  No PR rodam só os 4 gates. O merge gera um push na `main`, que roda a pipeline de novo, agora com o deploy.
- **Manual, sem commit:** aba **Actions** → **DevSecOps Pipeline** → **Run workflow** (branch `main`).
  Na `main` essa execução também dispara o deploy do commit atual.
- **Onde ver o resultado:** a aba **Actions** mostra o grafo dos jobs. O **Summary** de cada execução tem as
  tabelas de achados de cada ferramenta, e os relatórios completos do Semgrep e do Trivy ficam em **Artifacts**.

### 4. Os gates na sua máquina (shift-left)

Os mesmos critérios da pipeline. *Exit code* `0` = o gate passaria; `1` = o gate bloquearia
(no PowerShell, veja com `$LASTEXITCODE`).

```bash
# SAST
semgrep scan --config p/default --severity ERROR --severity WARNING --error .
# SCA (lockfile) + misconfiguração (Dockerfile)
trivy fs --scanners vuln,misconfig --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 app/
# Container (precisa da imagem do passo 2)
trivy image --scanners vuln --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 task-api
# Segredos: arquivos atuais e todo o histórico do Git
gitleaks dir . --redact
gitleaks git . --redact
```

### 5. Em produção

- https://devsecops-trilha-gustavo-almeida.onrender.com/health: o campo `commit` mostra o SHA publicado,
  que deve ser o último commit da `main` com a pipeline verde.
- https://devsecops-trilha-gustavo-almeida.onrender.com/api/tasks: a API publicada.

Se a primeira requisição demorar cerca de 1 min, o serviço estava hibernado (*cold start* do plano Free).

## Cronograma da trilha

| Bloco | Semanas | Tema |
| :--- | :--- | :--- |
| 1 | 1 e 2 | Fundamentos de DevSecOps e onboarding de Git |
| 2 | 3 e 4 | Pipeline segura no GitHub Actions + SAST com Semgrep |
| 3 | 5 e 6 | SCA e container (Trivy), segredos (Gitleaks) e deploy automático (Render) |
| 4 | 7 e 8 | Desafio final: demonstração ao vivo e defesa técnica |
