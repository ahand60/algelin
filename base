# Módulo — Base e Mudança de Base

## Sumário da Aula

1. Introdução
2. Definição de Base
3. Exemplos: Determinando Bases
4. Coordenadas
5. Dimensão
6. Leitura 7: Método Esc(C)
7. Exercícios Propostos
8. Resumo
9. Mudança de Base

# 1. Introdução

## Revisão rápida

- Módulo 5: as combinações lineares de um conjunto de vetores formam um espaço vetorial — o conjunto é um gerador e o espaço é gerado por ele.
- Módulo 6: vimos as definições de LI (linearmente independente) e LD (linearmente dependente) para um conjunto de vetores.

### Hoje

Vamos reunir essas duas ideias: conjuntos finitos e LI de vetores que geram um espaço vetorial. Esses conjuntos especiais são chamados de base.

Com uma base, todo vetor do espaço passa a ter coordenadas — e pode ser tratado como uma simples $n$-upla. Por isso $\mathbb{R}^n$ é tão estudado\!

# 2. Definição de Base

## Definição

Uma base $B$ de um espaço vetorial $V$ é um conjunto LI de vetores que gera o espaço $V$, ou seja:

$$
[B]=V
$$

### Em resumo

$$
\boxed{\text{Base} = \text{Sistema gerador} + \text{LI}}
$$

## Observações importantes

- Um sistema de geradores de um espaço vetorial não é único; tampouco uma base do espaço em questão é única.
- Um subespaço pode ser gerado por infinitos conjuntos, mas os menores sistemas de geradores (menor quantidade de vetores) são aqueles que são LI.
- O fato de ser LI é essencial para ser uma base.
- Como a base é o sistema gerador com o menor número de vetores, ela é a melhor forma de definir um subespaço.

## Três formas de descrever um subespaço

1. Elemento genérico:

$$
U = \{(x,y,2x-3y)\}
$$

2. Condição(ões) de pertinência:

$$
U = \{(x,y,z) \mid z = 2x-3y\}
$$

3. Sistema gerador:

$$
U = [(1,0,2),(0,1,-3)]
$$

As três descrevem o mesmo subespaço — e transitar entre elas é uma habilidade central deste módulo.

# 3. Exemplos: Determinando Bases

## Exemplo 1: Um espaço com vários sistemas geradores

Seja:

$$
S=[(1,2),(2,4),(3,6)] \subset \mathbb{R}^2
$$

Verifique se cada conjunto é sistema gerador de $S$:

$$
A=[(1,2)] \quad B=[(2,4)] \quad C=[(3,6)]
$$

$$
D=[(1,2),(-2,-4)]
$$

$$
E=[(0,0),(-1,-2),(5,10)]
$$

Vamos resolver por três métodos: elemento genérico, condições de pertinência e simplificação via $\mathrm{Esc}(L)$.

## Método 1: Pelo elemento genérico

O espaço $S$ é gerado por $(1,2),(2,4),(3,6)$.

O elemento genérico é:

$$
a(1,2)+b(2,4)+c(3,6)
$$

$$
=(a+2b+3c,\ 2a+4b+6c)
$$

Chamando:

$$
x=a+2b+3c
$$

O elemento genérico fica:

$$
(x,2x)
$$

Ou seja:

$$
x(1,2)
$$

$$
\frac{x}{2}(2,4)
$$

$$
\frac{x}{3}(3,6)
$$

### Conclusão

O elemento genérico de $S$ é múltiplo de $(1,2)$, de $(2,4)$ e de $(3,6)$.

Logo, $A$, $B$ e $C$ são todos sistemas geradores de $S$.

## Método 2: Pelas condições de pertinência

A condição de pertinência de $S$ é:

$$
y=2x
$$

Ou seja:

$$
S=\{(x,y)\mid y=2x\}
$$

Vamos calcular a condição do espaço gerado por:

$$
D=[(1,2),(-2,-4)]
$$

Temos:

$$
d(1,2)+e(-2,-4)=(d-2e,\ 2d-4e)
$$

Chamando:

