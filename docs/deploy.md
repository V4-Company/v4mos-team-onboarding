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

4. Deploy verde? Move seu card para **Deployed** no Linear.

> ⚠️ Formato da tag e **exatamente `vX.Y`** (`v1.7`, nunca `v1.7.1`). Tag com patch deploya mas quebra o rastreio no Linear.

---

## Perguntas rapidas

**Merge na main vai pra producao?**
Nao. Merge so vai ate homolog. Producao e SO via tag — pode mergear sem medo.

**A tag leva so o meu card?**
A tag leva TUDO que esta na main ate aquele commit. Se entrou coisa de outros antes da sua, vai junto — e ta tudo bem, ja passou por PR + CI + homolog. Quer excluir o que entrou DEPOIS do seu merge? Taggeie o commit do seu merge: `git tag -a v1.7 <sha-do-seu-merge>`.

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
| v4mos-frontend | staging (URL no log do Actions) | Production (Vercel) |

No frontend, PRs tambem ganham **Preview** automatico da Vercel antes do merge.
