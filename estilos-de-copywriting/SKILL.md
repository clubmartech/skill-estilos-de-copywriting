---
name: estilos-de-copywriting
description: >-
  Aplica perfis de escrita e persuasão (factual e pesquisado, carta pessoal, curiosidade progressiva, manchete de benefício, razão e demonstração, preocupação existente, cena cotidiana, consciência do leitor, ganho e objeção, clareza prática, emoção dominante) a textos originais, distinguindo ritmo, abertura, argumento, prova e CTA. Use para "escreva como carta pessoal", "copy factual e pesquisada", "compare estilos de copy" ou "recrie esse estilo de escrita". NÃO use para copy genérica sem perfil (`copywriting`), polimento (`copy-editing`) ou definir a voz da marca (`identidade-de-marca`).
license: MIT
metadata:
  author: "Dionatha Rodrigues - Club Martech"
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

## Antes de começar: contexto do projeto

Esta skill se adapta ao seu negócio pelo arquivo de contexto do projeto (`CONTEXTO-DO-PROJETO.md` na raiz
do projeto, ou o caminho em `CONTEXTO_PROJETO`). Campos que ela usa: `marca.nome`, `marca.tom_de_voz`,
`marca.palavras_evitar`, `mercado.idioma`, `mercado.paises`, `publico.principal`, `oferta.produtos`,
`oferta.provas`, `oferta.restricoes_de_comunicacao`, `operacao.regras_do_projeto`.
Se o arquivo não existir ou faltar um campo necessário, pergunte ao usuário só o que faltar para a tarefa
atual e ofereça gravar no arquivo (modelo em `references/contexto-do-projeto.md`). Nunca invente valores.

# Estilos de copywriting

Um perfil de escrita precisa mudar decisões observáveis de escrita: a abertura, o ritmo, a sequência de argumentos e a maneira de provar. Só trocar adjetivos ou acrescentar bordões produz caricatura.

## Método

1. Preserve o briefing existente: leitor, consciência do problema, oferta, objetivo, canal, tamanho, voz de quem assina e fatos comprovados. Pergunte apenas pelo que impede escrever; lacunas opcionais viram premissas explícitas.
2. Se o usuário descreveu o estilo desejado, abra somente o perfil correspondente na tabela. Se não, selecione pela necessidade e explique a escolha em uma frase. Comparação pedida: use o mesmo briefing e as mesmas provas para todos; não melhore a oferta em uma variante.
3. Leia o perfil inteiro. Fixe cinco decisões: tipo de abertura, cadência, percurso persuasivo, prova e fechamento. Para perfis de marketing direto, identifique também o grau de consciência; desejo intenso não dispensa evidência.
4. Produza texto original em português natural. Preserve a intenção dos recursos, sem traduzir slogans ou transplantar referências culturais antigas. Intensidade padrão moderada; aumente somente se couber na marca e no pedido.
5. Releia contra os critérios do perfil. Remova testemunhos, números, garantias, prazos, exclusividade ou experiências pessoais sem fonte. Prova ausente: reduza a promessa ou entregue rascunho com pendência fora do texto copiável.
6. Entregue a peça no formato do canal, com uma nota curta dos recursos aplicados. Em comparação, acrescente diferenças de abordagem e hipótese de teste, sem declarar vencedor por conversão imaginada.

## Transformação antes do inventário

Antes de aplicar qualquer perfil, leia [transformação e jornada](references/transformacao-e-jornada.md). Venda a situação desejada já vivida: o que a pessoa passa a fazer, decidir, compreender ou experimentar. Conecte esse destino ao ponto atual da jornada e explique como a oferta ajuda nessa passagem, sem garantir o resultado.

Características e números não substituem transformação. Só entram quando necessários e permitidos pelo briefing; a restrição específica do produto prevalece inclusive sobre exemplos dos perfis. Consulte `oferta.restricoes_de_comunicacao` no [contexto do projeto](references/contexto-do-projeto.md) para as restrições da oferta em uso. O mesmo destino, fatos e CTA ficam fixos em comparações; cada perfil muda o percurso, não o produto.

## Seletor e referências

Cada arquivo de perfil contém escolha, receita, sinais de voz, exemplo original e teste de fidelidade. São interpretações operacionais, não reprodução de nenhum corpus.

| Necessidade | Abra |
| --- | --- |
| Pesquisa, benefício e elegância factual | [Anúncio factual e pesquisado](references/anuncio-factual-e-pesquisado.md) |
| Carta pessoal e conversa comercial | [Carta pessoal com oferta e resposta](references/carta-pessoal-com-urgencia.md) |
| Fluidez e curiosidade progressiva | [Curiosidade progressiva](references/curiosidade-progressiva.md) |
| Manchetes orientadas ao interesse do leitor | [Manchete de benefício testável](references/manchete-de-beneficio-testavel.md) |
| Razão concreta para acreditar e experimentação | [Razão e demonstração](references/razao-e-demonstracao.md) |
| Entrar na preocupação já existente | [Entrar na preocupação existente](references/entrar-na-preocupacao-existente.md) |
| Cena simples, humana e centrada no produto | [Cena cotidiana do produto](references/cena-cotidiana-do-produto.md) |
| Consciência e sofisticação do mercado | [Consciência e sofisticação](references/consciencia-e-sofisticacao.md) |
| Benefício direto e objeção explícita | [Ganho e objeção diretos](references/ganho-e-objecao-diretos.md) |
| Clareza prática e próximo passo | [Clareza prática](references/clareza-pratica-e-proximo-passo.md) |
| Emoção dominante e benefício concretizado | [Emoção dominante](references/emocao-dominante.md) |
| Integração com o ambiente e validação | [Contexto](references/contexto-do-projeto.md) |
| Cenários para avaliar o comportamento | [Avaliação](references/avaliacao.md) |

## Limites e erros a evitar

- A autoria da peça é de quem a assina. Nunca apresente saída gerada como citação, recomendação ou texto de terceiro.
- Preserve a voz documentada da marca. Quando houver conflito, aproveite a arquitetura persuasiva e ajuste a expressão.
- Use um perfil principal. Mistura só quando pedida ou justificada: no máximo um perfil secundário, com função explícita, como consciência + ritmo.
- Não copie anúncios, cartas ou livros protegidos de ninguém. Não use falsas notícias, vergonha, urgência inventada, promessa clínica ou de rentabilidade para intensificar emoção.
- Uma boa peça é hipótese até ser testada. Revisão editorial e humana precede publicação; escrever não autoriza enviar, publicar ou gastar.

## Conecta com

| Quando o trabalho for… | Vá para |
| --- | --- |
| Escrever copy sem perfil de escrita | `copywriting` (se instalada) |
| Definir oferta, preço, bônus ou garantia | `offers` (se instalada) |
| Preservar voz e identidade | [identidade-de-marca](../identidade-de-marca/SKILL.md) |
| Polir texto pronto sem mudar a abordagem | `copy-editing` (se instalada) |
| Produzir no formato de um canal | A skill de produção do canal do seu projeto (e-mail, página, anúncio, vídeo), se houver; passe briefing, perfil e evidências |
| Medir diferença entre variantes | `ab-testing` (se instalada) |
