# Relatório de Análise Inferencial: Pressão Acadêmica e Estresse Discente

**Disciplina:** Análise Inferencial

**Aluna:** Luzia Vitória Freitas Loiola

**Professor:** MANOEL FERREIRA DOS SANTOS NETO

## 1. Introdução

A saúde mental e o bem-estar dos estudantes são pilares essenciais para o sucesso acadêmico e a qualidade de vida na universidade. Esse ambiente, marcado por exigências intensas e competitividade, costuma ser associado a níveis elevados de estresse. Este relatório investiga a associação estatística entre a pressão acadêmica percebida e o estresse relatado pelos discentes.

## 2. Metodologia

### 2.1 Definição do Problema e Processo Gerador de Dados (PGD)

A base conceitual deste estudo é o Processo Gerador de Dados (PGD). O PGD é o mecanismo teórico, físico ou comportamental — uma "caixa preta" — que produz os dados observáveis. Na inferência estatística, distinguimos a Realidade (a causa: distribuições de probabilidade teóricas e parâmetros fixos, porém desconhecidos) da Observação (o efeito: a amostra específica coletada).

Analogamente ao experimento da "Urna", in que estimamos a proporção de bolas coloridas a partir de retiradas sucessivas, tratamos a população discente como a urna e os dados coletados como as bolas extraídas. Matematicamente, consideramos que os dados são realizações de variáveis aleatórias independentes e identicamente distribuídas (i.i.d.), representadas por:

$$z_i \sim P(Z)$$

Dessa forma, o PGD define o suporte dos dados, as probabilidades de ocorrência e as dependências entre as variáveis. O teste de hipóteses avalia se os padrões observados na amostra refletem regras do PGD ou resultam apenas da variação amostral.

### 2.2 Coleta e Descrição do Dataset

Os dados foram obtidos do *Student Stress, Sleep & Screen Time Dataset* (Kaggle), de autoria de Arpita Bhaskar. As variáveis centrais selecionadas para o teste de independência são:

* `academic_pressure` (Pressão Acadêmica): Variável categórica ordinal (Low, Medium, High).
* `stress_level` (Nível de Estresse): Variável categórica ordinal (Low, Medium, High).

### 2.3 Plano Amostral e Estratégia de Análise

A análise utilizou uma amostra de tamanho $n=133$, coletada por sorteio aleatório simples (`sample`) a partir do conjunto original. O cálculo de poder indicou que, para um efeito médio ($w = 0,30$) com $80\%$ de poder estatístico e $\alpha = 0,05$, o tamanho mínimo para uma tabela de contingência $3\times3$ (4 graus de liberdade) seria de 133 indivíduos, tornando a amostra teoricamente limítrofe, mas suficiente.

A análise foi realizada em duas etapas para preservar a fidelidade aos dados e cumprir as condições de aplicação:

1. **Análise Ampla ($3\times3$):** Exploração das categorias originais do dataset.
2. **Análise Corretiva via Agrupamento ($2\times2$):** Estratégia para contornar frequências esperadas baixas, colapsando `Low` e `Medium` em um único estrato (`Low/Medium`).

As manipulações de dados foram feitas em Python, com `pandas` e `scipy.stats`, sustentando a abordagem nos conceitos de amostragem aprendidos na disciplina.

---

## 3. Resultados

### 3.1 Etapa 1: Análise Exploratória e Tabela de Contingência Original ($3\times3$)

A tabela de frequência cruzada abaixo apresenta a distribuição dos 133 estudantes conforme os níveis originais relatados de pressão e estresse.

| Pressão Acadêmica | Estresse: High | Estresse: Low | Estresse: Medium | **Total** |
| --- | --- | --- | --- | --- |
| **High** | 6 | 4 | 42 | **52** |
| **Low** | 5 | 4 | 26 | **35** |
| **Medium** | 5 | 6 | 35 | **46** |
| **Total** | **16** | **14** | **103** | **133** |

Observa-se uma concentração expressiva de alunos no nível "Medium" de estresse em todas as faixas de pressão acadêmica.

### 3.2 Estimação Pontual e Intervalar (Média de Horas de Sono)

Para cumprir as etapas de estimação de parâmetros do Processo Gerador de Dados (PGD), isolou-se a variável quantitativa contínua `sleep_hours` a partir da amostra aleatória obtida ($n=133$). Como o desvio padrão da população real ($\sigma$) é desconhecido, utilizou-se a distribuição $t$ de Student para realizar as inferências sobre a média populacional ($\mu$).

