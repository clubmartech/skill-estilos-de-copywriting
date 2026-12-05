# Contexto do projeto — estilos de copywriting

Habilidade transferível, não uma skill de canal. Reúne perfis em referências para evitar vários `description`
concorrentes. O que depende do seu negócio fica no `CONTEXTO-DO-PROJETO.md` (ou em `CONTEXTO_PROJETO`).

## Entrada e passagem

- Usa o contexto de linguagem, marca e negócio fornecido pela camada de interfaces. Não substitui a voz assinada nem as crenças documentadas.
- A skill de produção do canal continua responsável pelo formato. Passe briefing, perfil escolhido, decisões de escrita, evidências, texto e pendências.
- `copywriting` e `copy-editing` são skills de outro pacote, não alteradas aqui. Publicação exige revisão editorial e humana conforme as regras do projeto (`operacao.regras_do_projeto`), se houver.

## Campos usados

| Campo | Para que serve | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `marca.nome` | quem assina a peça | Empresa Exemplo | recomendado |
| `marca.tom_de_voz` | a voz que o perfil de escrita não pode sobrescrever | direto e próximo | recomendado |
| `marca.palavras_evitar` | termos vetados na peça | "revolucionário", "garantido" | não |
| `mercado.idioma` / `mercado.paises` | variante do português e referências culturais (não transplantar anúncios antigos de outro país) | pt-PT; Portugal | recomendado |
| `publico.principal` | o leitor e seu nível de consciência | gerentes de loja de bairro | sim |
| `oferta.produtos` | o que se vende e o destino da transformação | consultoria de 6 semanas | sim |
| `oferta.provas` | números e depoimentos autorizados; só estes podem entrar | 3 casos com autorização escrita | não (sem eles, reduza a promessa) |
| `oferta.restricoes_de_comunicacao` | atributos que a comunicação da oferta não pode usar como argumento, prova, título ou CTA (decisão da marca) | não citar número de aulas nem formato de entrega | não |
| `operacao.regras_do_projeto` | guardrails de publicação | arquivo de regras do projeto | não |

Campo novo, criado para esta skill: `oferta.restricoes_de_comunicacao`.

## Sem o campo

- Sem `publico.principal` ou `oferta.produtos`: pergunte antes de escrever; sem leitor e oferta o perfil vira só ornamento.
- Sem `oferta.provas`: nenhum número, depoimento, garantia ou prazo entra; entregue rascunho com pendência fora do texto copiável.
- Sem `oferta.restricoes_de_comunicacao`: pergunte uma vez se há atributos que a marca não quer destacar; sem resposta, siga a regra da skill (transformação antes de inventário).

## Regra de transformação e restrições da oferta

Vender a situação desejada já vivida, conectar com a jornada do leitor e demonstrar a mudança vale para todos os perfis, inclusive os de maior apego a fatos (anúncio factual, razão e demonstração). Quando o projeto registra restrições de comunicação da oferta, elas valem para todos os perfis, em título, argumento, prova, locução, lettering e CTA. Especificidade vem da mudança observável, da situação e da explicação, sem trocar um inventário vetado por outro número de inventário. Dados e condições necessários a uma consulta factual ou à etapa contratual não são peça promocional; a restrição não autoriza ocultar condições de compra exigidas pela lei do mercado.

## Estado

Em prova. O conjunto ainda não foi avaliado em campanha real. Não confundir completude de arquivos com eficácia comprovada.
