---
title: "¿Qué es ser real?"
slug: "que-es-ser-real"
aliases: ["/2026/12/10/las-formas-de-construir-los-reales/", "/2026/12/10/que-es-un-real/"]
portada:
  src: "/images/que-es-ser-real/portada.jpg"
  alt: "Demostración del teorema de Pitágoras con cuadrados de colores, de la edición de Euclides de Oliver Byrne"
  credito: "Teorema de Pitágoras (Elementos, libro I, proposición 47) en la edición ilustrada de Oliver Byrne, The First Six Books of the Elements of Euclid (1847). Dominio público, vía Wikimedia Commons."
date: 2026-12-10
tags: ["análisis", "números reales", "fundamentos"]
summary: "Todos nos ponemos de acuerdo en qué son los números racionales. Pero si nos preguntamos por números como π o √2, la respuesta es más bien una especificación. Y poder describir algo no es lo mismo que poder definirlo."
---

---

Todos nos ponemos de acuerdo en qué son los números racionales: $3$ son $3$ dedos levantados, $\frac14$ es una pizza cortada en $4$. Pero si nos preguntamos por números como $\pi$ o $\sqrt2$, la respuesta es más bien una especificación: "medio perímetro del círculo unitario" o "la hipotenusa de un triángulo rectángulo con catetos de longitud $1$". Pero poder **describir** algo no es lo mismo que poder **definirlo**.

A lo largo del siglo XIX el análisis se llenó de teoremas del estilo de "toda sucesión creciente y acotada converge", los cuales se paraban sobre la idea intuitiva de que la recta real no tiene agujeros. Pero el desarrollo de la teoría llegó a un punto en el que era inevitable tener que formalizar nuestra idea intuitiva sobre los números reales. Entonces, se crearon diversas formas de construir conjuntos que representan lo que consideramos un número real.

En esta nota vamos a ver las tres formas, a mi gusto, más intuitivas e interesantes. La primera es mediante sucesiones racionales de Cauchy, la segunda es cortando los racionales y la tercera con expansiones decimales. Por último, veremos que, aunque cada construcción es un objeto diferente, podemos afirmar que todos los modelos que existen de los números reales comparten todas las propiedades estructurales que nos interesan.

Allá vamos.

### Qué le pediremos a $\R$

Antes de construir nada, conviene ponerse de acuerdo en qué queremos obtener. Lo que esperamos de $\R$ se resume en tres cosas: que sea un **cuerpo**, que sea **ordenado** y que cumpla el **axioma del supremo**. Vamos una por una.

<div class="env">

**Definición 1 (Cuerpo).** Un conjunto $X$ junto con una suma $+$ y un producto $\cdot$ es un **cuerpo** si para todos $a,b,c\in X$ se cumple:

1. Cerradura: $a+b$ y $a\cdot b$ están en $X$.
2. Asociatividad: $(a+b)+c = a+(b+c)$ y $(a\cdot b)\cdot c = a\cdot (b\cdot c)$.
3. Conmutatividad: $a+b = b+a$ y $a\cdot b = b\cdot a$.
4. Elemento neutro: existen elementos neutros $0$ y $1$ distintos tales que $a+0=a$ y $a\cdot 1=a$.
5. Elemento opuesto e inverso: existen $-a$ y $a^{-1}$ tales que $a+(-a)=0$ y $a\cdot a^{-1}=1$ excepto si $a=0$.
6. Distributividad: $a\cdot (b+c) = (a\cdot b) + (a\cdot c)$.

</div>

Con esto ya podemos sumar, restar, multiplicar y dividir. Lo segundo que le pedimos es poder comparar.

<div class="env">

**Definición 2 (Conjunto ordenado).** Un conjunto $X$ con la relación $\lt $ se dice ordenado si para todos $a,b,c\in X$ vale:

1. Tricotomía: vale exactamente una de $a\lt b$, $a=b$ o $a\gt b$.
2. Transitividad: $a \lt  b$ y $b\lt  c$ implican $a\lt  c$.
3. Compatibilidad con la suma: $a \lt  b$ implica $a+c \lt  b+c$.
4. Compatibilidad con el producto: $0 \lt  a$ y $0 \lt  b$ implican $0\lt  a\cdot b$.

