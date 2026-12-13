# Modelo de Poisson Inflado em Zero: Estimação e Aplicação Prática

Projeto acadêmico desenvolvido na disciplina **ME524 – Computação Aplicada à Estatística**, da Universidade Estadual de Campinas (UNICAMP), em 2026.

## Sobre o projeto

O trabalho aborda a estimação e a inferência do Modelo de Poisson Inflado em Zero (Zero-Inflated Poisson – ZIP), aplicado a dados simulados que representam o número de consultas médicas realizadas por clientes de um plano de saúde ao longo de um ano.
O modelo ZIP é utilizado para situações em que os dados de contagem apresentam excesso de zeros, permitindo distinguir os zeros estruturais daqueles que ocorrem naturalmente no processo de Poisson.
A análise contempla 1.200 observações, divididas igualmente entre três perfis de risco: baixo, médio e alto. O objetivo é comparar diferentes métodos de estimação dos parâmetros do modelo e investigar sua aplicação em um problema de precificação de planos de saúde.

## Metodologia

O desenvolvimento foi organizado em três abordagens de estimação e inferência:

**1. Otimização numérica**
- Estimação por máxima verossimilhança utilizando `optim()`.
- Derivação das equações de score e análise da matriz Hessiana.
- Implementação do método de Newton-Raphson.
- Avaliação da convergência e influência dos valores iniciais.

**2. Algoritmo EM (Expectation-Maximization)**
- Utilização de variáveis latentes para representar os zeros estruturais.
- Derivação dos passos E (Expectation) e M (Maximization).
- Implementação do algoritmo e análise da convergência por meio da log-verossimilhança.

**3. Inferência Bayesiana via MCMC**
- Especificação das distribuições a priori.
- Derivação das distribuições condicionais completas.
- Implementação do Gibbs Sampler.
- Diagnóstico de convergência das cadeias e construção de intervalos de credibilidade de 95%.

## Aplicação prática

As estimativas dos parâmetros do modelo foram utilizadas para calcular o valor anual a ser cobrado dos clientes de cada perfil de risco.

A aplicação considera:
- Custo de R$ 250,00 por consulta médica.
- Lucro médio desejado de R$ 100,00 por cliente ao ano.
- Comparação dos valores obtidos pelos diferentes métodos de estimação.

Também foi avaliado o impacto financeiro de possíveis falhas de convergência nas estimativas.

## Principais resultados

A análise evidenciou diferenças entre os perfis de risco: conforme o risco aumenta, a proporção estimada de zeros estruturais diminui, enquanto a taxa média de consultas entre os clientes suscetíveis a realizar consultas aumenta.

Na comparação dos métodos, observou-se que:
- Os métodos de otimização numérica apresentaram sensibilidade aos valores iniciais, evidenciando a importância de verificar a convergência e a qualidade das soluções encontradas.
- O algoritmo EM demonstrou estabilidade numérica, convergindo para o mesmo máximo encontrado nas diferentes inicializações testadas.
- A abordagem Bayesiana, por meio do Gibbs Sampler, apresentou resultados satisfatórios nos diagnósticos de convergência e mistura das cadeias.

## Tecnologias e ferramentas

- **Linguagem de programação:** R.
- **Ambiente de desenvolvimento:** RStudio.
- **Pacotes:** `dplyr`, `ggplot2`, `coda` e `knitr`.
- **Métodos estatísticos:** distribuição de Poisson, modelo ZIP, máxima verossimilhança e inferência Bayesiana.
- **Métodos computacionais:** otimização numérica, Newton-Raphson, algoritmo EM e MCMC.

## Arquivos do projeto

- `analise_modelo_zip.Rmd`: código e desenvolvimento computacional da análise.
- `visitas_medicas.csv`: conjunto de dados utilizado no estudo.
- `relatorio_modelo_zip.pdf`: relatório completo, contendo fundamentação teórica, derivações matemáticas, implementações, resultados e conclusões.

## Autoria

Trabalho acadêmico desenvolvido em grupo na disciplina ME524 – Computação Aplicada à Estatística, do Instituto de Matemática, Estatística e Computação Científica (IMECC), Universidade Estadual de Campinas (UNICAMP), em 2026.
