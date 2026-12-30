Samuel Nankervis
November 17th, 2026
Math 4400, Homework 9
Dr. Han

**Problem 1.** 
Suppose that $f, g \in C^2(\mathbb{R})$, $f$ and $g$ are convex, and $f$ is increasing on $\mathbb{R}$. Show that $f(g(x))$ is convex on $\mathbb{R}$.

Because $f(x)$ is increasing, we know that:
$f'(x) \ge 0$ 
Because $f(x)$ and $g(x)$ are convex, we know that:
$f''(x) \ge 0$ and $g''(x) \ge 0$

$\frac{d}{dx}(f(g(x))) = f'(g(x))\cdot g'(x)$.
$\frac{d}{dx}(f'(g(x))\cdot g'(x)) = f''(g(x))\cdot g'(x) \cdot g'(x) \cdot f'(g(x))\cdot g''(x) = f''(g(x))\cdot g'(x)^2 \cdot f'(g(x))\cdot g''(x)$.

Because $f''(x)\ge 0$, $f''(g(x)) \ge 0$.
Because $f'(x)\ge 0$, $f(g(x)) \ge 0$.
Because $x^2 \ge 0$ for all $x \in \mathbb{R}$, $g'(x)^2 \ge 0$  
As mentioned earlier, $g''(x) \ge 0$ because $g(x)$ is convex.
Multiplying these positive inequalities, we have:
$f''(g(x))\cdot g'(x)^2 \cdot f'(g(x))\cdot g''(x) \ge 0$
Thus, $f(g(x))$ is convex.

**Problem 2.** 
Show that $f(x) = \frac{1}{\vert{}2x - 3\vert{} + 1}$ is Lipschitz continuous on $R$.

$\vert{} f(x) - f(y)\vert{} = \vert{} \frac{1}{\vert{}2x-3\vert{}+1}- \frac{1}{\vert{}2y-3\vert{}+1}\vert{}$
$= \vert{}\frac{\vert{}2y-3\vert{}+1-(\vert{}2x-3\vert{}+1)}{(\vert{}2y-3\vert{}+1)(\vert{}2x-3\vert{}+1)}\vert{}$
$= \vert{}\frac{\vert{}2y-3\vert{}-\vert{}2x-3\vert{}}{(\vert{}2y-3\vert{}+1)(\vert{}2x-3\vert{}+1)}\vert{}$
$\le \vert{}\frac{2y-3-2x+3}{(\vert{}2y-3\vert{}+1)(\vert{}2x-3\vert{}+1)}\vert{}$
$=\frac{2\vert{}x-y\vert{}}{(\vert{}2y-3\vert{}+1)(\vert{}2x-3\vert{}+1)}$
$=\frac{2}{(\vert{}2y-3\vert{}+1)(\vert{}2x-3\vert{}+1)}\vert{}x-y\vert{}$
Now we find an upper bound for $\frac{2}{(\vert{}2y-3\vert{}+1)(\vert{}2x-3\vert{}+1)}$
$\vert{}2y-3\vert{}+1 \ge 1$
$\vert{}2x-3\vert{}+1 \ge 1$
$\frac{2}{(\vert{}2y-3\vert{}+1)(\vert{}2x-3\vert{}+1)} \le \frac{2}{(1)(1)} = 2$.
Thus $f(x) = \frac{1}{\vert{}2x - 3\vert{} + 1}$ is Lipschitz continuous with a Lipschitz constant of $2$.

