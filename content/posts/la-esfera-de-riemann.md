---
title: "La esfera de Riemann"
date: 2026-09-01
tags: ["análisis complejo", "topología", "esfera de Riemann"]
summary: "Imaginate que estás parado en un plano, como un estacionamiento vacío o como ℝ², y tenés un amigo parado en otro punto del mismo plano. Pero si te digo que te muevas hacia el infinito, ¿en qué dirección te movés?"
---

---

Imaginate que estás parado en un plano, como un estacionamiento vacío o como **ℝ²**, y tenés un amigo parado en otro punto del mismo plano. Si quisieras acercarte a tu amigo, la tarea sería bastante simple: lo mirás y caminás hacia donde esté. Cualquier camino que elijas va a concluir en el mismo lugar, donde está tu amigo. Pero si te digo que te muevas hacia el infinito, ¿en qué dirección te movés? Podrías moverte hacia la derecha o la izquierda, hacia arriba o abajo, o incluso en diagonal. Podrías caminar en dos direcciones opuestas y seguir caminando por siempre. Esto nos hace preguntarnos: ¿no sería más sencillo que el infinito fuese un punto al que podemos caminar, y que todos los caminos hacia él “lleguen” al mismo lugar?

Para responder esta pregunta, vamos a adentrarnos en la **Esfera de Riemann,** un concepto que transforma el plano complejo en una esfera donde los infinitos se unen en un mismo punto.

---

Hola! Soy Nico Castelao, estudiante de Matemática y Economista, y estoy iniciando este espacio para hablar de ideas que voy aprendiendo en la carrera y que me fascinan. Está pensado como un lugar para compartir y aprender (prometo hacerlo muy visual), así que todas las sugerencias/comentarios/correcciones son más que bienvenidas.

Pasemos a lo que nos reúne.

### ¿Qué es la esfera de Riemann?

La esfera de Riemann, o el plano extendido, se define como[^1]

$$
\hat{\mathbb{C}} = \mathbb{C}\cup\{\infty\}
$$

pero nos centraremos en su representación esférica. Pensemos en el plano complejo (análogo al plano ℝ²), e imaginemos una esfera de radio 1 centrada en el origen (el punto (0,0,0), donde se tocan los ejes). El punto más alto de esa esfera, ubicado en el (0,0,1), lo denominaremos **polo norte.** Tomá un punto cualquiera en el plano complejo. Trazá mentalmente la única recta que une ese punto con el polo norte. Esa recta interseca a la esfera en un único punto (sin contar al polo norte). Además, si tomabas otro punto en el plano complejo, este procedimiento resultaría en otro punto de la esfera, distinto al anterior:

{{< video "/videos/la-esfera-de-riemann/v1.mp4" >}}

Entonces, este proceso de trazar una recta y quedarnos con el punto que está en la recta y la esfera a la vez, distinto al (0,0,1), nos dice que a cada punto del plano le corresponde un único punto de la esfera, y a cada punto de la esfera le corresponde un único punto en el plano. Es decir, tenemos una **biyección** entre el plano complejo y la esfera.

En particular, si uno toma un número *z = x + y*i en el plano complejo, puede hacer uso de la siguiente función para encontrar el punto de la esfera correspondiente:

$$
\phi:\hat{\mathbb{C}}\to S^2,\hspace{1cm}\phi(z) = \left(\frac{2x}{1+x^2+y^2},\frac{2y}{1+x^2+y^2},\frac{x^2+y^2-1}{1+x^2+y^2}\right)
$$

donde <em>S<sup>2 </sup></em>es la esfera unitaria. Esta función, denominada **proyección estereográfica**[^2] y utilizada comúnmente en el diseño de mapas, es biyectiva. Aún más, resulta continua y con inversa continua, por lo que el plano extendido y la esfera son homeomorfos.

### Hacia el infinito

Atendamos ahora a nuestra cuestión central. ¿Qué me dice esta proyección cuando me acerco al infinito? Tomá un punto en el plano complejo y, para hacer las cosas sencillas, alejate del origen siguiendo una línea recta hacia el infinito. Mientras te vas alejando, pensá en cuáles son los puntos de la esfera que le corresponden. Si lo imaginas bien, te estarás dando cuenta de que cada vez que te alejas en el plano, el punto de la esfera correspondiente se va acercando al polo norte. Además, podrás convencerte de que cualquier punto del plano, al trazar la recta que lo une con el polo norte, esa recta toca a la esfera en algun punto distinto al polo norte.

Entonces, identificamos al polo norte con el punto ∞ en el plano extendido. Si tomás cualquier otro punto en el plano complejo y te alejas del origen de la forma en la que desees, vas a ver que siempre te acercás, en su proyección en la esfera, al polo norte.

Visualmente:

{{< video "/videos/la-esfera-de-riemann/v2.mp4" >}}

Para quienes lo quieran exacto,

$$
\text{si } \lvert z\rvert \to \infty, \text{ entonces } \phi(z)\to (0,0,1)
$$

o, directamente y aprovechando la continuidad de *ϕ*,

