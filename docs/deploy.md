# Como subir seu card

Vale para todos os repos: **v4mos, v4mos-api, v4mos-data, v4mos-frontend**.

```
merge na main  =  sobe em HOMOLOG sozinho
tag vX.Y       =  sobe em PRODUCAO
```

---

## Subir em homolog (dev)

1. Crie a branch a partir da main, com o numero do card no nome:

   ```bash
   git checkout main && git pull --rebase
   git checkout -b feature/v4mos-1234
   ```

2. Abra o PR para a `main`. Precisa de CI verde + 1 aprovacao.

3. **Mergeou? Ja era.** O deploy de homolog roda sozinho — acompanhe na aba **Actions** ate ficar verde.

> O numero do card no nome da branch e o que faz o Linear linkar tudo sozinho. Nao pule isso.

## Subir em producao

1. Confira que o deploy de homolog do seu merge esta **verde** e que voce testou la.

2. Crie a tag (proxima versao = ultima tag + 1 no minor; ex: existe `v1.6`, crie `v1.7`):

   ```bash
   git checkout main && git pull --rebase
   git tag --sort=-v:refname | head -1        # ver a ultima versao
   git tag -a v1.7 -m "Release v1.7"
   git push origin v1.7
   ```

3. O deploy de producao roda sozinho. **Acompanhe o run na aba Actions ate o fim** — taggeou, e seu ate ficar verde.

4. **So no v4mos-frontend, tem 1 passo a mais**: o run verde cria o deployment de producao na Vercel, mas o dominio so troca depois do **Promote**. Abra o projeto na Vercel -> Deployments -> ache o deployment da tag (o mais recente de Production) -> menu `...` -> **Promote to Production**. Sem isso, o site continua servindo a versao anterior. Nos outros repos nao existe esse passo.

5. Deploy verde (e promovido, no caso do front)? Move seu card para **Deployed** no Linear.

> ⚠️ Formato da tag e **exatamente `vX.Y`** (`v1.7`, nunca `v1.7.1`). Tag com patch deploya mas quebra o rastreio no Linear.

---

## Subir SO o seu card

O deploy e cumulativo: a tag leva **tudo que esta na main ate o commit taggeado**. Para a release conter so o seu card, siga a receita:

**1. Antes de mergear, olhe o que ja esta na main esperando release:**

```bash
git fetch --tags origin
git log $(git describe --tags --abbrev=0 origin/main)..origin/main --oneline
```

- **Saiu vazio?** Otimo — producao ja esta igual a main. Seu merge sera a unica novidade, e a tag vai levar exatamente o seu card.
- **Apareceu coisa de outros?** Isso vai junto na sua tag (esta antes de voce na main). Em geral, tudo bem: se esta na main, passou por PR + CI + homolog e esta pronto pra producao — esse e o combinado do fluxo. Se mesmo assim algo ai nao puder subir, fale com o autor antes de taggear.

**2. Merge o seu PR** — homolog sobe sozinho. Valide.

**3. Taggeie o commit do SEU merge (nao a ponta da main):**

Pegue o sha na pagina do seu PR (aparece como "merged commit `abc1234`") e:

```bash
git fetch origin
git tag -a v1.7 abc1234 -m "Release v1.7 - V4MOS-1234"
git push origin v1.7
```

Taggeando o commit do seu merge, **qualquer coisa que outros mergearem depois de voce fica de fora** da release — mesmo que ja esteja na main.

Resumo: o que entrou **antes** do seu merge vai junto (e deve estar pronto, por contrato); o que entrou **depois** voce exclui taggeando o seu commit. E quanto mais rapido voce taggeia depois de validar, menor a chance de acumular carona.

---

## Perguntas rapidas

**Merge na main vai pra producao?**
Nao. Merge so vai ate homolog. Producao e SO via tag — pode mergear sem medo.

**A tag leva so o meu card?**
Depende do que ja estava na main — veja a receita completa em [Subir SO o seu card](#subir-so-o-seu-card).

**Deu ruim em producao, e agora?**
Revert do PR (botao no proprio PR) -> merge -> nova tag. Emergencia: aba Actions -> run de deploy da tag anterior -> "Re-run all jobs" (redeploya a versao boa).

**Meu deploy falhou, onde vejo o erro?**
No log do run na aba Actions. Dois casos especiais: **v4mos-api** — o erro real fica no CodeBuild (console AWS); **v4mos-frontend** — se falhou so na tag, quase sempre e env faltando no target *Production* da Vercel (as envs do front vivem la, e precisam existir em Preview E Production).

**Quem pode soltar release?**
Qualquer dev com write. Avisa no canal antes se a tag leva trabalho de outros.

---

## Referencia rapida por repo

| Repo | merge na main sobe em | tag sobe em |
|------|------------------------|-------------|
| v4mos | hml (so os packages alterados) | prd (tudo) |
| v4mos-api | homolog (CodePipeline) | production (CodePipeline) |
| v4mos-data | stage `homolog` (SST) | stage `production` (SST) |
| v4mos-frontend | staging (URL no log do Actions) | Production (Vercel) + **Promote manual** no dashboard |

No frontend, PRs tambem ganham **Preview** automatico da Vercel antes do merge.