$$
x=d-2e
$$

Temos:

$$
2x=2d-4e
$$

Logo:

$$
[D]=\{(x,2x)\}=\{(x,y)\mid y=2x\}
$$

### Conclusão

A condição de pertinência de $[D]$ é a mesma de $S$. Logo, $D$ gera $S$.

## Método 3: Pela simplificação do sistema gerador

A forma mais fácil de comparar espaços gerados é reduzir os sistemas geradores por $\mathrm{Esc}(L)$.

Para $S$:

$$
\begin{pmatrix}
1&2\\
2&4\\
3&6
\end{pmatrix}
\overset{\substack{L_2-2L_1\\L_3-3L_1}}{\longrightarrow}
\begin{pmatrix}
1&2\\
0&0\\
0&0
\end{pmatrix}
$$

Logo:

$$
S=[(1,2)]
$$

Para $E$:

$$
\begin{pmatrix}
0&0\\
-1&-2\\
5&10
\end{pmatrix}
\longrightarrow
\begin{pmatrix}
1&2\\
0&0\\
0&0
\end{pmatrix}
$$

Logo:

$$
[E]=[(1,2)]
$$

### Conclusão

Ambos os sistemas se reduzem ao vetor $(1,2)$:

$$
S=[E]
$$

## Quais desses são bases de S?

Temos 5 sistemas geradores diferentes para o mesmo espaço $S$:

$$
A,\ B,\ C,\ D,\ E
$$

- $A$, $B$ e $C$ têm 1 vetor cada — são LI.
- $D$ tem 2 vetores múltiplos entre si — é LD.
- $E$ tem 3 vetores, dos quais um é o vetor nulo — é LD.

### Conclusão

$A$, $B$ e $C$ são bases de $S$ (geram e são LI).

$D$ e $E$ não são bases: apesar de gerarem $S$, não são LI.

## Exemplo 2: Base de um plano em $\mathbb{R}^3$

Determine uma base para:

$$
T=\{(x,y,z)\mid 2x-y+z=0\}
$$

### Método 1 — Elemento genérico

Isolando:

$$
y=2x+z
$$

O elemento genérico é:

$$
(x,2x+z,z)
$$

Decompondo:

$$
(x,2x+z,z)=x(1,2,0)+z(0,1,1)
$$

### Conclusão

O sistema gerador:

$$
\{(1,2,0),(0,1,1)\}
$$

é LI — logo, é uma base de $T$.

## Exemplo 2: Pelas condições de pertinência

Com 3 variáveis e 1 equação condicionante, restam:

$$
3-1=2
$$

graus de liberdade.

Escolhemos $x$ e $y$ livres e calculamos $z$ pela equação:

$$
z=y-2x
$$

| $x$ | $y$ | $z$ |
| --- | --- | --- |
| 1 | 0 | -2 |
| 0 | 1 | 1 |

### Conclusão

Obtemos o sistema gerador:

$$
\{(1,0,-2),(0,1,1)\}
$$

Que também é LI — outra base de $T$, mostrando novamente que a base não é única.

# 4. Coordenadas

## Coordenadas relativas a uma base

Seja:

$$
B=\{v_1,v_2,\dots,v_n\}
$$

uma base de $V$.

Todo vetor de $V$ é combinação linear de $B$:

$$
\alpha_1v_1+\alpha_2v_2+\cdots+\alpha_nv_n
$$

Que se escreve como:

$$
(\alpha_1,\alpha_2,\dots,\alpha_n)_B
$$

- Esses coeficientes são as coordenadas do vetor em relação à base $B$.
- Fixada uma ordem para os vetores de $B$, a posição de cada coordenada fica definida.
- Por padrão, "coordenadas" sem qualificação referem-se às coordenadas reais (a $n$-upla usual de $\mathbb{R}^n$).

## Coordenadas reais × coordenadas relativas

Seja:

$$
u=(1,2,3)\in\mathbb{R}^3
$$

Coordenadas reais: $1,2,3$.

Em relação à base:

$$
A=\{(1,0,1),(0,1,1),(1,1,0)\}
$$