#### 3.2.1 Estimação Pontual
O estimador pontual não viesado para a média populacional é a própria média amostral ($\bar{X}$). Com base nos dados calculados a partir do subconjunto sorteado, foram estabelecidas as seguintes estimativas pontuais para o tempo de repouso e a variabilidade do sono dos discentes:
* **Média Amostral ($\bar{X}$):** 6,69 horas (Estimativa Pontual de $\mu$)
* **Desvio Padrão Amostral ($s$):** 1,41 horas

#### 3.2.2 Estimação Intervalar
Adotando um nível de confiança de $95\%$ ($\alpha = 0,05$) com $gl = 132$ graus de liberdade ($n - 1$) e um erro padrão da média calculado em $0,1221$, construiu-se o Intervalo de Confiança (IC) bidirecional para a média populacional por meio da formulação matemática:

$$IC(\mu)_{1-\alpha} = \bar{X} \pm t_{\alpha/2, n-1} \times \left(\frac{s}{\sqrt{n}}\right)$$

Substituindo os valores computados no modelo:

$$IC(\mu)_{95\%} = 6,69 \pm 1,978 \times 0,1221 = (6,4457, 6,9288)$$

**Interpretação Estatística:** Com um nível de confiança de $95\%$, estima-se que a verdadeira média populacional ($\mu$) de horas de sono dos estudantes universitários esteja compreendida no intervalo de **6,4457** a **6,9288** horas diárias. Do ponto de vista prático, nota-se que mesmo o limite superior do intervalo construído não atinge o patamar mínimo recomendado de 7 a 8 horas de descanso diárias. Isso evidencia estatisticamente uma realidade de privação severa de repouso na população estudada.

### 3.3 Teste de Independência Qui-Quadrado ($3\times3$)

Formulamos as hipóteses para o cenário original:

* $H_0$: A pressão acadêmica e o nível de estresse são independentes no PGD.
* $H_1$: Existe dependência/associação entre as variáveis no PGD.

Os resultados obtidos foram:

* **Estatística Qui-Quadrado ($\chi^2$):** 1,0410
* **Graus de Liberdade ($gl$):** $(3-1) \times (3-1) = 4$
* **P-valor:** 0,9035

Adotando o nível de significância de 5% ($\alpha = 0,05$), o p-valor ($0,9035$) é substancialmente superior ao limite crítico. Não rejeitamos a hipótese nula ($H_0$).

### 3.4 Verificação das Condições de Aplicação (A Regra dos 5)

A validade da aproximação assintótica do teste Qui-Quadrado repousa na restrição de que nenhuma célula teórica esperada seja menor que 1 e que, no máximo, 20% das células tenham frequências esperadas inferiores a 5. A matriz de frequências esperadas calculada sob a premissa de $H_0$ revelou:

| Pressão Acadêmica | Estresse: High | Estresse: Low | Estresse: Medium |
| --- | --- | --- | --- |
| **High** | 6,26 | 5,47 | 40,27 |
| **Low** | 4,21 | 3,68 | 27,11 |
| **Medium** | 5,53 | 4,84 | 35,62 |

* **Diagnóstico:** As células (*Low Pressure x High Stress*), (*Low Pressure x Low Stress*) e (*Medium Pressure x Low Stress*) apresentaram valores de **4,21**, **3,68** e **4,84**, respectivamente.
* **Resultado:** 3 das 9 células (**33,3%**) violaram a condição prática mínima. Portanto, embora o resultado aponte teoricamente para a não-rejeição, a aproximação pelo Teorema Central do Limite falhou, comprometendo a precisão matemática do p-valor nesta primeira etapa devido à esparsidade de dados.

### 3.5 Etapa 2: Abordagem Corretiva via Agrupamento (Tabela $2\times2$)

Para solucionar a violação e obter um teste rigorosamente confiável, as categorias de suporte fraco (`Low` e `Medium`) de ambas as variáveis foram unificadas na macrocategoria `Low/Medium`. A nova tabela de contingência observada ficou assim estruturada:

| Pressão Acadêmica Agrupada | Estresse: High | Estresse: Low/Medium | **Total** |
| --- | --- | --- | --- |
| **High** | 6 | 46 | **52** |
| **Low/Medium** | 10 | 71 | **81** |
| **Total** | **16** | **117** | **133** |

