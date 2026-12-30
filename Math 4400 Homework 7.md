Samuel Nankervis
November 6th, 2026
Math 4400, Homework 7
Dr. Han

Page 118 problem 1:
Determine if the following limits exist:
a) $\displaystyle \lim_{x \to 0} \frac{\log(x + 1)}{\sin x}$  
We know from L'Hôpital's rule that if $\lim_{ x \to c }\frac{f'(x)}{g'(x)}$ exists, then $\lim_{ x \to c }\frac{f(x)}{g(x)}$ exists. We apply This rule to $\displaystyle \lim_{x \to 0} \frac{\log(x + 1)}{\sin x}$. Let $f(x) = \log(x+1)$ and let $g(x) = \sin(x)$. $f'(x) = \frac{1}{\ln(10)(x+1)}$. $g'(x) = \cos(x)$. $\displaystyle \lim_{x \to 0} \frac{\frac{1}{\ln(10)(x+1)}}{\cos x} =\frac{1}{\ln(10)}$ . So $\displaystyle \lim_{x \to 0} \frac{\log(x + 1)}{\sin x}$ exists.

b) $\displaystyle \lim_{x \to 0} \frac{\tan x - x}{x^3}$ 
Again, we apply L'Hôpital's rule. Let $f(x) = \tan(x)-x$. Let $g(x) = x^3$. $f'(x) = \sec(x)^2-1$. $g'(x) = 3x^2$. We are still in $\frac{0}{0}$ form, so we continue to apply L'Hôpital's rule. $f''(x) = 2\sec(x)\sec(x)\tan(x)$. $g''(x) = 6x$. Again, we are still in $\frac{0}{0}$ form, so we continue to apply L'Hôpital's rule. $f'''(x) = \frac{2+4\sin(x)^2}{\cos(x)^4}$. $g'''(x) =6$. We now see that $\displaystyle \lim_{x \to 0} \frac{\frac{2+4\sin(x)^2}{\cos(x)^4}}{6} =\frac{1}{3}$. and therefore $\displaystyle \lim_{x \to 0} \frac{\tan x - x}{x^3}$ exists.

c) $\displaystyle \lim_{x \uparrow \pi/2} (\pi/2 - x) \tan x$ 
We have a $0\times\infty$ form in our limit, so we must transform the limit into a quotient and use L'Hôpital's rule. $(\pi/2 - x) \tan x = \frac{(\pi/2 - x)\sin(x)}{\cos(x)}$. Now we are in $\frac{0}{0}$ form. Let $f(x) = (\frac{\pi}{2}-x)\sin(x)$. Let $g(x) = \cos(x)$. $f'(x) = -\sin(x)+\left( \frac{\pi}{2}-x\right)\cos(x)$. $g'(x) = -\sin(x)$. 
$\lim_{ x \to \left( \frac{\pi}{2} \right)^- } \frac{-\sin(x)+\left( \frac{\pi}{2}-x\right)\cos(x)}{-\sin(x)} =\frac{-1}{-1}=1$. So $\lim_{x \to (\pi/2)^-}(\pi/2 - x) \tan x$ exists.

Page 118 problem 3:
3.$\space$In this exercise, we consider an example that shows that the converse to Theorem 4.10 (l'Hôpital's rule) does not hold.
Let $f(x) = x^2 \sin(1/x)$ for $x \neq 0$ and let $g(x) = \sin x$. 
Show that $\lim_{x \to 0} f(x) = 0$, that $\lim_{x \to 0} g(x) = 0$, and that $\lim_{x \to 0} (f/g)(x)$ exists. 
Then show that $\lim_{x \to 0} f'(x)/g'(x)$ does not exist.

First we consider $\lim_{x \to 0} x^2\sin(1/x)$. $\sin\left( \frac{1}{x} \right)$ is between $-1,1$ for all $x$.
So $\lim_{x \to 0} x^2\sin(1/x) = 0\times \sin\left( \frac{1}{x} \right) = 0$.
Consider $\lim_{ x \to 0 } g(x)$.  $\lim_{ x \to 0 } \sin x = 0$.
Next, we consider $\lim_{x \to 0} (f(x)/g(x)) = \lim_{ x \to 0 } \frac{x^2\sin\left( \frac{1}{x} \right)}{\sin(x)}$.
$\frac{x^2\sin\left( \frac{1}{x} \right)}{\sin(x)} = \frac{x}{\sin(x)}\times x\sin\left( \frac{1}{x} \right)$. We know that $\lim_{x \to 0} \frac{x}{\sin(x)} = 1$ using L'Hôpital's rule. We now consider $\lim_{x \to 0} x\sin\left( \frac{1}{x} \right)$.  $\sin\left( \frac{1}{x} \right)$ is between $-1,1$ for all $x$.
So $\lim_{x \to 0} x\sin\left( \frac{1}{x} \right) = 0$.
Thus $\lim_{ x \to 0 } \frac{x^2\sin\left( \frac{1}{x} \right)}{\sin(x)} = \lim_{ x \to 0 } \frac{x}{\sin(x)}\times \lim_{ x \to 0 } x\sin\left( \frac{1}{x} \right) = 1\times 0 =0$.
Therefore $\lim_{x \to 0} (f/g)(x)$ exists. 
Finally, we show that $\lim_{x \to 0} f'(x)/g'(x)$ does not exist. 
$f'(x) = 2x\sin\left( \frac{1}{x} \right)+x^2\cos\left( \frac{1}{x} \right)\left( -\frac{1}{x^2} \right) = 2x\sin\left( \frac{1}{x} \right)-\cos\left( \frac{1}{x} \right)$
$g'(x) = \cos(x)$.
$\lim_{x \to 0} f'(x)/g'(x) = \lim_{x \to 0} \frac{2x\sin\left( \frac{1}{x} \right)-\cos\left( \frac{1}{x} \right)}{\cos(x)}$. The limit is undefined because $\lim_{ x \to 0 } -\cos\left( \frac{1}{x} \right)$ is undefined as $\cos\left( \frac{1}{0} \right)$ could be anywhere between $(-1,1)$.