</div>

Hasta acá, $\mathbb{Q}$ cumple todo: es un cuerpo y es ordenado. Lo que le falta, y lo único que separa a $\R$ de $\mathbb{Q}$, es la última propiedad: el **axioma del supremo**, que pide que todo subconjunto no vacío y acotado superiormente tenga supremo. En $\mathbb{Q}$ esto no se cumple, tal como podemos ver en el subconjunto

$$
\{q \in \mathbb{Q}:0\lt q^2\lt 2\}
$$

el cual está acotado pero no tiene supremo en $\mathbb{Q}$, porque ese supremo tendría que ser $\sqrt{2}$, que es irracional.

Construir $\R$ es, entonces, tapar esos agujeros de $\mathbb{Q}$ sin perder nada de lo que ya funcionaba: las operaciones y el orden. Veamos tres maneras de hacerlo.

### Sucesiones de Cauchy (Méray 1869, Cantor 1872)

**Un real es un número que puedo aproximar perfectamente con números racionales.**

Una de las características que diferencian a $\mathbb{Q}$ de $\R$ es su completitud. Si pensamos a los racionales como una recta, nos toparemos con agujeros en los irracionales. Luego, se vuelve intuitivo considerar que los reales que nos faltan son esos mismos agujeros, de forma tal que logremos reconstruir la recta real.

¿Cuál es la diferencia entre las sucesiones de Cauchy y las sucesiones convergentes? Dicho mal y pronto, las sucesiones de Cauchy se acercan a un número pero ese número puede no formar parte del conjunto bajo consideración. Es decir, si tomamos una sucesión de Cauchy que parezca que converge a un irracional, entonces esa sucesión no sería convergente en $\mathbb{Q}$ pero sí en $\R$.

Entonces, a partir de las sucesiones de Cauchy de números racionales vamos a construir los números reales. La idea es la siguiente: tomemos dos sucesiones racionales de Cauchy, llamadas $(a_n)_{n\in\N}$ y $(b_n)_{n\in\N}$ o directamente $(a_n)_n$ y $(b_n)_n$. Supongamos que estas dos sucesiones se acercan al mismo número (ya sea racional o irracional). Luego, debe ser que, si recorremos las sucesiones durante el tiempo suficiente, podremos ver que están tan "pegadas" como uno quisiera:

{{< video "/videos/las-formas-de-construir-los-reales/v1.mp4" >}}

Entonces, si consideramos la sucesión que las resta, $c_n = a_n - b_n$, tendríamos que $c_n \xrightarrow[n\to\infty]{} 0$. Podemos entonces pensar que, en nuestra construcción, $(a_n)$ y $(b_n)$ son equivalentes en el sentido en que se acercan al mismo número. Esto motiva la siguiente definición:

<div class="env">

**Definición 3.** Llamemos $\mathcal{C}$ al conjunto de las sucesiones de Cauchy en $\mathbb{Q}$. Dadas $(a_n)_n,(b_n)_n\in\mathcal{C}$, decimos que están relacionadas si la sucesión $c_n=a_n-b_n$ tiende a 0. Lo notamos $(a_n)_n\sim(b_n)_n$.

</div>

Es sencillo verificar que $\sim$ es una relación de equivalencia. Por lo tanto, podemos separar las sucesiones racionales de Cauchy en clases de equivalencia y definir a cada número real como una de esas clases. Por ejemplo, para la sucesión constantemente $1$, su clase de equivalencia sería

$$
1 = \{(a_n)_n\in\mathcal{C}:(a_n)_n\sim(1,1,\dots)\}
$$

De esta manera, **un número real es la clase de equivalencia de sucesiones racionales de Cauchy cuya resta tiende a cero**. Por ejemplo,

$$
\pi=\{(a_n)_n\in\mathcal{C}:(a_n)_n\sim(3\,,\,3.1\,,\,3.14\,,\,3.141\,,\,\dots)\}
$$

