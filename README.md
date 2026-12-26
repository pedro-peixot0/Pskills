# Minhas skills

Skills de desenvolvimento para o Claude Code, com base nas do [Matt Pocock](https://github.com/mattpocock/skills).

## Instalar

```bash
claude plugin marketplace add pedro-peixot0/Pskills
claude plugin install pedro@pedro-skills
```

Para atualizar:

```bash
claude plugin marketplace update pedro-skills
claude plugin update pedro@pedro-skills
```

Não instale junto o plugin do Matt: as skills copiadas dele apareceriam duas vezes.

## Fluxo

Rode `/pedro:setup-matt-pocock-skills` uma vez por repositório, para dizer onde ficam as specs e as tasks. Depois, a cada tarefa:

1. `/pedro:desenhar-solucao <o que mudar>`: a IA investiga e propõe a solução num diagrama, e você corrige. O que você precisou explicar fica guardado na pasta `contexto/` do seu projeto, e ela lê essas notas na próxima vez.
2. `/pedro:to-spec`: transforma a conversa em spec.
3. `/pedro:to-tickets`: corta a spec em tasks verticais, com o que bloqueia cada uma.
4. `/pedro:implement-spec`: roda um agente por task livre, junta tudo e revisa.

Em mudança pequena, vá do passo 1 direto para `/pedro:implement`.

## Origem

| Skill | Origem |
| --- | --- |
| `desenhar-solucao` | Minha. Substitui `grill-me` e `grill-with-docs` |
| `to-spec`, `to-tickets`, `implement-spec`, `implement`, `code-review`, `tdd`, `codebase-design`, `domain-modeling`, `setup-matt-pocock-skills` | Matt Pocock, commit `688f28b`, sem alteração |

As skills do Matt usam a licença MIT, em [LICENSE-mattpocock](./LICENSE-mattpocock).

## O que não entra aqui

Este repositório é público. Notas de contexto, specs e nomes de sistemas de empresas ficam nos repositórios delas.

## Pendências

- `implement-spec` supõe um repositório só. Falta adaptar para um guarda-chuva com submódulos.
