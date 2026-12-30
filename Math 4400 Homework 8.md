Samuel Nankervis
November 9th, 2026
Math 4400, Homework 8
Dr. Han

Page 133 problem 1:
Let
$$f(x) = \begin{cases} 0 & \text{for } x \le 0 \\ x^2 & \text{for } x \ge 0 \end{cases}.$$
Show that $f \in C^1(\mathbb{R})$ but that $f \notin C^2(\mathbb{R})$.

If $x< 0$, $f'(x) = 0$.
If $x> 0$, $f'(x) = 2x$.
At $x=0$,
$f'(0^+) = \lim_{ h \to 0^+ } \frac{f(0+h)-f(0)}{h} = \lim_{ h \to 0^+ } \frac{h^2}{h}$. Because we are in $\frac{0}{0}$ form we apply L'Hôpital's rule.
$\lim_{ h \to 0^+ }\frac{h^2}{h} = \lim_{ h \to 0^+ }\frac{2h}{1} =0$.
$f'(0^-) = \lim_{ h \to 0^- } \frac{f(0+h)-f(0)}{h} = \lim_{ h \to 0^- } \frac{0}{h} = 0$. 
Because the right derivative is equal to the left derivative. The derivative $f'(0)$ exists, so $f \in C^1(\mathbb{R})$

If $x< 0$, $f''(x) = 0$.
If $x> 0$, $f''(x) = 2$.
At $x=0$,
$f''(0^+) = \lim_{ h \to 0^+ } \frac{f'(0+h)-f'(0)}{h} = \lim_{ h \to 0^+ } \frac{2h}{h} = 2y$.
At $x=0^-$,
$f''(0^-) = \lim_{ h \to 0^- } \frac{f'(0+h)-f'(0)}{h} = \lim_{ h \to 0^- } \frac{0}{h} = 0$. 
Because the right derivative doesn't equal the left derivative. The derivative $f''(0)$ doesn't exist, 
so $f \notin C^2(\mathbb{R})$.


