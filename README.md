# Impacto dos Desafios de Bem-Estar no engajamento e retenção (case PM3Fit)

Case de análise de negócios sobre o PM3Fit, aplicativo de saúde e bem-estar que lançou uma nova funcionalidade de desafios semanais de atividade física, sono e saúde mental. O projeto avalia se os desafios aumentaram o engajamento e a retenção, quais tipos de desafio têm mais adesão e quais perfis de usuário mais participam.

## Problema de negócio

O time de produto lançou os desafios com a meta de aumentar o engajamento em 20% em 6 meses, mas não sabe se a funcionalidade contribui para isso. Sem essa resposta, há risco de manter investimento em uma funcionalidade sem efeito e não há base para personalizar os desafios por perfil de usuário.

**Pergunta principal:** os desafios aumentaram o engajamento e a retenção dos usuários?

## Estrutura da análise

O problema foi estruturado com SCQA e árvore de hipóteses antes da análise dos dados. Cada hipótese define métrica, comparação, período e critério.

| Pilar | Hipótese | Status |
|---|---|---|
| 1. Impacto | 1.1 Participantes aumentam mais as atividades semanais que não participantes | Primeira versão concluída |
| | 1.2 Participantes têm menor taxa de churn que não participantes | Primeira versão concluída (descritiva, sem teste estatístico) |
| 2. Desafios mais populares | 2.1 e 2.2 Desafios de alta intensidade têm adesão e conclusão menores que os de baixa intensidade e saúde mental | A fazer |
| 3. Perfil dos participantes | 3.1 Idade, 3.2 distância da academia e 3.3 plano pago ou grátis influenciam a adesão | A fazer |

## Dados

Base de dados: atividades, desafios, participação em desafios, check-ins e posts, planos, perfil do usuário e visitas semanais à academia.

A base contém 1.000 usuários, 50 desafios. 400 usuários participaram dos desafios e 600 não participaram. O histórico de atividades e check-ins vai de janeiro de 2023 a novembro de 2024.

Visitas à academia e nível de sedentarismo ficaram fora das métricas de engajamento porque não medem o uso do aplicativo. Check-ins também ficaram fora como métrica principal de engajamento porque cerca de 82% coincidem com o registro de atividades.

## Hipótese 1.1 - Participantes aumentam mais as atividades semanais que não participantes?

### Contexto

Os desafios ocorreram de 01/08/2023 a 16/07/2024 e qualquer usuário podia participar por escolha própria. Como não houve sorteio, comparar apenas o antes e depois dos participantes mistura o efeito dos desafios com mudanças que ocorreriam de qualquer forma, como sazonalidade e variação geral de uso do aplicativo.

Para separar os dois efeitos, foi usada a diferença em diferenças (DiD). O método compara a variação das atividades dos participantes com a variação dos não participantes no mesmo período. A variação dos não participantes representa o que teria acontecido aos participantes sem os desafios, desde que os dois grupos seguissem tendências paralelas antes do início.

A métrica é a média de atividades registradas por usuário por semana, contando zero nas semanas sem registro.

### Hipóteses estatísticas

- **Hipótese nula (H0):** o efeito dos desafios é zero. A variação das atividades semanais dos participantes é igual à dos não participantes.
- **Hipótese alternativa (H1):** o efeito dos desafios é diferente de zero. A variação dos participantes difere da dos não participantes.

O teste é bilateral, com nível de significância de 5%. Se o p-valor for menor que 0,05 (ou o intervalo de confiança de 95% não incluir o zero), rejeita-se H0. Caso contrário, não há evidência suficiente para rejeitá-la, o que não prova que o efeito seja zero.

### Método e amostra

Diferença em diferenças entre 354 participantes e 506 não participantes, comparando duas janelas de 10 semanas: antes do primeiro desafio (22/05/2023 a 24/07/2023) e depois do último (22/07/2024 a 23/09/2024). Erro padrão agrupado por usuário.

A amostra reúne os 860 usuários que já tinham entrado no aplicativo em 22/05/2023, início da janela anterior. Os usuários que entraram depois não têm observações antes dos desafios e ficaram de fora.

### Resultado

| Grupo | Antes | Depois | Variação |
|---|---|---|---|
| Participantes | 0,0927 | 0,1102 | +0,0175 |
| Não participantes | 0,0990 | 0,1018 | +0,0028 |

- **Comparação simples antes e depois:** olhando só os participantes, a variação seria de +0,0175 (cerca de 19% sobre o nível anterior). Esse número inclui a variação que também ocorreu entre os não participantes, por isso superestima o efeito.
- **Efeito estimado (DiD):** +0,0147 atividade por usuário por semana, cerca de 16% sobre o nível anterior dos participantes.
- **Significância:** p-valor de 0,14, intervalo de confiança de 95% de -0,005 a +0,034.
- **Decisão sobre H0:** como o p-valor (0,14) é maior que 0,05 e o intervalo inclui o zero, não se rejeita H0.
- **Tendências paralelas:** sem diferença detectável antes dos desafios (p = 0,518), com teste limitado a 10 semanas.