A partir de esta definición de los reales como $\R = \mathcal{C}/\!\!\sim$, podremos definir la suma, el producto y el orden tal que $\R$ cumpla las propiedades requeridas.

Dadas dos sucesiones $(a_n)_n,(b_n)_n\in\mathcal{C}$, definimos las operaciones

- $(a_n)_n+(b_n)_n = (a_n+b_n)_n$
- $(a_n)_n\cdot(b_n)_n=(a_nb_n)_n$

las cuales están bien definidas, pues no dependen del representante. Si $(a_n)_n\sim(c_n)_n$, entonces $(a_n+b_n)_n\sim(c_n+b_n)_n$ y $(a_nb_n)_n\sim(c_nb_n)_n$, pues

$$
\begin{aligned}
&|(a_n+b_n)-(c_n+b_n)|=|a_n-c_n|\longrightarrow0
\\&|(a_nb_n)-(c_nb_n)|=|(a_n-c_n)b_n|\longrightarrow0
\end{aligned}
$$

donde usamos que ser de Cauchy implica estar acotada para $|b_n|$.

Utilizando que $\mathbb{Q}$ es un cuerpo, es sencillo demostrar que $\R$ con esta suma y producto también lo es. Los elementos neutros son $0=(0,0,\dots)$ y $1=(1,1,\dots)$ respectivamente. Los inversos para $a=(a_1,a_2,\dots)\neq 0$ son $-a=(-a_1,-a_2,\dots)$ y $a^{-1}=(a_1^{-1},a_2^{-1},\dots)$, considerando solo los términos $a_k\neq0$.

También definimos el orden, pero para eso necesitamos definir lo que es una sucesión positiva.

<div class="env">

**Definición 4 (Sucesión positiva).** Una sucesión $(a_n)_n\in\mathcal{C}$ es positiva si $\exists\,\epsilon\gt 0, N\in\N: n\geq N\implies a_n\gt\epsilon$. Es decir, si a partir de cierto momento $a_n\gt0$ y $a_n \mathrel{\rlap{\hspace{0.75em}/}\longrightarrow} 0$.

</div>

De esta manera, definimos el orden como sigue:

- $(a_n)_n\lt (b_n)_n$ si $(b_n)_n-(a_n)_n\gt0$.

Ciertamente está bien definido pues no depende del representante. Además, viendo que $(b_n+c_n)-(a_n+c_n)=b_n-a_n$ se obtiene la compatibilidad del orden con la suma, y la del producto resulta de que $a_n\gt\epsilon$ y $b_n\gt\delta$ implica $a_nb_n\gt\epsilon\delta$. La transitividad resulta de que si $(a_n)_n\lt (b_n)_n$ y $(b_n)_n\lt (c_n)_n$ entonces a partir de algún momento $b_n-a_n\gt\epsilon$ y $c_n-b_n\gt\delta$ y luego $c_n-a_n\gt\epsilon + \delta$.

Veamos que satisface la tricotomía. Supongamos que $b_n-a_n\mathrel{\rlap{\hspace{0.75em}/}\longrightarrow} 0$, es decir, que $(a_n)_n\neq(b_n)_n$. Como su resta es de Cauchy y no tiende a cero, entonces a partir de algún momento todos los términos serán positivos o negativos, y entonces tendremos $(a_n)_n\lt (b_n)_n$ o al revés.

Resta confirmar que $\R$ satisfaga el axioma del supremo. Dado un conjunto $S\subseteq\R$ no vacío y acotado superiormente, podemos tomar $u_1\in\mathbb{Q}$ cota superior y $l_1\in\mathbb{Q}$ que no lo sea. Consideramos ahora su punto medio $m=(l_1+u_1)/2$. Si $m$ es cota superior, ponemos $u_2=m$ y $l_2=l_1$, si no, ponemos $l_2=m$ y $u_2=u_1$. Procediendo inductivamente llegamos a que $u_n-l_n\longrightarrow 0$, y entonces la clase de equivalencia de $(u_n)_n$ es el supremo.

### Cortaduras de Dedekind (1872)

**Un real es el conjunto de racionales que están a su izquierda.**