Page 118 problem 8:

8.$\space$Let $f$ be twice differentiable on an open interval $I$. 
Suppose that there are three distinct points $x_1, x_2, x_3 \in I$ with $f(x_1) = f(x_2) = f(x_3) = 0$. 
Show that there is a point $z \in I$ such that $f''(z) = 0$.

Because $f$ is twice differentiable on the open interval $I$, we know that $f$ is continuous on $I$ and that $f'$ is continuous on $I$.
Consider the closed bounded intervals $[x_{1},x_{2}],[x_{2},x_{3}]\in I$.
Both $[x_{1},x_{2}]$ and $[x_{2},x_{3}]$ meet the conditions for Rolle's Theorem. 
By Rolle's Theorem, there exists two numbers, $\theta_{1} \in [x_{1},x_{2}], \theta_{2} \in [x_{2},x_{3}]$, such that $f'(\theta_{1}) = 0$ and $f'(\theta_{2}) = 0$. 
Because $\theta_{1} \in [x_{1},x_{2}], \theta_{2} \in [x_{2},x_{3}]$, $\theta_{1}<\theta_{2}$, and therefore $\theta_{1}\ne\theta_{2}$.
In the closed bounded interval $[\theta_{1},\theta_{2}]$, $f'$ is continuous and differentiable. 
This means that all the conditions for Rolle's Theorem apply to $f'$ too.
Applying Rolle's Theorem, there exists some number $z \in [\theta_{1},\theta_{2}]$ such that $f''(z) =0$.

**Problem 1.** $\lim_{x \to 0^+} (1 + \sin 4x)^{\cot x}$.

Consider $\ln((1 + \sin 4x)^{\cot x}) = \ln(1+\sin(4x))\cot(x) = \frac{\ln(1+\sin(4x))}{\tan(x)}$. 
$\lim_{x \to 0^+} \frac{\ln(1+\sin(4x))}{\tan(x)}$ is in $\frac{0}{0}$ form, so we can apply L'Hôpital's rule. 
$f'(x) = \frac{4\cos(4x)}{1+\sin(4x)}$
$g'(x) = \sec(x)^2$
$\lim_{x \to 0^+} \frac{\frac{4\cos(4x)}{1+\sin(4x)}}{\sec(x)^2} =\frac{\frac{4}{1}}{1} = 4$. 
Because $\lim_{ x \to 0^+ } \ln((1 + \sin 4x)^{\cot x}) = 4$, $\lim_{ x \to 0^+ } (1 + \sin 4x)^{\cot x} = e^4$.


**Problem 2.** In economics, $C(x)$ is the cost of producing $x$ units of the product. We assume that $C(x) \in C^1([0, \infty))$, that $C(x) > 0$ and the fixed cost $C(0) > 0$. The marginal cost $MC(x) = C'(x)$. The average cost is $AC(x) = C(x)/x$, defined for $x > 0$. The revenue function is $R(x)$, and the profit function is $\pi(x) = R(x) - C(x)$.
Suppose that $C(x) = 2500 + 60x + 0.01x^2$, $R(x) = 160x$.
1.$\space$Find at which point the average cost is minimized.

As defined earlier, $AC(x) = C(x)/x = \frac{2500}{x}+60+0.01x$. To find the minimum of this function, we find where its slope is zero. $AC'(x) = -\frac{2500}{x^2}+0.01$.
$-\frac{2500}{x^2}+0.01 = 0 \implies 0.01 =\frac{2500}{x^2} \implies x^2 =250000 \implies x=500$.
$AC(500) = 70$. We also need to test $AC''(500)$ to determine if it is a maximum or minimum.
$AC''(500) = \frac{5000}{500^3}$ which is positive, so $x=500$ is a minimum.
At $500$ units produced, the average cost is minimized at $\$70$.

2.$\space$Find at which point the profit is maximized.

As defined earlier, $\pi(x) = R(x) - C(x) = 160x -(2500+60x+0.01x^2) = -2500 +100x -0.01x^2$. Again we find where this function's slope is $0$. $\pi'(x) = 100 - 0.02x$.
$100 - 0.02x = 0 \implies 100 = 0.02x \implies x=5000$.
$\pi(5000) =247500$
We also need to test $\pi''(5000)$ to determine if it is a maximum or minimum.
$\pi''(5000) = -0.02$, which is negative. So 5000 is a maximum.
Our profit is maximized when producing $5000$ units, yielding a profit of $\$247500$.