**Interpretação:** os dados não confirmam nem descartam o efeito. O resultado é inconclusivo.

**Recomendação:** não remover a funcionalidade com base nesse resultado. Para uma resposta confiável, rodar um experimento com sorteio de quem recebe os desafios. Para detectar um efeito de 16% (cerca de +0,015 atividade por usuário por semana), com poder de 80%, nível de 5% e o desvio padrão observado na base, seriam necessários cerca de 800 usuários por grupo se todos os convidados participassem, e cerca de 4.800 convidados por grupo se a adesão for de 40%, como na base atual.

### Limitações da base para medir o efeito

- **Métrica de baixa ocorrência:** a média é de cerca de 0,1 atividade por usuário por semana, e 39% dos usuários não registraram nenhuma atividade nas 10 semanas anteriores. Com poucos eventos por usuário, a variação aleatória entre semanas é grande em relação ao efeito que se quer medir (+0,0147). Esse é o principal motivo de o intervalo de confiança ser largo.
- **Intervalo de confiança amplo:** o intervalo vai de -0,005 a +0,034, o que equivale a cerca de -5% a +37% sobre o nível anterior dos participantes. Ele é compatível tanto com efeito nulo quanto com efeito relevante para o negócio.
- **Amostra pequena para essa métrica:** 354 participantes e 506 não participantes geram um erro padrão de cerca de 0,010. Com esse erro, o menor efeito detectável com 80% de poder é de cerca de +0,028 atividade por usuário por semana, ou 30% sobre o nível anterior dos participantes, quase o dobro do efeito de 16% que se quer medir.
- **Participação por escolha:** usuários mais motivados podem ter escolhido participar, e o DiD só corrige essa diferença se ela for estável ao longo do tempo.
- **Teste de tendências paralelas curto:** o teste usa apenas 10 semanas antes dos desafios. A ausência de diferença detectada nesse período não garante que as tendências seriam paralelas depois.
- **Janelas de 10 semanas:** o resultado depende das semanas escolhidas e não mostra se o efeito cresce ou some ao longo dos meses.

## Hipótese 1.2 - Participantes têm menor taxa de churn que não participantes?

### Contexto

A base não tem data de cancelamento. Por isso, o churn foi definido por inatividade: o usuário é considerado churn quando passa mais de 120 dias sem atividade e não volta até o fim da base. A data de churn é a data da última atividade.

A hipótese 1.1 usou diferença em diferenças. Na 1.2, o desenho mudou para uma comparação de curvas de retenção, porque o churn definitivo não tem um período "antes" comparável: um usuário só pode sair uma vez.

### Hipóteses

- **Hipótese nula (H0):** a taxa de churn dos participantes é igual à dos não participantes.
- **Hipótese alternativa (H1):** a taxa de churn dos participantes é diferente da dos não participantes.

Nesta versão, a comparação é descritiva. Não foi feito teste estatístico, então não há decisão formal sobre H0.

### Definição do corte de 120 dias

Para escolher o limite de inatividade, foi calculado o tempo de retorno: o intervalo, em dias, entre duas atividades consecutivas do mesmo usuário em dias distintos. A análise usou 11.991 intervalos.

| Percentil | Dias |
|---|---|
| P50 (mediana) | 27 |
| P80 | 80 |
| P90 | 120 |
| P95 | 161 |

O corte adotado foi o P90, de 120 dias. Um corte menor classificaria como churn pausas comuns: no P50, metade dos retornos observados passaria do limite. Um corte maior reduz esse erro, mas exige mais tempo de observação, porque usuários com última atividade a menos de X dias do fim da base não podem ser classificados.

### Método

- **Coortes:** os participantes entram na coorte do mês do primeiro desafio (agosto de 2023 a julho de 2024). Os não participantes entram nos mesmos meses de referência em que forem elegíveis, e o mesmo usuário pode aparecer em mais de uma coorte. Os não participantes foram ponderados para que cada mês de referência tenha o mesmo peso nos dois grupos.
- **Elegibilidade:** pelo menos uma atividade nos 120 dias anteriores ao mês de referência, nos dois grupos. Com essa regra, entram 328 dos 400 participantes.
- **Retenção:** o usuário está retido no mês N se tiver atividade N meses ou mais após o mês de referência. Entram apenas os meses até 02/08/2024 (fim da base menos 120 dias).

### Resultado

