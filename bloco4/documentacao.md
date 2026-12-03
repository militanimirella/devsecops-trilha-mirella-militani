# Documentação da Pipeline DevSecOps — Bloco 4

**Autora:** Mirella Alvino Militani
**Trilha:** DevSecOps — SACI-UFLA (onboarding-2026-2)

- **Repositório:** https://github.com/militanimirella/devsecops-trilha-mirella-militani
- **Aplicação publicada (Render):** https://devsecops-app-mirella.onrender.com (teste em `/health`)

---

## 1. Visão geral da pipeline

A aplicação-alvo é uma API de tarefas em Node.js/Express com Dockerfile (pasta `app/`). A pipeline fica em `.github/workflows/sast.yml` (GitHub Actions) e roda a cada `push` e `pull_request` nas branches `main` e `master`.

```
push/PR ──► Semgrep (SAST) ─┐
        ├─► Trivy (deps + imagem) ─┼──► Deploy no Render (só push na main)
        └─► Gitleaks (segredos) ───┘
```

- Os três gates rodam **em paralelo**.
- O job `deploy` usa `needs: [semgrep, trivy, gitleaks]`: só executa se os três passarem, e só em `push` na `main` (`if: github.event_name == 'push' && github.ref == 'refs/heads/main'`). Em pull request ele fica *skipped*.
- Se qualquer gate falhar, o job fica vermelho e o deploy não acontece.

## 2. Os gates

### 2.1 Semgrep (SAST — análise estática do código)

- **O que verifica:** padrões inseguros no código-fonte, como `eval`, execução de comandos do sistema e leitura de arquivos com caminho controlado pelo usuário.
- **Configuração:** `semgrep scan --config="p/default" --error`. O conjunto `p/default` traz as regras gerais da comunidade, e o `--error` faz o job falhar com qualquer achado.
- **Por quê assim:** é o primeiro gate (Bloco 2). Falha cedo, antes de qualquer build ou deploy, e a política é simples: achado reprova.
- **Instalação:** inicialmente foi usada a action `returntocorp/semgrep-action@v1`. Ela foi trocada por `pip install semgrep`, para usar a versão atual da ferramenta, depois de um erro de severidade MEDIUM.

### 2.2 Trivy (SCA e scan da imagem)

- **O que verifica:** (1) as dependências do projeto (`fs` sobre `app/`) e (2) a imagem Docker construída, incluindo pacotes do sistema e do Node.
- **Configuração:** `--severity CRITICAL --exit-code 1 --ignore-unfixed`. Só reprova achado crítico (como pede o enunciado) e ignora vulnerabilidades sem correção disponível, já que não há o que atualizar.
- **Execução:** via imagem Docker oficial `aquasec/trivy:0.57.1`. A action `aquasecurity/trivy-action@0.28.0` não foi encontrada pelo GitHub (erro "unable to find version"), então o Trivy passou a ser executado direto pelo container, com versão fixa.
- **A imagem é escaneada depois do `docker build`**, com a tag do commit (`task-api:${{ github.sha }}`).

### 2.3 Gitleaks (detecção de segredos)

- **O que verifica:** credenciais, chaves e tokens no código **e no histórico** de commits.
- **Configuração:** `actions/checkout` com `fetch-depth: 0` (histórico completo) e `gitleaks detect --source . --log-opts="--all" --redact -v --exit-code 1`. Sem o histórico completo, um segredo já removido do código mas ainda presente em commits antigos passaria despercebido. O `--redact` evita imprimir o valor do segredo no log.

## 3. Vulnerabilidades encontradas e correções