El método de Dedekind se basa en una idea potente: si elijo un número real, puedo separar los racionales a su izquierda y a su derecha. Por ejemplo, si elijo $\pi$, puedo saber con precisión cuáles son los racionales $q$ tales que $q\lt \pi$ y cuáles tales que $q\gt \pi$.

Es decir, queremos hacerles cortes a $\mathbb{Q}$ y fijarnos qué nos queda a cada lado. Como no podemos hablar de irracionales todavía, consideramos los subconjuntos de $\mathbb{Q}$ que no tienen supremo.

Todo esto motiva la siguiente definición:

<div class="env">

**Definición 5 (Cortadura).** Una cortadura es un subconjunto $A\subsetneq \mathbb{Q}$ no vacío, cerrado hacia abajo (es decir, $q\in A$ y $p\lt q$ implican $p\in A$) y sin máximo.

</div>

Por ejemplo, $\{q\in\mathbb{Q}:q\lt 3\}$ es una cortadura ya que no incluye al 3 e incluye todos los racionales por debajo.

Luego, definimos los reales como:

$$
\R = \{A\subseteq \mathbb{Q}:A \text{ es una cortadura}\}
$$

De esta manera, $\sqrt2=\{q\in\mathbb{Q}:q\lt 0 \text{ o }q^2\lt 2\}$. O, usando Leibniz, que dice que $\frac{\pi}4=1-\frac13+\frac15-\dots$, tenemos que:

$$
\pi = \left\{q\in\mathbb{Q}:q\lt 4\sum_{k=0}^{2n+1}\frac{(-1)^k}{2k+1}\,\text{ para algún }n\in\N\right\}
$$

Gráficamente, se construye $\sqrt2$ así:

{{< video "/videos/las-formas-de-construir-los-reales/cortadura-raiz2.mp4" >}}

Esta construcción de los reales nos permite demostrar algo muy inesperado. Sabemos que, en este contexto, $0=\{q\in \mathbb{Q}:q\lt 0\}$ y $2=\{q\in\mathbb{Q}:q\lt 2\}$. Por lo tanto, como $q\lt 0$ implica $q\lt 2$, podemos afirmar que

$$
0\subseteq 2
$$

O, con abuso de notación de por medio y sin distinguir el $0$ real del $0$ entero, podríamos incluso escribir $0\in 2$, pero esto es solo consecuencia de la notación elegida.

Sin embargo, como veremos al final, esto no captura ninguna verdad sobre la estructura de los reales sino que simplemente es una consecuencia de nuestra construcción. La afirmación $0\subseteq 2$ es falsa en el modelo de Cauchy, puesto que son clases de equivalencia disjuntas. Cambiando entre modelos astutamente demostramos la aparente contradicción:

$$
0\subseteq 2\quad\text{ y }\quad 0\not\subseteq 2
$$

Pero esto ocurre únicamente porque la inclusión del $0$ en $2$ no dice nada sobre los reales y su estructura, y dice todo sobre el modelo que elegimos para representarlos.

Naturalmente, dadas dos cortaduras $X,Y\in\R$, definimos la suma y el orden como:

- $X + Y=\{x+y:x\in X,y\in Y\}$
- $X\lt Y$ si $X\subsetneq Y$ y $X\leq Y$ si $X\subseteq Y$

Es sencillo ver que la suma y el orden definidos de esta manera cumplen con todas las propiedades que nos interesan. El neutro de la suma es $0=\{q\in\mathbb{Q}:q\lt 0\}$ y el opuesto es $-A=\{q\in\mathbb{Q}:\exists\, r\gt0 \text{ con }-q-r\not\in A\}$. El axioma del supremo en este caso es un regalo: si $S$ es un conjunto de cortes no vacío y acotado superiormente, $\bigcup_{A \in S}A$ es el supremo.

Lo feo en este caso es definir el producto, puesto que hay que tener cuidado con los signos. Por suerte, el problema es simplemente engorroso y no conceptual, por lo que me limitaré a definir el producto y confiarás (o te tomarás el trabajo de demostrar) que efectivamente estamos tratando con un cuerpo.

