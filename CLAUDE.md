# CLAUDE.md

## Commits e push: direto na `master`

- Faça commit e push **direto na branch `master`**. Não crie branch de feature nem abra pull request, a menos que eu peça.
- Isso vale também para as sessões do Claude Code na nuvem: esta regra substitui a branch de desenvolvimento que a sessão indicar (`claude/...`).
- O push na `master` pode publicar em produção na hora (deploy automático). Antes de enviar, confira que o código funciona: rode os testes ou checagens que o projeto tiver (no mínimo `node --check` nos arquivos JS alterados).
- Se o push for recusado porque a `master` andou, faça `git pull --rebase origin master` e envie de novo. Nunca use `push --force` na `master`.

## Modelos: Fable analisa e define, Opus executa
- O modelo principal da sessão (**Fable**) faz a **análise, o diagnóstico e a definição** do que será feito: escopo, plano, arquivos envolvidos e critérios de validação.
- **Toda implementação** (editar arquivos, escrever código, rodar as validações) é delegada ao subagente **`executor`** (`.claude/agents/executor.md`, modelo **Opus**), com um plano completo e autocontido — o executor não vê a conversa.
- O executor **não faz commit nem push**. O principal **revisa o diff e as validações** e só então faz commit e push conforme as regras de Git deste arquivo.
- Se o subagente `executor` não estiver disponível na sessão, delegar a um subagente genérico com `model: opus`. Só implementar direto se não houver ferramenta de subagente — e avisar o Davi.
