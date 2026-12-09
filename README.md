# Impacto dos Desafios de Bem-Estar no engajamento (case PM3Fit)

Case de análise de negócios sobre um aplicativo de saúde e bem-estar que lançou uma funcionalidade de desafios. A pergunta é se participar dos desafios aumenta a atividade dos usuários no app. O case vem do curso para Analista de Dados da PM3, e os dados não estão neste repositório.

## Pergunta de negócio

Os Desafios de Bem-Estar aumentaram a média de atividades por usuário por semana?

## Método

- **Estruturação do problema:** SCQA e árvore de hipóteses (MECE), antes de abrir os dados.
- **Preparação dos dados:** SQL e Python (PySpark e pandas) no Databricks. A base tem uma linha por usuário e semana, com 1.000 usuários e 20 meses de atividades.
- **Estimador:** diferença em diferenças (capítulo 13 do livro *Causal Inference for the Brave and True*, na versão em português). Compara a variação de atividades dos participantes com a dos não participantes, entre duas janelas de 10 semanas.
  - Antes: 22/05/2023 a 24/07/2023, anterior ao primeiro desafio.
  - Depois: 22/07/2024 a 23/09/2024, posterior ao último desafio.
  - Entraram só usuários presentes na base desde 22/05/2023: 860 usuários, sendo 354 participantes e 506 não participantes.
- **Verificação da suposição de tendências paralelas:** regressão `atividades ~ semana * participante` no período anterior aos desafios, com erro padrão agrupado por usuário.
- **Significância do efeito:** regressão `atividades ~ participante * periodo`, com erro padrão agrupado por usuário.

## Resultados

| Grupo | Antes | Depois | Variação |
|---|---|---|---|
| Participantes | 0,0927 | 0,1102 | +0,0175 |
| Não participantes | 0,0990 | 0,1018 | +0,0028 |

- **Diferença em diferenças:** +0,0147 atividade por usuário por semana, cerca de 16% sobre o nível anterior dos participantes.
- **Significância:** p-valor de 0,14 e intervalo de confiança de 95% de -0,005 a +0,034.
- **Tendências paralelas:** diferença de inclinação de 0,0015 atividade por semana antes dos desafios, com p-valor de 0,518. Não há diferença detectável, mas o teste cobre só 10 semanas.

![Contrafactual](contrafactual.png)

## Interpretação

O resultado é inconclusivo. Não é possível rejeitar a hipótese de que os desafios não tiveram efeito, e os dados também são compatíveis com um aumento superior a 30%. Isso não mostra que os desafios não funcionam. Mostra que a medição não tem precisão suficiente, principalmente porque a métrica é rara: 39% dos usuários não registraram nenhuma atividade nas 10 semanas anteriores aos desafios.

## Limitações

- A participação não foi sorteada, então usuários mais motivados podem ter escolhido participar.
- A análise mede o efeito que permaneceu depois do fim dos desafios, não o efeito durante a participação.
- O período "depois" começa na mesma data para todos, e mistura usuários que fizeram o primeiro desafio quase um ano antes com outros que terminaram há poucas semanas.

## Recomendação

Um resultado inconclusivo não justifica remover a funcionalidade. Para obter uma resposta confiável, a recomendação é um experimento com sorteio de quem recebe os desafios, analisado pelo grupo sorteado (intenção de tratar). Pela estimativa com os dados atuais, seriam necessários cerca de 4.000 usuários por grupo para detectar um efeito de 16%, considerando que cerca de 40% dos convidados participam.

## Próximos passos

- Aplicar o método do capítulo 24 (diferença em diferenças com adoção escalonada e estudo de eventos), usando a data de início de cada participante e todas as semanas da base.
- Analisar tipos de desafio e perfil dos participantes (faixa etária).

## Conteúdo do repositório

- `desafio_pm3.ipynb`: notebook do Databricks com a análise (exportado sem as saídas das células).