**Problem 3.** 
Show that $f(x) = \frac{1}{1 + \vert{}x\vert{}^2}$ is Lipschitz continuous on $R$.
$\vert{} f(x) - f(y)\vert{}$
$= \vert{}\frac{1}{1+\vert{}x\vert{}^2}-\frac{1}{1+\vert{}y\vert{}^2}\vert{}$
$= \vert{}\frac{1+\vert{}y\vert{}^2-(1+\vert{}x\vert{}^2)}{(1+\vert{}x\vert{}^2)(1+\vert{}y\vert{}^2)}\vert{}$
$= \vert{}\frac{\vert{}y\vert{}^2-\vert{}x\vert{}^2)}{(1+\vert{}x\vert{}^2)(1+\vert{}y\vert{}^2)}\vert{}$
$= \vert{}\frac{y^2-x^2}{(1+\vert{}x\vert{}^2)(1+\vert{}y\vert{}^2)}\vert{}$
$= \vert{}\frac{-(x+y)(x-y)}{(1+\vert{}x\vert{}^2)(1+\vert{}y\vert{}^2)}\vert{}$
$= \frac{\vert{}(x+y)(x-y)\vert{}}{(1+\vert{}x\vert{}^2)(1+\vert{}y\vert{}^2)}$
$= \frac{\vert{}x+y\vert{}}{(1+\vert{}x\vert{}^2)(1+\vert{}y\vert{}^2)}\vert{}x-y\vert{}$
$\le \frac{\vert{}x\vert{}+\vert{}y\vert{}}{(1+\vert{}x\vert{}^2)(1+\vert{}y\vert{}^2)}\vert{}x-y\vert{}$
Now we find an upper bound for $\frac{\vert{}x\vert{}+\vert{}y\vert{}}{(1+\vert{}x\vert{}^2)(1+\vert{}y\vert{}^2)} = \frac{\vert{}x\vert{}}{(1+\vert{}x\vert{}^2)(1+\vert{}y\vert{}^2)}+\frac{\vert{}y\vert{}}{(1+\vert{}x\vert{}^2)(1+\vert{}y\vert{}^2)}$
$\vert x\vert < (1+\vert x\vert^2)(1+\vert y\vert^2)$.
$\vert y\vert < (1+\vert y\vert^2)(1+\vert x\vert^2)$.
So $\frac{\vert{}y\vert{}}{(1+\vert{}x\vert{}^2)(1+\vert{}y\vert{}^2)} < 1$ and $\frac{\vert{}x\vert{}}{(1+\vert{}x\vert{}^2)(1+\vert{}y\vert{}^2)} < 1$
adding the inequalities, 
$\frac{\vert{}x\vert{}+\vert{}y\vert{}}{(1+\vert{}x\vert{}^2)(1+\vert{}y\vert{}^2)} < 1+1 = 2$
Thus, $f(x) = \frac{1}{1 + \vert{}x\vert{}^2}$ is Lipschitz continuous with Lipschitz constant of $2$.

**Problem 4.** 
Use the Fixed-point Theorem to prove that $f(x) = \frac{1}{24}x^3 - \frac{1}{4}x + \frac{\sqrt{2}}{6}$ has a unique fixed point in the interval $[0, 2]$.

Step 1: We need to show that $f([0,2]) \subset [0,2]$.
$0\le\frac{1}{24}x^3\le \frac{1}{3}$ with $0 \le x \le 2$.
$-\frac{1}{2}\le-\frac{1}{4}x\le 0$ with $0 \le x \le 2$.
So $f(x) \le \frac{1}{3}+0+\frac{\sqrt{ 2 }}{6} <2$.
To show that $f(x)\ge 0$, on $[0,2]$, we find the minimum value for $f(x)$ on the interval and show that it is greater than or equal to $0$.
$f'(x) = \frac{1}{8}x^2-\frac{1}{4}$. 
We find where the slope is zero:
$\frac{1}{8}x^2-\frac{1}{4} = 0 \implies x^2 = 2 \implies x = \pm \sqrt{ 2 }$.
$-\sqrt{ 2 } \notin [0,2]$. So we only consider $\sqrt{ 2 }$.
We find if the function is convex to determine if this point is a minimum or maximum:
$f''(\sqrt{2}) = \frac{1}{4}\sqrt{ 2 }\ge 0$. So $f(\sqrt{ 2 })$ is a minimum.
$f(\sqrt{ 2 }) = \frac{1}{24}\sqrt{ 2 }^3 - \frac{1}{4}\sqrt{ 2 } + \frac{\sqrt{2}}{6} = 0$.
So $f([0,2]) \ge 0$ and $f([0,2]) \subset [0,2]$

Step 2: We need to show that $f(x)$ is a contraction:
$f'(x) = \frac{1}{8}x^2-\frac{1}{4}$
$\vert{}f'(x)\vert{} = \vert{}\frac{1}{8}x^2-\frac{1}{4}\vert{} \le \vert{}\frac{1}{8}x^2\vert{} \le \frac{1}{2} < 1$.
Thus $f(x) = \frac{1}{24}x^3 - \frac{1}{4}x + \frac{\sqrt{2}}{6}$ is a contraction on $[0,2]$.

Because $f(x)$ maps into itself and is a contraction, the fixed point theorem applies. 
This means that $f(x) = \frac{1}{24}x^3 - \frac{1}{4}x + \frac{\sqrt{2}}{6}$ has a unique fixed point in the interval $[0, 2]$. 