# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## O que é este projeto

Portal da **Residência Universitária de Graduação da UFRN** (PROAE, Natal/RN): comunicação entre moradores, mural de notícias, impressora compartilhada, lojinha.

**Stack:** Python 3.14 · Django 6.0.5 · **SQLite em dev e em produção** (modo WAL) · templates do Django com HTML/CSS inline · JS mínimo.
**Sem** build step, npm, framework frontend ou SPA. Deploy = `git pull` + `migrate` + restart do serviço.

## Como este projeto trabalha — é spec-driven

O rumo do site não está no código, está nos specs. **Antes de escrever código, leia o spec do módulo.** O `AGENTS.md` (índice) e o `contexto.md` (read-once: stack, RBAC, rotas, ambiente) são o ponto de partida — o `AGENTS.md` já entra no contexto automaticamente.

| Documento | Quando |
|---|---|
| `AGENTS.md` | índice de leitura (já no contexto) |
| `contexto.md` | stack, RBAC, rotas gerais, regras técnicas, ambiente |
| `specs/noticias.spec.md` | módulo Notícias (v1, **ainda não implementado**) |
| `specs/producao.spec.md` | publicar o site 24/7 (systemd, nginx, HTTPS, backup) |
| `organizacao.spec.md` | onde cada arquivo mora, nomenclatura, o que não versionar |
| `update_spec/andamento.spec.md` | roadmap do projeto: módulos, status, rotas |
| `update_spec/regras_atualizacao.md` | regras de manutenção dos specs (valem quando um spec for mexido) |

**A atualização do material do projeto passa pelo GitHub.** Não edite `update_spec/` nem registre mudanças nos specs por conta própria: quando isso for preciso, vira **pull request**, no momento em que eu pedir.

## Comandos

### ⚠️ O `venv/` do repositório NÃO funciona neste diretório de trabalho

Os symlinks de `venv/bin/` **não resolvem** (`venv/bin/python` aponta para um alvo inexistente — o venv foi criado no servidor e veio por cópia/montagem; é o `EPERM` documentado em `contexto.md` §8). Consequência: **não tente `source venv/bin/activate` nem `venv/bin/python` aqui.**

Opções que funcionam:

```bash
# A) Workaround local — Django 6.0.5 e pypdf já estão em venv/lib/python3.14/site-packages/
PYTHONPATH=venv/lib/python3.14/site-packages python3.14 manage.py <comando>

# B) venv novo em disco LOCAL (nunca dentro da pasta montada: "Operation not permitted")
python3.14 -m venv /tmp/venv-residencia
/tmp/venv-residencia/bin/pip install -r requirements.txt
```

### No servidor (o ambiente validado)

`ssh root@10.2.184.170` → `cd /home/residencia/PROJETO_SITE` (o `venv/` funciona normalmente lá).

```bash
venv/bin/python manage.py runserver 0.0.0.0:8000
venv/bin/python manage.py migrate
venv/bin/python manage.py test
venv/bin/python manage.py check --deploy     # tem que dar 0 avisos em produção
venv/bin/python manage.py createsuperuser
venv/bin/python manage.py collectstatic --noinput
```

### Testes

Só existe `controle/tests.py` (3 testes, todos do serviço de impressão).

```bash
manage.py test                                          # tudo
manage.py test controle                                 # um app
manage.py test controle.tests.ImpressaoServiceTests.test_cups_sucesso   # um teste
```

### Segredo do Django

O `SECRET_KEY` **nunca** está no código. `./segredos.py` (não versionado) na raiz:

```bash
./segredos.py gerar                                     # gera e encripta em secrets/secret.key
DJANGO_MASTER_KEY="frase" ./segredos.py decriptar
DJANGO_MASTER_KEY="frase" ./segredos.py decriptar --escrever-env
DJANGO_MASTER_KEY="frase" ./segredos.py verificar
```

Quem precisar do segredo em texto claro importa `core.segredos.obter_secret_key()` — **não** reimplemente a decriptação.

### Commit / push

Só quando eu pedir (ver a seção "GitHub" abaixo).

```bash
./push.sh "mensagem"    # commit + push
./push.sh --dry-run     # mostra o que seria commitado
./push.sh --no-push     # commit local, sem enviar
```

O `push.sh` **recusa** o commit se `db.sqlite3`, `.env`, `secrets/`, `segredos.py`, `media/` ou `venv/` estiverem rastreados.

### Publicar em produção

```bash
# no servidor
cd /home/residencia/PROJETO_SITE
git pull origin main
set -a; . ./.env; set +a
venv/bin/python manage.py migrate
venv/bin/python manage.py collectstatic --noinput
systemctl restart residencia-site.service
```

O `git pull` no servidor **depende de decisão pendente** (o servidor não tem credencial do GitHub) — ver `specs/producao.spec.md` §9.2 e §12.

## Arquitetura

```
nginx :443 ──► gunicorn 127.0.0.1:8000 ──► Django ──► SQLite (WAL)
```

| App | Papel |
|---|---|
| `core/` | `settings.py`, `urls.py`, `wsgi/asgi`, e `segredos.py` (ponte importável que decripta o segredo — único ponto de decriptação do projeto) |
| `controle/` | app **único** atual: models, views, forms, `impressao.py` (CUPS), admin, `templates/controle/` |
| `noticias/` | app **planejado** (v1) — spec completo em `specs/noticias.spec.md` §13 |

