Samuel Nankervis
December 4th, 2026
Math 4400, Homework 10
Dr. Han


**Questions from 7.2:** 
**Problem 2:** 
Using the Dirichlet function, give an example of a function $f$ such that $\vert{}f\vert{}$ is integrable, but $f$ is not integrable.

Consider the Dirichlet function:
$$f(x) = \begin{cases} 1 & \text{for } x \text{ rational} \\ -1 & \text{for } x \text{ irrational} \end{cases}$$
on the interval $[0,1]$.
$\vert{} f(x)\vert{} = \vert{}1\vert{} = 1$ for all rational numbers for $x \in [0,1]$.
$\vert{} f(x)\vert{} = \vert{}-1\vert{} = 1$ for all irrational numbers for $x \in [0,1]$.
So $\vert{} f(x)\vert{} = 1$ for all $x \in [0,1]$.
Because $\vert{} f(x)\vert{}$ is constant on $[0,1]$, we know that $\vert{} f(x)\vert{}$ is continuous on $[0,1]$ and therefore integrable on $[0,1]$.

We use the proof from Example 5 in 7.1 to show that $f(x)$ is not integrable on $[0, 1]$:

Let $P$ be any partition of $[0, 1]$. Because rational and irrational numbers are dense on $[0, 1]$, every interval contains both rational numbers and irrational numbers.

Thus $M_j = 1, m_j = -1$.

$$U(f, P) = \sum_{j=1}^n (M_j)(x_j - x_{j-1}) = \sum_{j=1}^n (1)(x_j - x_{j-1}) = 1$$
$$L(f, P) = \sum_{j=1}^n (m_j)(x_j - x_{j-1}) = \sum_{j=1}^n (-1)(x_j - x_{j-1}) = -1$$
$$\overline{\int_a^b} f = 1, \quad \text{and} \quad \underline{\int_a^b} f = -1$$
$\overline{\int_a^b} f \ne \underline{\int_a^b} f$, $f(x)$ is not integrable on $[0, 1]$.


**Problem 3(b):**
Let $f$ be continuous on an open interval $I$. Suppose that $\int_a^b f = 0$ for every closed interval $[a, b] \subset I$. Show that $f(x) = 0$ for all $x \in I$.

Suppose that the conclusion is not true, there exists some $x_{0} \in I$ such that $f(x_{0}) = c \not =0$.

We break the problem into two cases:
Case 1, $c>0$:

Because $f$ is continuous at $x_{0} \in I$, for $\epsilon = \frac{c}{2} >0$, there exists $\delta>0$ such that $(x_{0}-\delta,x_{0}+\delta) \subset I$, and if $\vert{}x - x_0\vert{} < \delta$ then $\vert{}f(x) - f(x_0)\vert{} < \epsilon = \frac{c}{2} \tag{1}$.
$\vert{}x - x_0\vert{} < \delta \Leftrightarrow -\delta < x - x_0 < \delta \Leftrightarrow x_0 - \delta < x < x_0 + \delta$
$\vert{}f(x) - f(x_0)\vert{} < \frac{c}{2} \Leftrightarrow \frac{-c}{2} < f(x) - f(x_0) < \frac{c}{2} \Leftrightarrow f(x_0) - \frac{c}{2} < f(x) < f(x_0) + \frac{c}{2} \Leftrightarrow \frac{c}{2} < f(x) < \frac{3c}{2}$

$\int_{x_0 - \delta}^{x_0 + \delta} f(x)dx \ge \int_{x_0 - \delta}^{x_0 + \delta} \frac{c}{2} = \frac{c}{2} \int_{x_0 - \delta}^{x_0 + \delta} 1dx = \delta c > 0$

This is a contradiction because we assumed that $\int_a^b f = 0$ for every closed interval $[a, b] \subset I$, yet this closed interval is greater than zero.

Case 2, $c<0$:

$f(x)$ is continuous at $x_0$, for $\epsilon = \frac{-c}{2} > 0$, there exists $\delta > 0$ such that $(x_0 - \delta, x_0 + \delta) \subset I$, and if $\vert{}x - x_0\vert{} < \delta$ then $\vert{}f(x) - f(x_0)\vert{} < \epsilon = \frac{-c}{2} \tag{1}$.
$\vert{}x - x_0\vert{} < \delta \Leftrightarrow -\delta < x - x_0 < \delta \Leftrightarrow x_0 - \delta < x < x_0 + \delta$
$\vert{}f(x) - f(x_0)\vert{} < \frac{-c}{2} \Leftrightarrow \frac{c}{2} < f(x) - f(x_0) < \frac{-c}{2} \Leftrightarrow f(x_0) + \frac{c}{2} < f(x) < f(x_0) + \frac{-c}{2} \Leftrightarrow \frac{3c}{2} < f(x) < \frac{c}{2}$