- Para $A,B\gt 0$, $A\cdot B = \{q\leq 0\} \cup \{ab:a\in A,b\in B\}$
- Si $A\lt 0\leq B$, $A\cdot B = -((-A)\cdot B)$
- Si $A,B\lt 0$, $A\cdot B = (-A)\cdot(-B)$

Resulta entonces que el elemento neutro es $1=\{q\in\mathbb{Q}:q\lt 1\}$ y que el inverso para $A\gt 0$ es $A^{-1}=\{q\in\mathbb{Q}:\exists\,r\gt1 \text{ con }1/(q\cdot r)\not\in A\}\cup\{q\leq 0\}$.

### Expansiones decimales (Stevin 1585)

**Un real es una lista infinita de dígitos.**

Esta es la construcción que todos tenemos en la cabeza desde el colegio. Podemos pensar que $\pi$ es $3.1415\dots$ y que $\sqrt2$ es $1.4142\dots$, y entonces definir a cada real como su expansión decimal.

Notemos que, para escribir los dígitos de $\sqrt{2}$, no hace falta saber qué es $\sqrt{2}$: el primer dígito decimal es el mayor $d_1$ tal que $(1.d_1)^2 \le 2$, el segundo es el mayor $d_2$ tal que $(1.d_1d_2)^2 \le 2$, y así. Son todas cuentas con racionales.

Hay un único detalle que arreglar: $0.999\ldots$ y $1.000\ldots$ son dos listas de dígitos distintas, pero queremos que sean el mismo número. Para eso, simplemente prohibimos una de las dos escrituras. Lo mismo nos sucederá con $0.000\dots$ y $-0.000\dots$.

<div class="env">

**Definición 6 (Expansión decimal).** Una expansión decimal es una expresión $x = \pm\, a_0.d_1d_2d_3\ldots$ con $a_0\in\N_0$, $d_k\in\{0,1,\dots,9\}$ y un signo $+$ o $-$ adelante, que no termina en una cola de nueves (es decir, no existe $N$ tal que $d_k = 9$ para todo $k\geq N$). Además, el $0.000\ldots$ va sin signo: no hay un $-0.000\ldots$.

</div>

Como siempre, el $+$ no lo escribimos, y $a_0.d_1d_2\ldots$ representa a $a_0 + \sum_k d_k 10^{-k}$. La última condición es el mismo problema de antes con otra cara: $0.000\ldots$ y $-0.000\ldots$ serían dos escrituras del mismo número. Llamamos $x_n = \pm\, a_0.d_1\ldots d_n$ al truncamiento de $x$ en el dígito $n$, que es un racional. Luego, definimos los reales como:

$$
\R = \{x : x \text{ es una expansión decimal}\}
$$

Lo más fácil en este caso es el orden. Primero lo definimos entre expansiones sin signo: dadas $x = a_0.d_1d_2\ldots$ e $y = b_0.e_1e_2\ldots$,

- $x \lt y$ si $a_0 \lt b_0$, o si $a_0 = b_0$ y en el primer dígito en el que difieren vale $d_k \lt e_k$.

Es el mismo orden que en un diccionario: te fijás en la primera letra en que dos palabras difieren. Después lo extendemos con los signos mediante $-x\lt 0\lt x$ si $x\gt0$ y entre dos negativos el orden se da vuelta: $-x \lt -y$ si $y \lt x$. La tricotomía y la transitividad son inmediatas, separando en casos según los signos. Acá se ve por qué prohibimos las colas de nueves: si no, tendríamos $0.999\ldots \lt 1.000\ldots$ siendo que queremos que sean iguales.

El axioma del supremo también sale directo. Consideremos $S\subseteq\R$ no vacío y acotado superiormente. Supongamos que tiene reales positivos. Luego, dentro de todos los reales positivos en $S$, llamemos $c_0$ a la mayor parte entera. Sigamos con el primer decimal: de todos los reales positivos cuya parte entera es $c_0$, llamemos $c_1$ al que tiene el mayor primer dígito decimal. Siguiendo, tenemos un real $c_0.c_1c_2c_3\dots$, el cual es supremo de $S$.

