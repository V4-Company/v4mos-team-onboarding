# Deploy e Releases (trunk-based)

Como o codigo sai da sua maquina e chega em producao, em qualquer repo da familia V4MOS.

**TL;DR:**

```
branch de feature -> PR -> merge na main  =  deploy AUTOMATICO em homolog/staging
tag vX.Y na main                          =  deploy AUTOMATICO em PRODUCAO
```

Nao existe branch `homolog`/`develop`. Nao existe deploy manual no fluxo normal. A `main` e a unica branch longa-viva, e **producao so muda quando alguem cria uma tag** — release e um ato deliberado, nao efeito colateral de merge.

---

## O ciclo do dia a dia

### 1. Branch e PR

```bash
git checkout main && git pull --rebase
git checkout -b feature/v4mos-1234     # <- numero do card no nome da branch
```

- Branch **sempre a partir da `main`**, PR **sempre para a `main`**.
- Nomeie a branch `feature/v4mos-NNNN` (ou `fix/`, `chore/`...) com o numero do card — e assim que o Linear linka o card ao PR e ao release automaticamente.
- Se o commit/PR citar cards no texto, escreva cada referencia por extenso: `V4MOS-1062, V4MOS-1065` (lista abreviada tipo "V4MOS-1062,1065" **nao** linka o segundo).
- A `main` e protegida: PR obrigatorio + 1 aprovacao + CI verde.

### 2. Merge = homolog/staging

Ao mergear, o GitHub Actions deploya sozinho no ambiente de homologacao do repo. Nada a fazer alem de acompanhar a aba **Actions** ficar verde.

### 3. Validar em homolog

Teste sua mudanca no ambiente de homolog/staging (URLs na tabela abaixo). Va mergeando com frequencia — merges pequenos e frequentes sao o ponto do trunk-based. O que estiver na main acumula para a proxima release.

### 4. Release = tag

Quando o que esta em homolog estiver validado e for hora de soltar:

```bash
git checkout main && git pull --rebase
git tag -a v1.7 -m "Release v1.7 - <resumo curto do que vai>"
git push origin v1.7
```

Isso dispara o deploy de **producao** e registra a release no **Linear** (move o release acumulado de Development para Released). Acompanhe o run na aba Actions ate o fim.

**Regras da tag:**

- Formato **exatamente `vX.Y`** (ex: `v1.7`). Bump de **minor** por padrao (`v1.6` -> `v1.7`); major so em marcos combinados com o time.
- Nao use patch (`v1.7.1`): a tag ate deploya, mas quebra o rastreio no Linear (o release acumulado nao e promovido). Precisou corrigir producao? A correcao vira a proxima minor.
- Antes de taggear: confira que o ultimo deploy de homolog esta **verde** e que voce sabe o que esta levando (`git log vAnterior..main --oneline`, ou o release em "Development" no Linear, que lista os cards acumulados).
- Qualquer pessoa com write pode taggear. Com liberdade vem responsabilidade: taggeou, acompanha o run ate o fim.

---

## Referencia por repo

| Repo | push na `main` deploya | tag `vX.Y` deploya | Mecanismo |
|------|------------------------|--------------------|-----------|
| **v4mos** (backend monorepo) | hml — so os packages que mudaram | prd — todos os packages | ECS (ecspresso) + Lambda, via workflows do shared |
| **v4mos-api** | homolog (apos CI verde) | production | AWS CodePipeline + CodeBuild |
| **v4mos-data** | stage `homolog` do SST | stage `production` do SST | SST v3 (infra + app juntos) |
| **v4mos-frontend** | staging (target preview da Vercel) | Production da Vercel | GHA + Vercel CLI |

Particularidades que valem saber:

- **v4mos**: as migrations (Prisma) rodam dentro do pipeline de deploy. O deploy de hml so roda para os packages tocados pelo diff; a tag deploya tudo.
- **v4mos-api**: o GHA so orquestra — o build/deploy de verdade acontece no CodePipeline/CodeBuild da AWS. Se o job "Wait for pipeline" falhar, o log util esta no console AWS (CodeBuild), nao no Actions.
- **v4mos-data**: o deploy e de infra tambem (SST/Pulumi) — pode demorar mais e mexer em recursos AWS. O workflow ja tem retry com `sst unlock` para locks orfaos.
- **v4mos-frontend**: PRs ganham **Preview** automatico da Vercel (isso nao mudou). O staging da main e um deploy de preview via GHA (URL unica por deploy — pegue no log do Actions). As envs vivem **na Vercel** (Settings -> Environment Variables): env nova precisa ser criada la, nos targets **Preview E Production** — env faltando em Production e a causa classica de build vermelho so na tag.

