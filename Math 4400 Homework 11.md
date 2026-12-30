Samuel Nankervis
December 11th, 2026
Math 4400, Homework 11
Dr. Han

Determine whether each of the following improper integrals converges or diverges.

1. $\int_1^\infty \frac{x}{1+x+2x^2}dx$.

First, we write $\int_1^\infty \frac{x}{1+x+2x^2}dx$ as a limit where $r>1$.
$\lim_{r \to \infty} \int_1^r \frac{x}{1+x+2x^2}dx \ge \lim_{r \to \infty} \int_1^r \frac{x}{2x+2x^2}dx$ because $r>1$.
$\lim_{r \to \infty} \int_1^r \frac{x}{2x+2x^2}dx = \lim_{r \to \infty} \int_1^r \frac{1}{2+2x}dx = \lim_{r \to \infty} \frac{1}{2}\ln(2+2x)\Big\vert{}_1^r = \lim_{r \to \infty}\frac{1}{2}\left( \ln\left( \frac{2+2r}{4} \right) \right)$.
Because $\lim_{r \to \infty}\frac{1}{2}\left( \ln\left( \frac{2+2r}{4} \right) \right)$ diverges, anything greater than it must also diverge.
Thus $\int_1^\infty \frac{x}{1+x+2x^2}dx$ diverges.

$$\lim_{r \to \infty} \int_1^r \frac{1}{x^2}dx = \lim_{r \to \infty} -x^{-1}\Big\vert{}_1^r$$

2. $\int_0^1 \frac{x+1}{x^2+x^{0.6}}dx$.
Because $0\le x \le 1$, $x^{0.6}\ge x^2$. So $x^2+x^{0.6} \ge 2x^{2}$.
So, $\int_0^1 \frac{x+1}{x^2+x^{0.6}}dx \le \int_0^1 \frac{x+1}{x^{0.6}}dx = \int_0^1 \frac{x+1}{(x)(x^{-0.4})}dx \le \int_0^1 \frac{x}{(x)(x^{-0.4})}dx = \int_0^1 x^{0.4}dx$.
$\int_0^1 x^{0.4}dx$ converges, so $\int_0^1 \frac{x+1}{x^2+x^{0.6}}dx$ also converges.


Determine whether the following series converge or diverge.

3. $\sum_{k=1}^\infty \frac{k}{2^k}$.

We can use the ratio test to solve this problem.
$r = \lim_{k \to \infty} \frac{a_{k+1}}{a_k} = \lim_{k \to \infty} \frac{\frac{(k+1)!}{2^{(k+1)}} }{\frac{k!}{2^k}} = \lim_{k \to \infty}\frac{(k+1)!}{2^{(k+1)}}\cdot\frac{2^k}{k!} = \lim_{k \to \infty} \frac{{k+1}}{2}$
$r>1$, so the series diverges.

4. $\sum_{k=1}^\infty (-1)^k \frac{k}{k^2 + 1}$.

This is an alternating series. Two conditions must pass for this to converge.
$a_1 \geq a_2 \geq \cdots \geq a_k \geq \cdots$
$\lim_{k \to \infty} a_k = 0$
Let $a_{k} = \frac{k}{k^2 + 1}$. 
We use L'hopital's rule to show that $\lim_{k \to \infty} a_k = 0$. 
$\lim_{ k \to \infty } \frac{k}{k^2 + 1} = \lim_{ k \to \infty } \frac{1}{k} = 0$.
Because $k + 1 > k$, we have $\frac{k}{k^2+1} > \frac{k+1}{(k+1)^2+1}$. Thus $a_k = \frac{k}{k^2+1} > \frac{k+1}{(k+1)^2+1} = a_{k+1}$.
Because both of these conditions are met, the alternating series converges.

5. $\sum_{k=1}^\infty (\frac{2k + 2}{9k + 4})^k$.

We use the root test to solve this problem.
let $a_{k} =(\frac{2k + 2}{9k + 4})^k$
$r = \lim_{k \to \infty} (a_k)^{\frac{1}{k}} = \lim_{k \to \infty} (\frac{2k + 2}{9k + 4})^{k\cdot{\frac{1}{k}}} = \lim_{k \to \infty}\frac{2k + 2}{9k + 4}$.
From here, we use L'hopital's rule.
$\lim_{k \to \infty}\frac{2k + 2}{9k + 4} = \lim_{k \to \infty}\frac{2}{9} = \frac{2}{9}<1$.
Because $r<1$, the series converges.

6. Let $f_n(x) = \sqrt{x^4 + \frac{1}{n}}$. Show that $f_n(x)$ converges uniformly to $f(x) = x^2$ on $\mathbb{R}$.

Analysis:
For any $\epsilon > 0$, we want to find an $N(\epsilon)$ such that if $n > N$, then $\vert{}f_n(x) - f(x)\vert{} < \epsilon$.
$\vert{}f_n(x) - x^2\vert{} = \vert{}\sqrt{x^4 + \frac{1}{n}}-x^2\vert{} = \vert{}\sqrt{x^4 + \frac{1}{n}}\vert{} -x^2 \le \vert{}\sqrt{x^4}+\sqrt{ \frac{1}{n} }-x^2\vert{} = \frac{1}{\sqrt{ n }}$. Let $\frac{1}{\sqrt{ n }} < \epsilon$. Then $n > \frac{1}{\epsilon^2}$. We choose $N = [\frac{1}{\epsilon^2}] + 1$.
Proof: For any $\epsilon > 0$, we choose $N = [\frac{1}{\epsilon^2}] + 1$. If $n > N$,
$\vert{}f_n(x) - x^2\vert{} = \vert{}\sqrt{x^4 + \frac{1}{n}}-x^2\vert{} \le \vert{}\sqrt{x^4}+\sqrt{ \frac{1}{n} }-x^2\vert{} = \frac{1}{\sqrt{ n }} < \frac{1}{\sqrt{ N }} < \frac{1}{\frac{1}{\epsilon}} = \epsilon$

Thus $f_n$ converges uniformly to $f(x) = x^2$ on $\mathbb{R}$.

7. Let $f_n(x) = \frac{x}{n}$. Show directly, by negating the definition of uniform convergence, that $f_n(x)$ does not converge uniformly to $f(x) = 0$ on $(-\infty, \infty)$.

I didn't have time to do 7-10, so they are left blank. 

8.  Let $f_n(x) = x^n$. Show that $f_n(x)$ converges uniformly to $f(x) = 0$ on $[0, 1 - \delta]$ for each $0 < \delta < 1$.

I didn't have time to do 7-10, so they are left blank. 

9.  Let $f_n(x) = (1 - 2x)^n$. Show directly, by negating the definition of uniform convergence, that $f_n(x)$ does not converge uniformly to $f(x)$ on $[0, \frac{1}{2}]$, where $f(x) = \begin{cases} 0, & 0 < x \le \frac{1}{2} \\ 1 & x = 0 \end{cases}$

I didn't have time to do 7-10, so they are left blank. 

10.  Let $f_n(x) = \cos(\frac{x}{n})$. Show directly, by negating the definition of uniform convergence, that $f_n(x)$ does not converge uniformly to $f(x) = 1$ on $(-\infty, \infty)$.

I didn't have time to do 7-10, so they are left blank.