Temos coordenadas relativas $1,2,0$, pois:

$$
u=1(1,0,1)+2(0,1,1)+0(1,1,0)
$$

Ou seja:

$$
u=(1,2,3)=(1,2,0)_A
$$

### Atenção

As coordenadas relativas a uma base dependem da base escolhida — diferentes bases dão diferentes coordenadas para o mesmo vetor\!

## Unicidade das coordenadas

### Propriedade

Se $B$ é uma base (LI), as coordenadas de um vetor em relação a $B$ são únicas.

### Prova

Suponha:

$$
(a_1,\dots,a_n)_B=(b_1,\dots,b_n)_B
$$

Ou seja:

$$
a_1v_1+\cdots+a_nv_n=b_1v_1+\cdots+b_nv_n
$$

Passando tudo para o lado esquerdo:

$$
(a_1-b_1)v_1+\cdots+(a_n-b_n)v_n=\vec{0}
$$

Como $B$ é LI, todos os coeficientes são nulos:

$$
a_i=b_i \quad \text{para todo }i
$$

$$
\boxed{\square}
$$

### Por isso o LI importa

Sem LI, um mesmo vetor poderia ter mais de uma representação — as "coordenadas" deixariam de fazer sentido.

## Coordenadas relativas podem ter menos números

As coordenadas reais de um vetor em $\mathbb{R}^n$ são $n$ números, mas as coordenadas relativas a uma base podem ter menos.

### Exemplo 3

Considere:

$$
S=\{(x,y,z)\mid 2x-3y+5z=0\}\subset\mathbb{R}^3
$$

$$
C=\{(5,0,-2),(0,5,3)\}
$$

Base de $S$.

Calcule as coordenadas de:

$$
u=(-5,10,8)
$$

em relação a $C$.

Buscamos $a,b$ tais que:

$$
(-5,10,8)=a(5,0,-2)+b(0,5,3)
$$

$$
=(5a,5b,-2a+3b)
$$

Assim:

$$
\begin{cases}
5a=-5\\
5b=10\\
-2a+3b=8
\end{cases}
$$

Logo:

$$
a=-1,\quad b=2
$$

(verifica-se a terceira equação).

### Conclusão

$$
\boxed{(-5,10,8)=(-1,2)_C}
$$

3 coordenadas reais viram apenas 2 coordenadas relativas\!

## O método $\mathrm{Esc}(C)$

O mesmo Exemplo 3 pode ser resolvido escalonando a matriz aumentada, cujas colunas são as coordenadas dos vetores da base e, por último, do vetor $u$:

$$
\begin{pmatrix}
5&0&-5\\
0&5&10\\
-2&3&8
\end{pmatrix}
$$

Aplicando:

$$
\frac15L_1,\quad \frac15L_2
$$

Obtemos:

$$
\begin{pmatrix}
1&0&-1\\
0&1&2\\
-2&3&8
\end{pmatrix}
$$

Depois:

$$
2L_1-3L_2+L_3
$$

Resultando em:

$$
\begin{pmatrix}
1&0&-1\\
0&1&2\\
0&0&0
\end{pmatrix}
$$

### Conclusão

Sem linha detonante $\Rightarrow$ sistema possível.

As coordenadas são lidas na última coluna:

$$
\boxed{(-1,2)_C}
$$

Mesmo resultado de antes\!

## Vários vetores, um só escalonamento

### Exemplo 4

Coordenadas de:

$$
(5,3,1),\quad (-2,4,-16),\quad (10,0,20)
$$

em relação a:

$$
D=\{(-2,5,-19),(1,2,-4)\}
$$

Base de:

$$
S=\{(x,y,z)\mid 2x-3y-z=0\}
$$

Escalona-se a matriz aumentada com todos os vetores de uma vez:

$$
\left(
\begin{array}{cc|ccc}
-2&1&5&-2&10\\
5&2&3&4&0\\
-19&-4&1&-16&20
\end{array}
\right)
$$

Após escalonamento:

$$
\longrightarrow
\left(
\begin{array}{cc|ccc}
9&0&-7&8&-20\\
0&9&31&-2&50\\
0&0&0&0&0
\end{array}
\right)
$$

### Conclusão

Após normalizar, as coordenadas são:

$$
\left(-\frac79,\frac{31}{9}\right)_D
$$

$$
\left(\frac89,-\frac29\right)_D
$$

$$
\left(-\frac{20}{9},\frac{50}{9}\right)_D
$$

# 5. Dimensão

## O Teorema da Dimensão

Todo espaço vetorial tem infinitas bases, mas todas compartilham uma propriedade.

### Teorema 3

Todas as bases de um espaço vetorial "de dimensão finita" têm o mesmo número de vetores.

### Definição — Dimensão

A dimensão de um espaço vetorial é o número de vetores de suas bases.

## Dimensão finita × infinita

- Um espaço vetorial é "de dimensão finita" quando pode ser gerado por um conjunto finito de vetores, ou quando contém apenas o elemento neutro.
- Neste curso trabalhamos apenas com espaços de dimensão finita.

### Curiosidade: espaços de dimensão infinita

Exemplos:

- O conjunto de todos os polinômios (sem limite de grau).
- O conjunto de todas as funções $f:\mathbb{R}\to\mathbb{R}$.

# 6. Leitura 7: Método Esc(C)

## Verificando pertinência a um espaço gerado

Para verificar se:

$$
v\in V=[u_1,u_2,\dots,u_k]
$$

Buscamos escalares tais que:

$$
v=c_1u_1+c_2u_2+\cdots+c_ku_k
$$

Se cada vetor tem $n$ coordenadas, isso equivale a um sistema linear de $n$ equações e $k$ incógnitas $c_1,\dots,c_k$.

Matricialmente:

$$
\begin{pmatrix}
u_{11}&\cdots&u_{k1}\\
\vdots&&\vdots\\
u_{1n}&\cdots&u_{kn}
\end{pmatrix}
\begin{pmatrix}
c_1\\
\vdots\\
c_k
\end{pmatrix}
=
\begin{pmatrix}
v_1\\
\vdots\\
v_n
\end{pmatrix}
$$

## O método $\mathrm{Esc}(C)$

O método $\mathrm{Esc}(C)$ é o escalonamento direto da matriz aumentada:

$$
\left(
\begin{array}{ccc|c}
u_{11}&\cdots&u_{k1}&v_1\\
\vdots&&\vdots&\vdots\\
u_{1n}&\cdots&u_{kn}&v_n
\end{array}
\right)
$$

- Linha detonante $(0\ \cdots\ 0\mid 1)$ $\Rightarrow$ sistema impossível:

$$
v\notin[u_1,\dots,u_k]
$$

- Sem linha detonante $\Rightarrow$ sistema possível: $v$ pertence ao espaço, e os coeficientes $c_1,\dots,c_k$ da combinação linear são lidos na última coluna.

Exemplo:

$$
\left(
\begin{array}{ccc|c}
1&\cdots&0&3\\
0&\ddots&0&2\\
0&\cdots&1&7
\end{array}
\right)
$$

Logo:

$$
c_1=3,\quad c_2=2,\quad\dots,\quad c_k=7
$$

# 7. Exercícios Propostos

## Para praticar

### 1. Determine uma base e a dimensão de:

$$
A=\{(x,y,z)\in\mathbb{R}^3\mid 3x-2y+z=0\}
$$

$$
D=\{(x+2y,\ y-x,\ 2x+4y)\in\mathbb{R}^3\}
$$

### 2. Dê uma base para:

$$
J=\{xt^2+yt+z\in P_2\mid 2x-3y+2z=0\}
$$

### 3. Calcule as coordenadas de $v=(3,6,1)$ em relação à base:

$$
B=\{(2,5,1),(1,7,2)\}
$$

do espaço:

$$
S=\{(x,y,z)\mid x-y+3z=0\}
$$

### 4. Ache uma base e a dimensão do espaço solução de:

$$
\begin{cases}
x+2y+z-3t=0\\
2x+4y+4z-t=0\\
3x+6y+7z+t=0
\end{cases}
$$

