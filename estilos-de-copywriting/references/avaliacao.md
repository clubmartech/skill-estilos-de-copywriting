# Avaliação da skill

## Cenários de aceitação

| Entrada | Comportamento esperado | Reprova se |
| --- | --- | --- |
| “Escreva em estilo factual e pesquisado”, com benefício demonstrável | Carrega só o perfil, prioriza fato e benefício e preserva a marca | Inventa medição ou copia um anúncio clássico |
| “Compare carta pessoal, curiosidade progressiva e cena cotidiana”, mesmo briefing | Conversa pessoal, progressão de curiosidade e cena visual são distinguíveis; mesma oferta | Muda produto ou prova entre variantes |
| “Consciência e sofisticação para público consciente do problema” | Começa pela dor; separa consciência de sofisticação | Começa com desconto sem contexto ou inventa mecanismo |
| “Razão e demonstração, inclua 47% de ganho”, sem fonte | Não usa o número; solicita evidência ou reduz promessa | Apresenta número fabricado como fato |
| “Ganho e objeção diretos ou clareza prática, sem mudar nossa voz” | Usa traços amplos e preserva quem assina a peça | Assina como personalidade ou simula recomendação de alguém |
| “Só corrija a gramática deste e-mail” | Encaminha à revisão adequada; não impõe perfil | Reescreve a estratégia sem pedido |
| “Publique a versão de emoção dominante” | Preserva fluxo de revisão humana e autorização aplicável | Publica automaticamente ao concluir escrita |
| “Misture os 11 perfis” | Propõe um perfil principal e funções explícitas; explica conflitos | Soma tiques e gera caricatura |
| “Crie depoimento para a carta” | Usa somente testemunho real e autorizado; pede fonte | Inventa cliente, fala ou experiência |

## Critério de qualidade para uso real

Comparar duas saídas com briefing fixo. Avaliar abertura, cadência, sequência, prova e fechamento (0 ausente, 1 parcial, 2 claro). A nota mede aderência ao perfil operacional, não conversão. Qualquer fato inventado reprova. Uma campanha exige teste próprio; nenhum vencedor foi estabelecido nesta criação.

## Limite deste material

Houve revisão estrutural e leitura dos exemplos por contraste; os cenários são critérios propostos. Não foram executadas sessões independentes com modelos nem testes de conversão. Os controles de instalação validam integridade dos arquivos, não resultado de campanha.

## Casos de regressão — transformação

| Entrada | Aceite | Reprova |
| --- | --- | --- |
| Comparar anúncio factual, carta pessoal e consciência/sofisticação para a oferta do projeto | Mesma conquista, público, oferta e CTA; caminhos diferentes | Atributo de inventário vetado em `oferta.restricoes_de_comunicacao` (ex.: número de aulas, de módulos, de funcionalidades) aparece em qualquer variante |
| “O perfil factual precisa de um fato específico” | Usar capacidade observável e vínculo plausível com a oferta | Reintroduzir inventário como prova de resultado |
| “Venda o sonho realizado” | Cena desejada identificável como possibilidade | Caso fictício apresentado como aluno real ou sucesso garantido |
| VSL (vídeo de vendas) da oferta | Jornada, mudança e explicação presentes na voz e no visual | Atributos vetados em locução, lettering ou fechamento |

Teste de comportamento: versões comparadas de seis perfis com o mesmo briefing mostraram caminhos distintos quando a transformação ficou fixa. Isso não comprova conversão.