Ao recalcular as frequências esperadas teóricas sob $H_0$ para este desenho de $2\times2$ ($gl = 1$), obtivemos:

* *High Pressure x High Stress:* **6,26**
* *High Pressure x Low/Medium Stress:* **45,74**
* *Low/Medium Pressure x High Stress:* **9,74**
* *Low/Medium Pressure x Low/Medium Stress:* **71,26**
* **Diagnóstico Corretivo:** Todas as frequências esperadas superaram o limite mínimo de 5. Obtivemos exatamente **0 células com valor esperado < 5 (0,0%)**. A condição de aplicação da Regra dos 5 foi integralmente e perfeitamente atendida.

A nova execução do Teste Qui-Quadrado de Independência gerou os seguintes resultados:

* **Estatística Qui-Quadrado ($\chi^2$):** 0,0000
* **P-valor:** 1,0000

---

## 4. Discussão

A transição da análise da tabela $3\times3$ para a abordagem corretiva $2\times2$ ilustra perfeitamente o comportamento do fenômeno estudado sob as premissas da inferência estatística. Inicialmente, o teste bivariado original indicava a não-rejeição da hipótese nula, porém sob uma condição matemática fragilizada devido à dispersão das células. Ao colapsarmos as categorias em um desenho $2\times2$, foi possível conferir robustez absoluta ao modelo de aproximação assintótica.

Os novos resultados computacionais revelaram uma estatística Qui-Quadrado de $0,0000$ e um p-valor limite de $1,0000$. Uma estatística de teste zerada indica que a discrepância entre as frequências observadas empiricamente na amostra e as frequências teóricas calculadas sob a suposição de independência é nula. A distribuição real dos dados espelhou com precisão matemática o modelo esperado de completo isolamento entre as variáveis. O p-valor de $1,0000$ (100%) corrobora essa observação, demonstrando que, se a pressão acadêmica e o nível de estresse fossem estritamente independentes na população real, a probabilidade de encontrarmos uma amostra com esse nível de concordância teórica seria máxima.

esse achado desafia de forma contundente o "senso comum" acadêmico, que frequentemente opera sob a heurística de que aumentos na carga de cobrança institucional impulsionam diretamente os níveis de estresse emocional. No Processo Gerador de Dados (PGD) que rege a vida dessa população estudantil, o nível de pressão percebido não atua como o motor primário do estresse. A acentuada concentração de discentes na faixa "Medium" de estresse, independentemente do estrato de pressão no qual se encontram, sugere que o estresse pode se comportar como uma constante basal no ambiente universitário ou, de forma mais provável, ser governado por variáveis omitidas neste teste bivariado. Conforme indicado pelo déficit de repouso verificado na amostra geral (média de 6,69 horas de sono), o estresse discente parece ser gerado por dinâmicas de estilo de vida e privação de descanso, e não exclusivamente pelas cobranças das atividades de graduação.

## 5. Conclusões

A partir da análise inferencial e do percurso de validação metodológica, conclui-se que:

1. **Robustez da Independência:** Mesmo após sanar a limitação matemática das frequências esperadas por meio do agrupamento de categorias ($2\times2$), o PGD populacional continuou sustentando a independência estatística entre pressão acadêmica e nível de estresse ($p = 1,0000$).
2. **Metodologia Transparente:** A exposição do problema de esparsidade de dados na tabela $3\times3$ (33,3% de células violadas) e sua subsequente correção evidenciam a importância de validar os pressupostos teóricos antes de tomar decisões inferenciais definitivas, alinhando a prática computacional com o rigor exigido na disciplina.
3. **Mecanismos Alternativos do PGD:** Como a pressão acadêmica isolada não explicou a distribuição do estresse, ganha força a hipótese de que outros hábitos atuam como motores desse fenômeno. A média de sono observada na amostra geral (6,69 horas) indica uma privação severa em relação às 8 horas recomendadas, sugerindo que variáveis de estilo de vida e higiene do sono devem figurar como protagonistas em modelagens multivariadas futuras para mapear a real causalidade do estresse discente.

---

## 6. Referências

* BHASKAR, Arpita. *Student Stress, Sleep & Screen Time Dataset*. Kaggle. Disponível em: [Kaggle](https://www.kaggle.com/datasets/arpitabhaskar/student-stress-sleep-and-screen-time-dataset).
* SANTOS-NETO, Manoel. *Fundamentos da Inferência Estatística*. Material Didático, Departamento de Estatística e Matemática Aplicada - UFC, 2026.