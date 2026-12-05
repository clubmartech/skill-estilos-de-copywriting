# estilos-de-copywriting

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Conteúdo editorial**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Aplica perfis de escrita e persuasão (factual e pesquisado, carta pessoal, curiosidade progressiva, manchete de benefício, razão e demonstração, preocupação existente, cena cotidiana, consciência do leitor, ganho e objeção, clareza prática, emoção dominante) a textos originais, distinguindo ritmo, abertura, argumento, prova e CTA.

**Quando usar.** Use para "escreva como carta pessoal", "copy factual e pesquisada", "compare estilos de copy" ou "recrie esse estilo de escrita".

**Quando não usar.** NÃO use para copy genérica sem perfil (`copywriting`), polimento (`copy-editing`) ou definir a voz da marca (`identidade-de-marca`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Prepare o briefing: leitor, oferta, fatos e provas autorizadas, canal e tamanho.
2. Descreva o estilo desejado em palavras (por exemplo 'carta pessoal', 'factual e pesquisado', 'ganho e objeção') ou peça uma comparação.
3. Em comparações, o produto, as provas e o CTA ficam fixos; só o percurso persuasivo muda.
4. Revise a nota de recursos aplicados e teste as variantes antes de eleger uma.

## Exemplo

**Pedido ao agente:**

> Escreve o e-mail de lançamento de um curso de panificação artesanal para padeiros da Cidade do México em dois estilos: carta pessoal e anúncio factual.

**O que você recebe:**

Duas versões com o mesmo público, oferta e CTA. A carta pessoal abre numa situação reconhecível e responde com prova real; a factual abre num detalhe verificável do programa e desenvolve benefício e evidência. Nota curta das diferenças, hipótese de teste e pendência: nenhum depoimento entra sem autorização.

## O que vem no repositório

```
SKILL.md
references/
  anuncio-factual-e-pesquisado.md
  avaliacao.md
  carta-pessoal-com-urgencia.md
  cena-cotidiana-do-produto.md
  clareza-pratica-e-proximo-passo.md
  consciencia-e-sofisticacao.md
  contexto-do-projeto.md
  curiosidade-progressiva.md
  emocao-dominante.md
  entrar-na-preocupacao-existente.md
  ganho-e-objecao-diretos.md
  interface.md
  manchete-de-beneficio-testavel.md
  razao-e-demonstracao.md
  transformacao-e-jornada.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `marca.nome` | Empresa Exemplo |
| `marca.tom_de_voz` | ex.: direto e próximo; técnico e sóbrio; divertido |
| `marca.palavras_evitar` | termos que a marca não usa |
| `mercado.idioma` | ex.: pt-BR, pt-PT, es-MX, en-US |
| `mercado.paises` | ex.: Brasil; Portugal; México; Estados Unidos |
| `publico.principal` | quem compra/usa, em uma frase |
| `oferta.produtos` | lista curta com nome e para quem |
| `oferta.provas` | números e casos que podem ser citados, cada um com fonte |
| `oferta.restricoes_de_comunicacao` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.regras_do_projeto` | arquivo de regras/guardrails do projeto, se houver |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-estilos-de-copywriting
cd skill-estilos-de-copywriting
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `estilos-de-copywriting` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`identidade-de-marca`](https://github.com/clubmartech/skill-identidade-de-marca)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