Por ejemplo, si $S=\{x\in\R:x\lt 2\}$, los positivos son $S^+=\{x\in\R:0\lt x\lt 2\}$, y su mayor parte entera es $c_0=1$. Tenemos, por ejemplo, el número $1.9\in S^+$, por lo que $c_1=9$. También tenemos $1.99\in S^+$, por lo que $c_2=9$. Siguiendo, vemos que

$$
2 = 1.999\dots = \sup S
$$

Para los subconjuntos de $\R$ que no tienen elementos positivos la extensión es sencilla. En vez de tomar los dígitos $c_n$ mayores, tomamos los menores. Por ejemplo, tal como es esperable,

$$
\sup \{x\in\R:x\lt -2\} = -2.000\dots=-2
$$

Lo feo en este caso son las operaciones. Normalmente, para sumar dos decimales, uno arranca de derecha a izquierda tal como nos enseñaron en el colegio. Es decir, para calcular $1.5 + 2.3$, uno arranca sumando $5+3$ y luego $1+2$. El problema en este caso es que, para los números que tienen infinitos decimales, no es claro cómo realizar esta operación. Y no es menor: en $0.333\ldots + 0.666\ldots$ todos los dígitos suman $9$, y no hay forma de saber cuál es el primer dígito del resultado mirando una cantidad finita de dígitos. Si en algún lugar lejano apareciera un $4$ en el primer sumando, el resultado empezaría con $1$; si apareciera un $2$, empezaría con $0$.

La salida es usar el supremo que acabamos de construir. Para $x,y\geq 0$, los truncamientos $x_n$ son racionales que crecen hacia $x$, así que definimos:

- $x + y = \sup\{x_n + y_n : n\in\N\}$
- $x\cdot y = \sup\{x_n\cdot y_n : n\in\N\}$
- Si $x\geq y$, $x - y = \sup\{x_n - y_n - 10^{-n} : n\in\N\}$

En la resta usamos $y_n + 10^{-n}$, que es el truncamiento de $y$ redondeado para arriba: así $x_n - y_n - 10^{-n}$ queda siempre por debajo de $x-y$ y crece hacia él. Los demás casos se resuelven de la siguiente manera: $(-x)+(-y) = -(x+y)$, $x+(-y)$ es $x-y$ si $x\geq y$ y $-(y-x)$ si no, y $(-x)\cdot y = -(x\cdot y)$.

El neutro de la suma es $0 = 0.000\ldots$ y el del producto es $1 = 1.000\ldots$. Con esta escritura el opuesto es inmediato: $-x$ es $x$ con el signo cambiado. Para el inverso de $x \gt 0$ no hay una fórmula así, y se define también con un supremo: $x^{-1} = \sup\{q \text{ decimal finito} : q\cdot x \lt 1\}$, y para $x\lt 0$, $x^{-1} = -(-x)^{-1}$.

Verificar que todo esto es un cuerpo (sobre todo la asociatividad y la distributividad del producto, con supremos de por medio) es largo y no muy esclarecedor, pero te invito a hacerlo. Lo que sí vale la pena notar es que la construcción depende de la base $10$, que no tiene nada de especial. Todas las definiciones y el análisis que hicimos podríamos haberlo hecho en cualquier otra base. Hay programas que trabajan con reales exactos usando este método en base binaria: un real es una lista de 0s y 1s que se van calculando a medida que se necesitan. Para estos sistemas la suma es un problema, por el mismo obstáculo que describimos antes y que nos llevó a tener que utilizar supremos.

### ¿Con cuál nos quedamos?

Cuando nos interesamos por entender los profundos misterios que traen constantes irracionales como $\pi$ o $\varphi$, el número áureo, nunca aclaramos a qué construcción de los reales nos referimos. Uno podría considerar que no es lo mismo si los reales son clases de equivalencia de sucesiones de Cauchy racionales, cortaduras, expansiones decimales o las numerosas otras formas de construir los reales que existen.

