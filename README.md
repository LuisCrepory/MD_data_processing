# OpenFOAM — Pós-processamento de Dados

## 1. Objetivo

Este repositório reúne as funções de pós-processamento desenvolvidas para analisar os resultados das simulações de hipertermia magnética com ferrofluido no OpenFOAM.

O objetivo é converter os campos simulados em indicadores quantitativos que permitam avaliar:

- [X] A evolução temporal da temperatura na região tumoral.
- [X] A evolução temporal da concentração de ferrofluido na região tumoral.
- [X] A temperatura média e a heterogeneidade térmica dentro da região tumoral.
- [X] O volume de ferrofluido presente na célula.
- [X] A distribuição espacial do ferrofluido e sua dispersão para fora da região tumoral.

O software OpenFoam utiliza campos para descrever o espaço: `T` (temperatura); `corr` (concentração relativa de ferrofluido); `ID` (identificação espacial da célula tumoral).

## 2. Parâmetros de referência

Aqui temos algum dados "ideias" do sistema que vão servir de validação inicial para as funções de pós-processamento:

| Parâmetro | Símbolo | Valor | Unidade |
|---|---|:---:|:---:|
| Raio da célula tumoral | $R_{cell}$ | $0,005$ | $m$ |
| Raio inicial do ferrofluido | $R_{f,0}$ | $0,00287$ | $m$|
| Espessura do domínio | $h$ | 0,01 | $m$ |
| Temperatura inicial de referência | $T_0$ | $308$ | $K$ |

Os volumes teóricos são calculados considerando uma geometria cilíndrica:

$V_{cell}=\pi R_{cell}^{2}h=7.854\times10^{-7}$

$V_{f,i}=\pi R_{f,i}^{2}h=2.5877\times10^{-7}$

## 3. Estratégia de pós-processamento

### 3.1. Monitoramento global

A função `POV_GLOBAL` utiliza o `volFieldValue` com a operação `volIntegrate` para integrar os campos `ID`, `T` e `corr` em todo o domínio.

Os resultados permitem determinar:

- O volume efetivo da região tumoral, pela integral de `ID`.
- A integral global da temperatura.
- O volume global de ferrofluido, pela integral de `corr`.

### 3.2. Restrição da análise à célula tumoral

Para separar os valores da região tumoral dos valores do restante do domínio, são criados dois campos auxiliares:

$TID=T\cdot ID$

$corrID=corr\cdot ID$

Essa operação utiliza `ID` como máscara espacial. Para um campo binário, com `ID = 1` dentro da célula e `ID = 0` fora dela, os campos auxiliares anulam as contribuições externas à região de interesse.

As integrais dos campos auxiliares permitem obter:

$T_{Vol,cell}=\int_{G}(TID)dV$

$V_{ff,cell}=\int_{ID}(corrID)dV$

O volume efetivo da célula é calculado por:

$V_{ff,cell}=\int_{G}(ID)dV$

Assim, a temperatura média na célula é:

$$
\overline{T}_{cell} =
\frac{\int_{G}(TID)dV}{V_{cell}}=
\frac{T_{Vol,cell}}{V_{cell}}
$$

E a fração do volume da célula ocupada pelo ferrofluido é:

$$
\phi_{cell}=
\frac{V_{ff}}{V_{cell}}
$$

### 3.3. Heterogeneidade da distribuição

O coeficiente de variação (CoV) é utilizado para quantificar a dispersão dos valores de um campo em relação à sua média:

$$
CoV=\frac{\sigma}{\overline{x}}
$$

Em que $\sigma$ é o desvio padrão e $\overline{x}$ é a média.

A partir do CoV e das médias correspondentes, o desvio padrão pode ser calculado por:

$$
\sigma_T=CoV_T\cdot\overline{T}_{cell}
$$

O mesmo princípio pode ser aplicado à concentração de ferrofluido, desde que o CoV seja calculado sobre a região de interesse apropriada.

**Observação metodológica:** multiplicar um campo por `ID` zera os valores fora da célula, mas não restringe automaticamente o domínio estatístico do `CoV`. Para obter o CoV exclusivamente dentro da célula, é necessário assegurar que a operação estatística considere apenas essa região. O resultado de `CoV(TID)` ou `CoV(corrID)` calculado sobre todo o domínio pode incluir os zeros externos e, portanto, não representar a heterogeneidade interna da célula.

## 4. Indicadores finais

O conjunto de resultados necessário para a análise é:

| Indicador | Método de obtenção | Finalidade |
|---|---|---|
| Temperatura nas probes | Função `probes` | Monitoramento térmico local |
| Volume da célula | $\int(ID)dV$ | Normalização das integrais |
| Integral de temperatura na célula | $\int_ (TID)dV$ | Cálculo da temperatura média |
| Volume de ferrofluido na célula | $\int corrID\,dV$ | Quantificação do ferrofluido retido |
| CoV da temperatura na célula | Estatística restrita à célula | Avaliação da uniformidade térmica |
| CoV do ferrofluido na célula | Estatística restrita à célula | Avaliação da uniformidade da concentração |

A fração de ferrofluido retida na célula pode ser calculada por:

$$
\phi_{ff,retido}=
\frac{V_{ff,cell}}{V_{ff,global}}
$$

A fração fora da célula é dada por:

$$
\phi_{ff,fora}=1-\phi_{ff,retido}
$$

Essas expressões pressupõem que as integrais globais e locais utilizem a mesma definição de concentração e volume, e que o ferrofluido seja contabilizado de forma consistente.

## 5. Validação dos resultados

A validação compara os resultados das integrais globais, das integrais ponderadas por `ID` e dos campos auxiliares.

Na condição inicial, os valores de referência obtidos na simulação foram:

- Volume da célula: $7{,}938\times10^{-7}$,$\text{m}^3$.
- Volume global de ferrofluido: $2{,}511\times10^{-7}\,\text{m}^3$.
- Integral de temperatura na célula: aproximadamente $2{,}44494\times10^{-4}\,\text{K}\cdot\text{m}^3$.

A temperatura média calculada é próxima de 308 K, conforme esperado para a condição inicial.

As comparações devem verificar a consistência entre os campos originais, os campos filtrados e as integrais correspondentes. Diferenças em relação aos valores teóricos podem decorrer da discretização da malha e da representação numérica da geometria.

## 6. Resultado esperado

O pós-processamento deve gerar séries temporais de temperatura, indicadores de uniformidade térmica e medidas da distribuição do ferrofluido na célula tumoral.

Esses indicadores serão utilizados para comparar diferentes estratégias de injeção e avaliar sua influência sobre a distribuição do ferrofluido e o desempenho térmico da hipertermia magnética.

## 7. Tecnologias

- OpenFOAM — simulação numérica e funções de pós-processamento.
- `fieldFunctionObjects` — integração, operações entre campos e cálculo de indicadores.
- Probes — monitoramento temporal em posições específicas.
- Git e GitHub — versionamento e documentação do desenvolvimento.