| # | Ferramenta | Achado | Correção |
| :-- | :-- | :-- | :-- |
| 1 | Semgrep (Bloco 2) | **Injeção de código** em `routes/tasks.js`: `eval(expr)` no filtro `/api/tasks/filter` executava o texto recebido do usuário | `eval` removido. O filtro agora faz uma busca de texto no título (`t.title.includes(expr)`) |
| 2 | Semgrep (Bloco 2) | **Injeção de comando** em `routes/network.js`: `exec("ping -c 2 " + host)` concatenava o parâmetro `host` num comando de shell | Validação do `host` com a regex `/^[a-zA-Z0-9.-]+$/` e troca de `exec` por `execFile("ping", ["-c","2",host])`, que não passa por um shell |
| 3 | Semgrep (Bloco 2) | **Path traversal** em `routes/files.js`: o nome do arquivo vinha direto de `req.params.filename` | Uso de `path.basename()` e verificação de que o caminho resolvido continua dentro de `uploads/` (`startsWith(UPLOADS_DIR)`) |
| 4 | Semgrep (Bloco 2) | Aviso de **CSRF** em `server.js` (regra `express-check-csurf-middleware-usage`) | **Suprimido** com `// nosemgrep`, e não corrigido: a API não usa sessão nem autenticação por cookie, então CSRF não se aplica. A justificativa está comentada no código |
| 5 | Trivy, imagem `node:14` | `form-data` 2.3.3, **CVE-2025-7783** (CRITICAL): função aleatória insegura. Corrigido em 2.5.4 / 3.0.4 / 4.0.4 | Troca da imagem base para `node:20-alpine`. O achado deixou de aparecer e o Alpine ficou com 0 críticos |
| 6 | Trivy, imagem `node:14` | `tar` 4.4.19, **CVE-2026-59873** (CRITICAL): negação de serviço por gzip bomb. Corrigido em 7.5.19 | Ver item 7 |
| 7 | Trivy, imagem `node:20-alpine` | `tar` 6.2.1, mesmo CVE, ainda presente. Estava embutido no **npm da imagem base**, não nas dependências do projeto | **Remoção do npm** da imagem final, depois do `npm install`. O app roda só com `node`, e o achado desapareceu |
| 8 | Boa prática / Gitleaks | `src/config.js` tinha JWT_SECRET e chaves AWS escritas no código (valores de exemplo). O Gitleaks não reportou achado com as regras padrão | Valores trocados por `process.env.*` e cadastrados como variáveis de ambiente no Render |

**Observações**

- Os valores antigos do `config.js` continuam no **histórico** do Git. Em um caso real, as credenciais seriam revogadas e rotacionadas, e o histórico reescrito (`git filter-repo`).
- `lodash` 4.17.15 e `jsonwebtoken` 8.5.1 têm versões mais novas (4.17.21 e 9.x). Não foram atualizados, pois o Trivy não os marcou como CRITICAL. Ficam como recomendação.
- Remediações recomendadas além das aplicadas: imagens mínimas ou *distroless*, *multi-stage build*, secret manager, fixar versões e usar Dependabot.

## 4. Deploy automático no Render

- **Serviço:** Web Service, runtime Docker, plano Free, branch `main`, build context `app/` e Dockerfile `app/Dockerfile`.
- **Auto-Deploy desligado.** Se ficasse em "On Commit", o Render faria deploy a cada push sem esperar os gates.
- **Deploy Hook:** a URL do hook está no secret `RENDER_DEPLOY_HOOK` do GitHub. O job `deploy` a chama com `curl -fsS -X POST`. O deploy só é disparado depois dos três gates verdes.
- **Variáveis de ambiente** no Render: `JWT_SECRET`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`.
- **Health check:** `/health`.
- **Comprovação:** o histórico de deploys do Render mostra que os pushes com a pipeline vermelha não geraram deploy, e os deploys seguintes aparecem com o gatilho "Deploy Hook".
- **Hibernação (plano gratuito):** o serviço hiberna após 15 minutos de inatividade e a primeira requisição depois disso demora alguns segundos (o painel avisa que pode passar de 50 s). É esperado e não indica falha.

## 5. Evidências

Os prints das execuções (pipeline vermelha e verde, log do Trivy) e do `/health` e o relatório de viabilidade estão na pasta `bloco3/`. Os prints do Bloco 2 (pipeline falhando e passando) estão em `bloco2/`.