$\int_{x_0 - \delta}^{x_0 + \delta} f(x)dx \le \int_{x_0 - \delta}^{x_0 + \delta} \frac{c}{2} = \frac{c}{2} \int_{x_0 - \delta}^{x_0 + \delta} 1dx = \delta c < 0$

This is a contradiction because we assumed that $\int_a^b f = 0$ for every closed interval $[a, b] \subset I$, yet this closed interval is less than zero.

Because both cases contradict the assumption that the conclusion is not true, we have proven that the conclusion is true.


**Questions from 7.3:** 
**Problem 4:** 
Calculate the derivatives with respect to $x$ of the following functions:
a) $\int_{x}^{x^2} \frac{1}{1 + t^2} \, dt$
$\int_{x}^{x^2} \frac{1}{1 + t^2} \, dt = \arctan(x^2)- \arctan(x)$ 
$\frac{d}{dx}(\arctan(x^2)- \arctan(x)) = \frac{2x}{1+x^4}-\frac{1}{1+x^2}$

b) $\int_{\sqrt{x}}^{\sqrt{x^2 + 1}} \sin t \, dt.$
$\int_{\sqrt{x}}^{\sqrt{x^2 + 1}} \sin t \, dt = -\cos(\sqrt{ x^2+1 })+\cos(\sqrt{ x })$
$\frac{d}{dx}(-\cos(\sqrt{ x^2+1 })+\cos(\sqrt{ x })) = \sin(\sqrt{ x^2+1 }) \frac{1}{2\sqrt{ x^2+1 }}2x-\sin(\sqrt{ x }) \frac{1}{2\sqrt{ x }}$

**Problem 9(a):**
Let $f \in C^{n+1}$.
a) Use integration by parts to deduce
$$f(x) = f(0) + x f'(0) - \int_0^x (s - x) f''(s) \, ds.$$
First, we use integration by parts,$\int uv\, ds = u\int v \, ds- \int u'(\int v \, ds)\,ds$, to solve our integral:
let $u = (s - x)$
let $v = f''(s)$.
$u' = \frac{d}{ds}(s-x)=1$
$\int v \, ds = f'(s)$

$\int_0^x (s - x) f''(s) \, ds =$ 
$\left( (s-x)f'(s)-\int 1f'(s)\,ds \right)\bigg|_{s=0}^{x} =$ 
$(s-x)f'(s)-f(s)\bigg|_{s=0}^{x} =$ 
$(x-x)f'(x)-f(x)-(-xf'(0)-f(0)) =$
$-f(x)+xf'(0)+f(0)$

Plugging this in to our original equation, we have:
$f(0) + x f'(0) - \int_0^x (s - x) f''(s) \, ds =$ 
$f(0) + x f'(0) -(-f(x)+xf'(0)+f(0)) =$ 
$f(0) + x f'(0) + f(x)-xf'(0)-f(0) =$
$f(x)$


**Questions for homework 10:**
**Problem 1.** Let $f : [3, 6] \to \mathbb{R}$ be a continuous function and $f(x) \ge 0$ for all $x \in [3, 6]$. If $f(5) = 2$, show that $\int_3^6 f(x)dx > 0$.

Because $f$ is continuous on $[3,6]$, $f$ is continuous at $x=5$. For $\epsilon = \frac{2}{2} = 1 > 0$, there exists $\delta>0$ such that $(5-\delta,5+\delta)\subset (3,6)$, and if $\vert{}x-5\vert{}<\delta$, then $\vert{}f(x)-f(5)\vert{}<\epsilon = 1$. 
This implies that $-1<f(x)-f(5)<1 \implies f(5)-1<f(x)<f(5)+1 \implies$ 
$1<f(x)<3$ when $x\in(5-\delta,5+\delta)$
$\int_{3}^{6} f(x)dx = \int_{3}^{5-\delta} f(x)dx + \int_{5-\delta}^{5+\delta} f(x)dx + \int_{5+\delta}^{6} f(x)dx$.
$\int_{3}^{5-\delta} f(x)dx\ge 0$
$\int_{5-\delta}^{5+\delta} f(x)dx > 0$
$\int_{5+\delta}^{6} f(x)dx \ge 0$
So $\int_{3}^{6} f(x)dx > 0$

**Problem 2.** Let $f$ be a continuous function on an open interval $I$. Suppose that $\int_a^b f \le 0$ for every closed interval $[a, b] \in I$. Show that $f(x) \le 0$ for all $x \in I$.

Suppose the conclusion is not true, there exists $x_0 \in I$ such that $f(x_0) = c > 0$.