`core/urls.py` hoje só inclui `controle.urls` (mais `admin/`). Ao criar um app: registrar em `INSTALLED_APPS` e incluir as rotas em `core/urls.py`.

**Fluxo de dados estático/upload:** `static/` é versionado e servido por `STATICFILES_DIRS`; `media/` (uploads dos moradores) nunca é versionado — as subpastas nascem do `upload_to` dos models. `db.sqlite3` é local e reconstruível.

## Decisões de domínio que não são óbvias no código

- **Não existe tabela `moradores`.** O morador é `Perfil` (`OneToOne` → `User`, com `cpf` e `inscricao`). Evoluir esse model; não criar tabela paralela.
- **Ordenação canônica de notícias:** `prioridade ASC, data_publicacao DESC, id DESC`, onde **1 = maior prioridade** (ordem *crescente* do número). A constraint `UniqueConstraint` garante **no máximo uma notícia `importante=True` ativa**.
- **Impressora:** `ImpressoraConfig.nome` (uma única linha, lida com `.first()`) tem precedência sobre `IMPRESSORA_NOME` do settings/env. Preço fixo de **R$ 0,50/página**, hardcoded em `controle/views.py:solicitar_impressao` — não existe model de configuração de preço.
- **`/impressora/` (público) e `/impressoras/` (staff) são rotas diferentes** — não unificar por engano. Só a segunda existe hoje.
- **`dashboard` ainda ocupa `/`** com `@login_required`; ele migra para `/painel/` quando o app `noticias` entrar.

## Regras não negociáveis (do `contexto.md` §6)

1. **Dependência nova = pergunte antes.** Só `requirements.txt` = `Django` + `pypdf`. Sugerir e perguntar é o caminho certo; instalar sem resposta, não. Antes de perguntar, veja se a stdlib resolve.
2. **Sem framework frontend** (React/Vue/Angular). Sem jQuery, sem bundler, sem `node_modules`.
3. **JS no mínimo possível.** Onde HTML/CSS puro resolve, resolva no nativo (`<details>`, `<dialog>`, `:checked`, `:target`). Se o JS falhar, a página tem que continuar funcionando.
4. **Strings sempre em pt-br** (inclusive `verbose_name` e mensagens). Identificadores de código em inglês.
5. **Sem `Pillow`/processamento de imagem** por enquanto — só upload do arquivo original com validação de extensão e tamanho. O `ImageField` do `Noticia` vai exigir uma decisão do programador.
6. **Mobile-first**, HTML semântico, `alt` obrigatório, contraste AA, link "pular para o conteúdo".
7. **LGPD:** o módulo de visitantes (v3) vai exigir log de auditoria próprio — o `LogEntry` do Admin não basta.

## Gotchas

- **`venv/` quebrado na montagem** (symlinks EPERM) — ver a seção de Comandos.
- **`.env` é sensível ao shell:** se o `SECRET_KEY` tiver `$` ou `)`, o shell expande e o Django lê outro valor **sem avisar**. O `segredos.py` só gera com `A-Za-z0-9-_.~` por isso. Em produção, o systemd lê o `.env` via `EnvironmentFile=` (sem shell).
- **`controle/views.py:148-149` usa `make_password` sem importá-lo** → `NameError` no cadastro quando CPF ou inscrição são preenchidos. Bug real, ainda não corrigido.
- **`base.html` é a base do "gerenciador de impressões"**, não a base do site — precisa ser refatorado quando o app `noticias` entrar (`update_spec/andamento.spec.md` §4).
- **SQLite em WAL** cria `db.sqlite3-wal` e `db.sqlite3-shm` ao lado do banco; o `ReadWritePaths` do systemd precisa cobri-los (ver `specs/producao.spec.md` §8.3).
- **Backup do banco:** use `sqlite3` `.backup()` (ou `src.backup(dst)`), **nunca** `cp` direto no `db.sqlite3` com o site no ar — pode sair banco corrompido.
- **Histórico do git:** o `SECRET_KEY` antigo e o `db.sqlite3` com um superuser de senha fraca ficaram publicados em commits antigos. O código já foi limpo, mas o GitHub ainda serve os blobs antigos — pendência registrada em `update_spec/andamento.spec.md` §4.
- **Não editar `arquivados/`** — fontes históricas congeladas.

## GitHub: commit, branch e backup só quando eu pedir

O gatilho é o **pedido explícito** (pull/push), não o fim de uma tarefa.

- **Não** faça `commit`, `push`, criação de branch, `merge` ou backup por conta própria — mesmo que a tarefa "termine pronta". Deixe o working tree pronto e aguarde o pedido.
- Mudança de escopo, status ou rota do site **vira pull request**: a edição do `update_spec/` faz parte da preparação do PR (checklist de `organizacao.spec.md` §9), não da execução da tarefa.
- Quando o pedido vier: `./push.sh --dry-run` → revise o diff → `./push.sh "mensagem"`.

## Checklist antes de commitar

- [ ] Arquivo novo na pasta certa e com o nome certo (`organizacao.spec.md` §4, §5, §6).
- [ ] Nada de `db.sqlite3`, `media/`, `venv/`, `.env`, `secrets/`, `segredos.py` rastreado.
- [ ] `SECRET_KEY` não está escrito em nenhum arquivo versionado.
- [ ] `./push.sh --dry-run` mostra só o que você espera.