Afortunadamente, nos da lo mismo. Es decir, cuando describimos relaciones entre números reales, como $1+\frac14+\frac19+\frac1{16}+\dots=\frac{\pi^2}6$ o $\varphi = 1+\frac1{1+\frac1{1+\dots}}$, en realidad estamos haciendo mención a la **estructura** de los reales y no a propiedades que dependan de la construcción que elijamos. Esto es explicado en el siguiente teorema, el cual requiere una definición previa.

<div class="env">

**Definición 7 (Isomorfismo de cuerpos ordenados).** Sean $X,Z$ dos cuerpos ordenados. Una función $\varphi:X\to Z$ es un isomorfismo de cuerpos ordenados si es biyectiva y, para todos $x,y\in X$,

<ol type="i">
<li>$\varphi(x+y)=\varphi(x)+\varphi(y)$.</li>
<li>$\varphi(x\cdot y)=\varphi(x)\cdot\varphi(y)$.</li>
<li>$x\lt y \implies \varphi(x)\lt\varphi(y)$</li>
</ol>

</div>

De la definición se puede observar que $\varphi$ respeta la suma, el producto y el orden.

<div class="env">

**Teorema 1 (Unicidad de $\R$).** Sean $X,Z$ dos cuerpos ordenados completos. Luego, existe un único isomorfismo $\varphi:X\to Z$.

</div>

*Idea de la demostración.* Todo cuerpo ordenado contiene una copia de $\mathbb{Q}$: tomamos $1$, después $1+1$, $1+1+1$, sus opuestos y sus cocientes. Un isomorfismo no tiene opción sobre esa copia: como respeta suma y producto, manda $1$ en $1$, y por lo tanto $\frac pq$ en $\frac pq$. Así que sobre los racionales $\varphi$ queda determinada.

Para el resto usamos el axioma del supremo. Primero, implica que $\N$ no está acotado, y de ahí que entre dos elementos cualesquiera hay un racional: $\mathbb{Q}$ es *denso*. Entonces cada $x\in X$ queda determinado por los racionales que tiene a su izquierda, y es natural definir

$$
\varphi(x)=\sup\{\,q\in\mathbb{Q} : q\lt x\,\},
$$

calculando el supremo en $Z$, donde existe porque $Z$ también es completo. Queda verificar que esta $\varphi$ es biyectiva y respeta suma, producto y orden: son cuentas con supremos, más largas que difíciles. La unicidad sale gratis, porque dos isomorfismos coinciden en $\mathbb{Q}$ y, como respetan el orden y $\mathbb{Q}$ es denso, coinciden en todo.

---

Hasta acá llegamos. Me queda pendiente la construcción de otros conjuntos importantes, principalmente los naturales. Cualquier duda, corrección o comentario es más que bienvenida.

Gracias a Richard Dedekind[^1], Charles Méray[^2], Georg Cantor[^3] y Simon Stevin[^4] por las construcciones, a Michael Spivak[^5] por la demostración completa de que todos los cuerpos ordenados completos son el mismo, y a Paul Benacerraf[^6] por preguntarse si $0\in 2$.

[^1]: Richard Dedekind, «Continuity and Irrational Numbers» (1872), en *Essays on the Theory of Numbers*, trad. W. W. Beman, Open Court, 1901.

[^2]: Charles Méray, «Remarques sur la nature des quantités définies par la condition de servir de limites à des variables données» [Remarks on the Nature of Quantities Defined by the Condition of Serving as Limits of Given Variables], *Revue des sociétés savantes des départements, Sciences mathématiques, physiques et naturelles* (4) 10 (1869), 280–289.

[^3]: Georg Cantor, «Über die Ausdehnung eines Satzes aus der Theorie der trigonometrischen Reihen» [On the Extension of a Theorem from the Theory of Trigonometric Series], *Mathematische Annalen* 5 (1872), 123–132.

[^4]: Simon Stevin, *De Thiende* (Leiden, 1585). Traducción al inglés: *Disme: The Art of Tenths*, trad. Robert Norton, 1608.

[^5]: Michael Spivak, *Calculus*, último capítulo.

[^6]: Paul Benacerraf, «What Numbers Could Not Be», *The Philosophical Review* 74(1) (1965), 47–73.