Page 133 problem 2:
This exercise involves the chain rule and higher derivatives. Suppose that $f, g \in C^3(\mathbb{R})$. Let $h(x) = f(g(x))$. Compute $h''(x)$ and $h'''(x)$.

$h(x) =f(g(x))$
$h'(x) =f'(g(x))\times g'(x)$
$h''(x) =f''(g(x))g'(x)^2 + f'(g(x))g''(x)$
$h'''(x) =\frac{d}{dx}((f''(g(x))\times g'(x)^2) + (f'(g(x))\times g''(x)))$
derivative of the first part:
$\frac{d}{dx}(f''(g(x))\times g'(x)^2) = f'''(g(x))g'(x)^3 + f''(g(x))2g'(x)g''(x)$.
derivative of the second part:
$\frac{d}{dx}(f'(g(x))\times g''(x)) = f''(g(x))g'(x)g''(x)+f'(g(x))g'''(x)$

$h'''(x) = f'''(g(x))g'(x)^3 + f''(g(x))2g'(x)g''(x) + f''(g(x))g'(x)g''(x)+f'(g(x))g'''(x)$
$h'''(x) = f'''(g(x))g'(x)^3 + 3f''(g(x))g'(x)g''(x)+f'(g(x))g'''(x)$

Problem 1:
Find the Taylor polynomial $P_3(x)$ for $f(x) = \sin x$ at $x = \frac{\pi}{4}$.

$f'(x) = \cos(x)$
$f''(x) = -\sin(x)$
$f'''(x) = -\cos(x)$

$f\left( \frac{\pi}{4} \right) =\sin\left( \frac{\pi}{4} \right) = \frac{\sqrt{ 2 }}{2}$
$f'\left( \frac{\pi}{4} \right) =\cos\left( \frac{\pi}{4} \right) = \frac{\sqrt{ 2 }}{2}$
$f''\left( \frac{\pi}{4} \right) =-\sin\left( \frac{\pi}{4} \right) = -\frac{\sqrt{ 2 }}{2}$
$f'''\left( \frac{\pi}{4} \right) =-\cos\left( \frac{\pi}{4} \right) = -\frac{\sqrt{ 2 }}{2}$

$P_{3}(x) = \frac{\sqrt{ 2 }}{2}+\frac{\sqrt{ 2 }}{2}\left( x-\frac{\pi}{4} \right)-\frac{\sqrt{ 2 }}{4}\left( x-\frac{\pi}{4} \right)^2-\frac{\sqrt{ 2 }}{12}\left( x-\frac{\pi}{4} \right)^3$

Problem 2:
Find the Taylor polynomial $P_4(x)$ for $f(x) = x^4 + 3x^2 + 2$ at $x = 1$.

$f'(x) = 4x^3+6x$
$f''(x) = 12x^2+6$
$f'''(x) = 24x$
$f''''(x) = 24$

$f(1) = 6$
$f'(1) = 10$
$f''(1) = 18$
$f'''(1) = 24$
$f''''(1) =24$

$P_{4}(x) = 6+10(x-1)+5(x-1)^2+3(x-1)^3+(x-1)^4+\frac{1}{5}(x-1)^5$

Problem 3:
$$f(x) = \begin{cases} -(x - 1)^3 & x \ge 1 \\ (x - 1)^3 & x < 1. \end{cases}$$
Show that $f(x) \in C^2(R)$, but $f \notin C^3(R)$.

When $x>1$,
$f'(x) = -3(x-1)^2$.
When $x<1$,
$f'(x) = 3(x-1)^2$.
When $x=1$,
$f'(1^+) = \lim_{ h \to 0^+ } \frac{f(1+h)-f(1)}{h} = \lim_{ h \to 0^+ } \frac{-((1+h)-1)^3}{h} = \lim_{ h \to 0^+ }-\frac{h^3}{h}= \lim_{ h \to 0^+ }-\frac{h^2}{1} = 0$
$f'(1^-) = \lim_{ h \to 0^- } \frac{f(1+h)-f(1)}{h} = \lim_{ h \to 0^- } \frac{((1+h)-1)^3}{h} = \lim_{ h \to 0^- }\frac{h^3}{h}= \lim_{ h \to 0^- }\frac{h^2}{1} = 0$

So $f(x) \in C^1(R)$, and
$$f'(x) = \begin{cases} -3(x - 1)^2 & x \ge 1 \\ 3(x - 1)^2 & x < 1. \end{cases}$$
When $x>1$,
$f''(x) = -6(x-1)$
When $x<1$,
$f''(x) = 6(x-1)$
When $x=1$,
$f'(1^+) = \lim_{ h \to 0^+ } \frac{f'(1+h)-f'(1)}{h} = \lim_{ h \to 0^+ } \frac{-3((1+h)-1)^2}{h} = \lim_{ h \to 0^+ }-\frac{-3h^2}{h}= \lim_{ h \to 0^+ }-\frac{-3h}{1} = 0$
$f'(1^-) = \lim_{ h \to 0^- } \frac{f'(1+h)-f'(1)}{h} = \lim_{ h \to 0^- } \frac{3((1+h)-1)^2}{h} = \lim_{ h \to 0^- }\frac{3h^2}{h}= \lim_{ h \to 0^- }\frac{3h}{1} = 0$
So $f(x) \in C^2(R)$, and 
$$f''(x) = \begin{cases} -6(x - 1) & x \ge 1 \\ 6(x - 1) & x < 1. \end{cases}$$
When $x=1$,
$f'(1^+) = \lim_{ h \to 0^+ } \frac{f''(1+h)-f''(1)}{h} = \lim_{ h \to 0^+ } \frac{-6((1+h)-1)}{h} = \lim_{ h \to 0^+ }-\frac{-6h}{h}= \lim_{ h \to 0^+ }-\frac{-6}{1} = -6$
$f'(1^-) = \lim_{ h \to 0^- } \frac{f''(1+h)-f''(1)}{h} = \lim_{ h \to 0^- } \frac{6((1+h)-1)}{h} = \lim_{ h \to 0^- }\frac{6h}{h}= \lim_{ h \to 0^- }\frac{6}{1} = 6$.
The right limit does not equal the left limit, so $f'''(1)$ is undefined and therefore $f \notin C^3(R)$

Problem 4: 
Use the definition of the convex function to show that $f(x) = \vert{}x + 2\vert{}$ is convex.

Definition 5.5 defines a convex function: 
**Definition 5.5**: Let $I \subset \mathbb{R}$ be an open interval and let $f : I \to \mathbb{R}$. The function $f$ is convex on $I$, if for each pair $x_0, x_1 \in I$,
$$f((1 - t)x_0 + tx_1) \le (1 - t)f(x_0) + tf(x_1) \quad \text{for} \quad 0 \le t \le 1.$$

Let $x_{0},x_{1}\in \mathbb{R}$, and $0\le t\le1$. Then,
$f((1 - t)x_0 + tx_1) = \vert(1 - t)x_0 + tx_1+2\vert$.
$f(x_{0}) = \vert x_{0}+2\vert$
$f(x_{1}) = \vert x_{1}+2\vert$
$2 = 2(1 − t) + 2t$

$\vert(1 - t)x_0 + tx_1+2\vert =$
$\vert(1 - t)x_0 + tx_1+2(1-t)+2t\vert =$
$\vert((1-t)x_{0}+2(1-t))+(tx_{1}+2t)\vert =$
$\vert(1-t)(x_{0}+2)+t(x_{1}+2)\vert \le \vert\vert(1-t)(x_{0}+2)\vert+\vert t(x_{1}+2)\vert\vert$
$1-t$ and $t$ are always positive, so they can be pulled out of the absolute value.
$\vert\vert(1-t)(x_{0}+2)\vert+\vert t(x_{1}+2)\vert\vert = \vert(1-t)\vert(x_{0}+2)\vert+t\vert (x_{1}+2)\vert\vert$.
Because $(1-t),t,\vert x_{0}+2\vert,$ and $\vert x_{1}+2\vert$ are all positive and added together, we can get rid of the absolute value on the outside of the equation.
$\vert(1-t)\vert(x_{0}+2)\vert+t\vert (x_{1}+2)\vert\vert = (1-t)\vert(x_{0}+2)\vert+t\vert (x_{1}+2)\vert = (1-t)f(x_{0})+tf(x_{1})$.
By definition 5.5, we have shown that $f(x) = \vert{}x + 2\vert{}$ is convex.