$$
\phi(\infty) = (0,0,1)
$$

¡Solucionamos nuestro problema! Cualquiera sea la forma en la que te vayas al infinito, te corresponderá un único punto en la esfera: el polo norte.

---

## ¿Y todo esto, qué?

Si me creíste hasta acá que la esfera de Riemann funciona, representa al plano complejo y nos deja tratar al infinito como un punto, seguí leyendo porque ahora vamos a ver varias consecuencias muy interesantes.

### Rectas circulares

Tomá una circunferencia del plano complejo centrada en el origen. Si a cada punto de esa circunferencia le vas asignando su correspondiente punto en la esfera, vas formando una circunferencia en la esfera. Esta circunferencia tiene altura constante, es decir, es “plana”[^3]. Cuesta verlo, dejame ayudar:

{{< video "/videos/la-esfera-de-riemann/v3.mp4" >}}

Ahora pensá en cualquier otra circunferencia del plano, que no esté centrada en el origen. De nuevo, esta circunferencia corresponde a una circunferencia de la esfera, pero esta vez estará inclinada. Mirá:

{{< video "/videos/la-esfera-de-riemann/v4.mp4" >}}

Una vez que esto se haya asentado en tu cabeza, te propongo dar un pasito más.

Tomá dos puntos del plano complejo, **z** y ***w*** , y trazá la circunferencia centrada en **z** que pasa por **w**. Dejá **w** quieto y llevá **z** hacia el infinito. Si le haces zoom al punto **w** y te concentrás en su alrededor, notarás que se parece cada vez más a una recta. Ya sabés:

{{< video "/videos/la-esfera-de-riemann/v5.mp4" >}}

En la esfera, inicialmente tenemos una circunferencia la cual, a medida que **z** se aleja hacia el infinito, se va inclinando más y más. En el infinito, esta circunferencia pasa por el polo norte. Fijate:

{{< video "/videos/la-esfera-de-riemann/v6.mp4" >}}

¿Qué nos dice esto?

> **Las rectas en el plano complejo son circunferencias en la esfera que pasan por el polo norte**

Y, también a la inversa, si una circunferencia de la esfera pasa por el polo norte, entonces la corresponde una recta en el plano puesto que debe contener en su proyección al infinito.

### El plano extendido es compacto

Una propiedad que nos puede interesar del plano extendido es su **compacidad**. Sin entrar en la definición formal[^4], diremos que algo es compacto si, cuando decidís caminar infinitamente sobre el plano, hay algún punto al que volvés “sistemáticamente”. Es decir, un subconjunto no es compacto si, para cualquier punto del plano, existe un momento a partir del cual el caminante nunca se va a acercar lo suficiente.

En el plano complejo, sin contar el infinito como un punto, un caminante podría irse al infinito y nunca volver, por lo que no habría ningún punto al que vuelva “sistemáticamente". Entonces, el plano complejo no es compacto.

Pero agregale el infinito. Ese viajero ahora sí se está acercando a un punto: se está acercando al infinito, al polo norte de nuestra esfera. Intuitivamente, al agregar el infinito tapamos el *agujero* que tenía nuestro plano complejo y, gracias a haberlo agregado, podemos disfrutar decir que **el plano extendido es compacto.**

### Funciones en el infinito

Prometo que esto es lo último. Mirá esta función:

$$
f:\hat{\mathbb{C}} \to \hat{\mathbb{C}},\quad f(z)=\frac{1}{z}
$$

Tu profesor/a de Mate 1 te diría que “tenés que restringir el dominio para evitar dividir por 0”. Pero vos, que ya leíste este post y ahora vivís en el plano extendido, podrías escribir, sin ninguna contradicción,

$$
f(0) = \frac{1}{0}=\infty
$$

y

$$
f(\infty)=0
$$

Como te imaginarás, esto nos permite estudiar funciones tratando al infinito como un punto más. Por ejemplo, en este caso, diríamos que **el infinito es una raíz de** ***f .***

---

Esto fue todo. Espero te haya gustado y, como dije al principio, agradezco cualquier sugerencia, comentario y/o corrección.

Gracias a Claude por los videos y a John B. Conway por escribir *Functions of one complex variable I.*

[^1]: Los números complejos (de la forma *a+b*i, donde i<sup>2</sup> = -1) y el infinito. Me referiré a los complejos como el *plano complejo.*

[^2]: Comúnmente se define la proyección estereográfica como la inversa de *ϕ*, pero acá vamos en contramano.

[^3]: Es decir, cada punto de la circunferencia tiene la misma tercera coordenada.

[^4]: Un subconjunto es compacto si todo cubrimiento por abiertos admite subcubrimiento finito, aunque acá aprovecharemos una equivalencia en el contexto de espacios métricos: un subconjunto es compacto si y solo si toda sucesión admite una subsucesión convergente. El plano extendido es compacto pues S<sup>2 </sup>es cerrado y acotado en **ℝ**<sup>3</sup><strong><sup> </sup></strong>y *ϕ* es homeomorfismo.