---

## Linear: o que acontece com os cards

- A cada push na main, um release "proxima versao" (ex: `v1.7`) acumula em **Development** no pipeline do repo, linkando os cards citados nos commits/branches/PRs. E a resposta para "o que esta em homolog e ainda nao foi pra producao?".
- Quando a tag `v1.7` sobe, esse mesmo release vai para **Released** e e concluido.
- **Mantenha seu card em dia**: quando o release e concluido, cards que nao estao em status concluido sofrem *rollover* — o Linear os arrasta para o release seguinte, e o historico fica mentindo. Subiu na release e esta ok em producao? Card em **Deployed**.

## Hotfix

Mesmo fluxo, sem atalho: branch da main -> PR -> merge (deploya homolog) -> validou -> tag imediata. Como release e so uma tag, um hotfix pode ir de PR a producao em minutos — sem branch especial.

## Rollback

Preferimos **roll-forward**: revert do PR problematico na main (botao "Revert" no proprio PR) -> merge (valida em homolog) -> nova tag. Rapido e mantem o historico integro.

Emergencia (producao quebrada, sem tempo de roll-forward): re-execute o deploy da tag anterior — aba **Actions** -> run "Deploy" da tag boa -> **Re-run all jobs**. Isso redeploya aquele commit exato. Depois faca o roll-forward de verdade.

## Deploy manual (workflow_dispatch)

Todos os repos tem gatilho manual na aba Actions ("Run workflow") para casos excepcionais — redeploy de ambiente, teste de pipeline. No v4mos da para escolher env + package (+ `diff_only` para dry-run). **Atencao**: deploy manual de prd nao registra release no Linear — use tag sempre que for release de verdade.

## Armadilhas conhecidas

1. **Tag `vX.Y.Z`** deploya mas nao promove o release no Linear — so `vX.Y`.
2. **Env nova no frontend** existe em Preview mas nao em Production -> staging verde, tag vermelha. Crie nos dois targets.
3. **Referencia abreviada** ("V4MOS-1062,1065") so linka o primeiro card.
4. **Merge na main achando que vai pra producao** — nao vai. Producao e so via tag. (E o contrario tambem: nao segure PR validado com medo de deployar prd — merge so vai ate homolog.)
5. **v4mos-api vermelho no "Wait for pipeline"** — o erro real esta no CodeBuild (console AWS).
6. **Card fora de Deployed na hora da tag** — rollover no Linear (o card "escapa" para o proximo release).

## FAQ

**Posso taggear direto de uma branch?** Nao — tag sempre num commit da main (o fluxo assume que o commit passou por PR + CI + homolog).

**Quero subir SO o meu card, sem misturar. Como?** Nao existe release seletiva — a tag leva tudo ate aquele commit. Tres saidas legitimas:

1. *Timing*: release e barata. Mergeou, validou homolog, taggeia na hora — se a main estava igual a prd antes do seu merge, a release e exatamente o seu card.
2. *Tag num commit especifico*: a tag nao precisa ser na ponta. `git tag -a vX.Y <sha-do-seu-merge>` sobe ate o seu merge e exclui o que veio depois.
3. O que **nao** da: pular trabalho que esta ANTES do seu na main. O contrato do trunk-based e que tudo que entra na main esta pronto pra producao — se algo nao pode aparecer em prd ainda, o instrumento e feature flag, nao segurar release.

**Como sei qual a proxima versao?** `git tag --sort=-v:refname | head -1` e soma 1 no minor. O release em Development no Linear ja mostra o nome calculado.

**Quem pode soltar release?** Qualquer dev com write. Combine com o time no canal antes de taggear se a release leva trabalho de outros.

**Onde vejo o que esta em producao?** A ultima tag `vX.Y` do repo = o que esta em prd. No Linear, os releases em "Released" por pipeline.