Because $f$ is continuous at $x_{0} \in I$, for $\epsilon = \frac{c}{2} >0$, there exists $\delta>0$ such that $(x_{0}-\delta,x_{0}+\delta) \subset I$, and if $\vert{}x - x_0\vert{} < \delta$ then $\vert{}f(x) - f(x_0)\vert{} < \epsilon = \frac{c}{2} \tag{1}$.
$\vert{}x - x_0\vert{} < \delta \Leftrightarrow -\delta < x - x_0 < \delta \Leftrightarrow x_0 - \delta < x < x_0 + \delta$
$\vert{}f(x) - f(x_0)\vert{} < \frac{c}{2} \Leftrightarrow \frac{-c}{2} < f(x) - f(x_0) < \frac{c}{2} \Leftrightarrow f(x_0) - \frac{c}{2} < f(x) < f(x_0) + \frac{c}{2} \Leftrightarrow \frac{c}{2} < f(x) < \frac{3c}{2}$

$\int_{x_0 - \delta}^{x_0 + \delta} f(x)dx \ge \int_{x_0 - \delta}^{x_0 + \delta} \frac{c}{2} = \frac{c}{2} \int_{x_0 - \delta}^{x_0 + \delta} 1dx = \delta c > 0$

This is a contradiction because we assumed that $\int_a^b f \le 0$ for every closed interval $[a, b] \subset I$, yet this closed interval is greater than zero. This contradicts the assumption that the conclusion is not true. Thus, we have proven that the conclusion is true.


**Problem 3.**
$$f(x) = \begin{cases} -1 & 0 \le x < 1 \\ 1 - x & 1 \le x < 2 \\ x - 1 & x \ge 2. \end{cases}$$
Compute $F(x) = \int_0^x f(t)dt$.

If $0\le x<1$, because $0\le t\le x$, and $0 \le x <1$, we have $0\le t \le x < 1$.
Thus $f(t)=-1$. $F(x) = \int_0^x f(t)dt = \int_0^x -1dt = -t\bigg|_{t=0}^{x} =-x$.

If $1\le x<2$, $F(t)$ can be written as $\int_0^1 f(t)dt+\int_1^x f(t)dt$
When $0\le t\le 1$, $f(t) = -1$
When $1\le t\le x$, we have $1\le t\le x< 2$. Thus $f(t) = 1-t$
Therefore, $F(x) = \int_0^x f(t)dt = \int_0^1 f(t)dt+\int_1^x f(t)dt = \int_0^1 -1dt+\int_1^x 1-t\,dt = -t\bigg|_{t=0}^{1} + t-\frac{1}{2}t^2\bigg|_{t=1}^{x}=-1+x-\frac{1}{2}x^2-1+\frac{1}{2} =-\frac{1}{2}x^2+x-\frac{3}{2}$.

If $2\le x$, $F(t)$ can be written as $\int_0^1 f(t)dt+\int_1^2 f(t)dt + \int_2^x f(t)dt$
When $0\le t\le 1$, $f(t) = -1$
When $1\le t\le 2$, $f(t) = 1-t$
When $2\le t\le x$, we have $2\le t\le x$. Thus $f(t) = t-1$
Therefore, $F(x) = \int_0^x f(t)dt = \int_0^1 f(t)dt+\int_1^2 f(t)dt+\int_2^x f(t)dt = \int_0^1 -1dt+\int_1^2 1-t\,dt + \int_2^x t-1\,dt = -t\bigg|_{t=0}^{1} + t-\frac{1}{2}t^2\bigg|_{t=1}^{2} + \frac{1}{2}t^2-t\bigg|_{t=2}^{x}=-1+2-\frac{1}{2}2^2-1+\frac{1}{2} + \frac{1}{2}x^2-x-\left( \frac{1}{2} 2^2 - 2\right)=\frac{1}{2}x^2-x-\frac{3}{2}$.

Thus,
$$F(x) = \begin{cases} -x & 0 \le x < 1 \\ -\frac{1}{2}x^2+x-\frac{3}{2} & 1 \le x < 2 \\ \frac{1}{2}x^2-x-\frac{3}{2} & x \ge 2. \end{cases}$$


**Problem 4.** If $f(x + p) = f(x)$ for all $x$, we say $f$ is periodic with period $p$. Suppose that $f$ is continuous and periodic with period $2$. Show that
$$\int_a^{a+2} f(t)dt = \int_0^2 f(t)dt$$
for all $a \in \mathbb{R}$.

Let $F(a) = \int_a^{a+2} f(t)dt = F(t)\bigg|_{t=a}^{a+2} = F(a+2)-F(a)$.
Because $f(t)$ is continuous, $F(a)$ is differentiable with respect to $a$, and 
$F'(a) = f(a+2)(a')-f(a)(a') = f(a+2)-f(a)$
Because $f$ is periodic with period $p=2$, $f(a+2) = f(a)$.
Thus $F'(a) =f(a+2)-f(a) = 0$.
$F(a)$ is a constant function. Therefore, $F(a) = F(0)$ for any $a \in \mathbb{R}$.
Because $F(a) =\int_a^{a+2} f(t)dt$ and $F(0) = \int_a^{a+2} f(t)dt$, $\int_a^{a+2} f(t)dt = \int_0^2 f(t)dt$.