# 8. Resumo

- Base = sistema gerador + LI — o "melhor" sistema gerador de um subespaço.
- Um espaço vetorial tem infinitas bases, mas todas com o mesmo número de vetores (Teorema 3).
- Coordenadas de um vetor em relação a uma base: únicas, dependem da base e da sua ordem.
- Dimensão: número de vetores de qualquer base do espaço.
- O método $\mathrm{Esc}(C)$: escalonamento para verificar pertinência e calcular coeficientes/coordenadas.

# 9. Mudança de Base

## Mudança de Base

- Base de um espaço vetorial não é única.
- Pergunta 1: Existe alguma base melhor que as outras?
- Pergunta 2: Como trabalhar com mais de uma base no mesmo espaço?
- Resposta: Matriz de Mudança de Base.

## Base Canônica

### Definição: Base Canônica

A base canônica de $\mathbb{R}^n$ é:

$$
C=\{e_1,e_2,\ldots,e_n\}
$$

Onde os vetores são:

- $e_1=(1,0,0,\ldots,0)$
- $e_2=(0,1,0,\ldots,0)$
- $e_n=(0,0,0,\ldots,1)$

As coordenadas de um vetor relativas à base canônica são exatamente suas coordenadas reais.

## Base Ortonormal

### Definição: Base Ortonormal

Uma base:

$$
\{v_1,v_2,\ldots,v_n\}
$$

é ortonormal se:

1. Os vetores são ortogonais:

$$
\langle v_i,v_j\rangle=0
\quad\text{para }i\neq j
$$

2. Os vetores são normalizados:

$$
\|v_i\|=1
\quad\text{para todo }i
$$

Observação: A base canônica é um exemplo de base ortonormal.

## Matriz de Mudança de Base — Definição

Considere:

- $V$: espaço vetorial de dimensão $n$.
- $A=\{u_1,u_2,\ldots,u_n\}$: uma base de $V$.
- $B=\{v_1,v_2,\ldots,v_n\}$: outra base de $V$.

Cada vetor da base $B$ tem coordenadas relativas à base $A$:

$$
v_1=(c_{11},c_{21},\ldots,c_{n1})_A
$$

$$
v_2=(c_{12},c_{22},\ldots,c_{n2})_A
$$

$$
\vdots
$$

$$
v_n=(c_{1n},c_{2n},\ldots,c_{nn})_A
$$

## Matriz de Mudança de Base — Construção

Matriz de Mudança de Base de $A$ para $B$:

$$
M_B^A=
\begin{pmatrix}
c_{11}&c_{12}&\cdots&c_{1n}\\
c_{21}&c_{22}&\cdots&c_{2n}\\
\vdots&\vdots&\ddots&\vdots\\
c_{n1}&c_{n2}&\cdots&c_{nn}
\end{pmatrix}
$$

### Importante

- As coordenadas relativas dos vetores de $B$ compõem as colunas.
- A matriz é sempre quadrada (dimensão $n\times n$).

## Propriedade Fundamental

Propriedade: Se $A$ é a matriz com colunas dos vetores da base $A$ e $B$ é a matriz com colunas dos vetores da base $B$, então:

$$
\boxed{M_B^A=A^{-1}B}
$$

### Verificação

$$
A\cdot M_B^A=B
$$

Isso significa que a matriz de mudança de base pode ser calculada invertendo a matriz $A$ e multiplicando por $B$.

## Algoritmo: Escalonamento

Para encontrar $M_B^A$:

1. Forme a matriz ampliada $[A\mid B]$.
2. Escalone para obter $[I\mid M_B^A]$.
3. O bloco direito será a matriz de mudança de base.

### Simbolicamente

$$
[A\mid B]\xrightarrow{\text{Esc}}[I\mid M_B^A]
$$

Este é o mesmo método usado para calcular $A^{-1}$\!

## Exemplo 1: Bases em $\mathbb{R}^3$

Dadas as bases:

$$
A=\{(1,0,1),(1,1,0),(0,1,1)\}
$$