| Mês | Participantes | Não participantes | Diferença (p.p.) | Participantes na conta |
|---|---|---|---|---|
| 3 | 93,9% | 95,1% | -1,2 | 297 |
| 6 | 92,3% | 92,7% | -0,4 | 221 |
| 9 | 88,6% | 88,7% | -0,1 | 132 |

Até o mês 9, as curvas ficam próximas e se alternam: os participantes têm retenção maior em alguns meses (por exemplo, 1 e 5) e menor em outros (por exemplo, 3 e 7). Nos meses 3, 6 e 9, a diferença é de no máximo 1,2 ponto percentual. Os meses 10 a 12 ficaram de fora pelo número reduzido de participantes.

**Interpretação:** os dados não mostram que participantes de desafios tenham mais ou menos churn que não participantes.

### Limitações

- **Sem teste estatístico:** a diferença entre as curvas não foi testada. Com cerca de 300 participantes ou menos por mês, diferenças de 1 ponto percentual estão provavelmente dentro da variação aleatória.
- **Retenção perto do teto:** pela definição usada, qualquer atividade futura conta como retenção. Com atividade rara e espalhada no tempo, quase todos os usuários voltam em algum momento, e a retenção fica acima de 88%. Isso deixa pouco espaço para diferença entre os grupos.
- **Participação por escolha:** a participação não foi sorteada, e usuários mais motivados podem ter escolhido participar.
- **Diferença na regra de entrada:** o participante comprovadamente usou o app no mês de referência, o que não é exigido do não participante. Esse viés tende a favorecer os participantes. Como as curvas ficaram iguais mesmo assim, ele não altera a conclusão de ausência de diferença.
- **Observações repetidas:** o mesmo não participante pode estar em várias coortes, e essas observações não são independentes.
- **Participantes excluídos:** 72 participantes não tinham atividade nos 120 dias anteriores ao primeiro desafio e ficaram fora da comparação.
- **Corte de churn:** cerca de 10% dos intervalos observados passam de 120 dias, então parte dos usuários classificados como churn pode estar em pausa longa. O cálculo usa só intervalos de usuários que voltaram, o que tende a subestimar o P90 real.

## Aprendizados do projeto até aqui

- **Avaliar a métrica antes do método.** A baixa frequência da métrica (média perto de 0,1 atividade por usuário por semana, com 39% dos usuários sem registro na janela anterior) só ficou clara depois da estimativa. Nos próximos projetos, a distribuição da métrica e a proporção de zeros entram no planejamento da análise, antes da escolha do método.
- **Estimar o poder da análise antes de rodá-la.** Com o erro padrão desta análise (cerca de 0,010), a base só detectaria, com 80% de poder, efeitos de cerca de 30% sobre o nível anterior dos participantes. Calcular o efeito mínimo detectável no início mostra se a base consegue responder a pergunta ou se o resultado tende a ser inconclusivo.
- **Resultado inconclusivo também é resultado.** Com p = 0,14 e intervalo de confiança de -0,005 a +0,034, a conclusão correta é não rejeitar H0 e não afirmar nem descartar o efeito. O valor da análise está em dizer isso com clareza e recomendar o experimento com sorteio.
- **Participação por escolha limita a conclusão.** Sem sorteio, o DiD depende de os grupos terem tendências paralelas, e o teste feito cobre apenas 10 semanas. Uma janela anterior maior fortaleceria essa verificação.
- **Definir churn quando não há cancelamento.** Sem data de cancelamento, o critério de churn depende do intervalo normal entre atividades. Medir esse intervalo antes evita classificar como churn pausas comuns no uso do app.
- **Checar se a métrica tem espaço para variar.** Com retenção acima de 88% nos dois grupos, a diferença máxima possível já era pequena. A escala da métrica entra no planejamento junto com a frequência dos eventos.

## Ambiente

Desenvolvido no Databricks Free Edition, com o repositório conectado ao GitHub por Git folder. O notebook usa células SQL e Python.

Para reproduzir:

1. Crie uma conta gratuita no Databricks Free Edition.
2. Obtenha os sete CSVs no material do desafio prático do curso da PM3.
3. Carregue cada CSV como tabela (Catalog > Create table > upload), no catálogo `workspace` e no schema `pm3`, com o mesmo nome do arquivo sem a extensão: `activities_dataset`, `challenges_dataset`, `desafio_usuario_dataset`, `user_app`, `user_plan`, `users_dataset` e `weekly_gym_visits_aggregated_dataset`.
4. Importe o repositório por uma Git folder e execute `desafio_pm3.ipynb` em ordem.

## Ferramentas e conteúdo

Databricks, SQL, Python (PySpark e pandas).

- `desafio_pm3.ipynb`: notebook com a análise, exportado sem as saídas das células.
