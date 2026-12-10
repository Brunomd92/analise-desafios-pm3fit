# Impacto dos Desafios de Bem-Estar no engajamento (case PM3Fit)

Case de análise de negócios sobre o PM3Fit, aplicativo de saúde e bem-estar que lançou desafios diários e semanais de atividade física, sono e saúde mental. O projeto avalia se os desafios aumentaram o engajamento e a retenção, quais tipos de desafio têm mais adesão e quais perfis de usuário mais participam.

**Resultado atual:** os participantes aumentaram a média de atividades semanais cerca de 16% a mais que os não participantes, mas o efeito não é estatisticamente significativo (p = 0,14). O resultado é inconclusivo e está detalhado abaixo.

## Problema de negócio

O time de produto lançou os desafios com a meta de aumentar o engajamento em 20% em 6 meses, mas não sabe se a funcionalidade contribui para isso. Sem essa resposta, há risco de manter investimento em uma funcionalidade sem efeito e não há base para personalizar os desafios por perfil de usuário.

**Pergunta principal:** os desafios aumentaram o engajamento e a retenção dos usuários?

## Estrutura da análise

O problema foi estruturado com SCQA e árvore de hipóteses antes da análise dos dados. Cada hipótese define métrica, comparação, período e critério.

| Pilar | Hipótese | Status |
|---|---|---|
| 1. Impacto | 1.1 Participantes aumentam mais as atividades semanais que não participantes | Primeira versão concluída |
| | 1.2 Participantes têm menor taxa de churn que não participantes | A fazer |
| 2. Desafios mais populares | 2.1 e 2.2 Desafios de alta intensidade têm adesão e conclusão menores que os de baixa intensidade e saúde mental | A fazer |
| 3. Perfil dos participantes | 3.1 Idade, 3.2 distância da academia e 3.3 plano pago ou grátis influenciam a adesão | A fazer |

## Dados

Sete tabelas em CSV: atividades, desafios, participação em desafios, check-ins e posts, planos, perfil do usuário e visitas semanais à academia. São 1.000 usuários, 50 desafios e cerca de 500 participações.

Visitas à academia e nível de sedentarismo ficaram fora das métricas de engajamento porque não medem o uso do aplicativo. Check-ins também ficaram fora como métrica principal porque cerca de 82% coincidem com o registro de atividades.

## Resultado da hipótese 1.1

Diferença em diferenças entre 354 participantes e 506 não participantes, comparando duas janelas de 10 semanas: antes do primeiro desafio (22/05/2023 a 24/07/2023) e depois do último (22/07/2024 a 23/09/2024). Erro padrão agrupado por usuário.

| Grupo | Antes | Depois | Variação |
|---|---|---|---|
| Participantes | 0,0927 | 0,1102 | +0,0175 |
| Não participantes | 0,0990 | 0,1018 | +0,0028 |

- **Efeito estimado:** +0,0147 atividade por usuário por semana, cerca de 16% sobre o nível anterior dos participantes.
- **Significância:** p-valor de 0,14, intervalo de confiança de 95% de -0,005 a +0,034.
- **Tendências paralelas:** sem diferença detectável antes dos desafios (p = 0,518), com teste limitado a 10 semanas.

**Interpretação:** os dados não confirmam nem descartam o efeito. A métrica é rara (39% dos usuários não registraram atividade nas 10 semanas anteriores), o que reduz a precisão. A participação não foi sorteada, então usuários mais motivados podem ter escolhido participar.

**Recomendação:** não remover a funcionalidade com base nesse resultado. Para uma resposta confiável, rodar um experimento com sorteio de quem recebe os desafios. Pela estimativa atual, seriam necessários cerca de 4.000 usuários por grupo para detectar um efeito de 16%.

## Próximos passos

- Diferença em diferenças com adoção escalonada, usando a semana do primeiro desafio de cada usuário.
- Hipótese 1.2 (churn) e pilares 2 e 3.
- Caso o efeito seja confirmado, modelo de segmentação para recomendar desafios por perfil.

## Atualizações

- dd/mm/aaaa: hipótese 1.1 concluída (primeira versão). [post no LinkedIn](link)

## Ferramentas e conteúdo

Databricks, SQL, Python (PySpark e pandas).

- `desafio_pm3.ipynb`: notebook com a análise (exportado sem as saídas das células).