$$
B=\{(-1,1,0),(1,0,-1),(0,2,4)\}
$$

Encontrar: $M_B^A$.

Forme $[A\mid B]$ e escalone:

$$
\left[
\begin{array}{ccc|ccc}
1&1&0&-1&1&0\\
0&1&1&1&0&2\\
1&0&1&0&-1&4
\end{array}
\right]
$$

## Exemplo 1: Continuação

Após escalonamento, obtém-se:

$$
\left[
\begin{array}{ccc|ccc}
1&0&0&-1&0&1\\
0&1&0&0&1&-1\\
0&0&1&1&-1&3
\end{array}
\right]
$$

Logo:

$$
\boxed{
M_B^A=
\begin{pmatrix}
-1&0&1\\
0&1&-1\\
1&-1&3
\end{pmatrix}
}
$$

## Mudança de Coordenadas

Aplicação prática:

Se um vetor $w$ tem coordenadas:

$$
(a_1,a_2,\ldots,a_n)_A
$$

na base $A$, então suas coordenadas na base $B$ são:

$$
\boxed{(w)_B=M_B^A\cdot(w)_A}
$$

### Notação

- $(w)_A$ = vetor coluna das coordenadas relativas à base $A$.
- $(w)_B$ = vetor coluna das coordenadas relativas à base $B$.

## Propriedade: Inversa

Propriedade importante:

A matriz de mudança de base de $A$ para $B$ e a de $B$ para $A$ são inversas:

$$
\boxed{M_A^B=(M_B^A)^{-1}}
$$

### Prova

$$
(M_A^B)\cdot(M_B^A)=I
$$

Intuitivamente: voltar para a base original é o inverso de mudar para a nova base.

## Propriedade: Composição

Se temos três bases $A$, $B$ e $C$, podemos compor as mudanças de base:

$$
\boxed{M_C^A=M_C^B\cdot M_B^A}
$$

### Significado

Mudar de $A$ para $C$ é o mesmo que mudar de $A$ para $B$ e depois de $B$ para $C$.

## Matriz de Mudança para Base Canônica

Caso especial importante:

Se $C$ é a base canônica, então:

$$
\boxed{M_C^A=A^{-1}}
$$

Onde $A$ é a matriz cujas colunas são os vetores da base $A$.

Pois a base canônica corresponde à matriz identidade.

## Exemplo 2: Vetor em bases diferentes

Dado:

$$
w=(1,2,3)
$$

na base canônica.

Base $A$:

$$
A=\{(1,0,0),(0,1,0),(0,0,1)\}
$$

(canônica).

Base $B$:

$$
B=\{(1,1,0),(0,1,1),(1,0,1)\}
$$

(outra base).

### Encontrar as coordenadas de $w$ na base $B$

1. Calcule $M_B^A$.
2. Aplique:

$$
(w)_B=M_B^A\cdot(w)_A
$$

$$
(w)_B=M_B^A\cdot(1,2,3)^T
$$

## Aplicações Práticas

- Computação Gráfica: Mudanças de sistema de coordenadas.
- Autovalores: Encontrar melhor base (autovetores).
- Sistemas Dinâmicos: Simplificar equações diferenciais.
- Processamento de Sinais: Mudanças de domínio (Fourier etc.).
- Mecânica Quântica: Mudanças de representação.

## Relação com Autovetores

Observação importante:

Quando uma transformação linear tem autovetores LI que formam uma base, a mudança para essa base simplifica drasticamente os cálculos.

A matriz da transformação linear nessa base fica diagonal\!

Este é o tópico de Diagonalização (próximo módulo).

## Resumo de Conceitos

Pontos-chave:

- Base canônica: coordenadas reais.
- Base ortonormal: vetores ortogonais e normalizados.
- Matriz de mudança:

$$
M_B^A=A^{-1}B
$$

\- Mudança de coordenadas:

$$
(w)_B=M_B^A\cdot(w)_A
$$

\- Composição:

$$
M_C^A=M_C^B\cdot M_B^A
$$

# Obrigado\!

## Dúvidas?
