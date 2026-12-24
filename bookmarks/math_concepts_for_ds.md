[[math-concepts-every-scientist-should.pdf#page=217&selection=347,0,388,6|logP(log( p_ 1 − p) | Data) = logP(p | Data)+ log(p(1 − p))]]
This should be proved by
$$\begin{align}
f_{Y(y)} = {\color{blue}\frac{\Delta g^{-1}(y)}{\Delta y}}  {\color{gray} f_X({\color{purple} g^{-1}(y)})}
\end{align}$$
where $y(x) = p$ which can be shown to have function $y(x) = \frac{1}{1 + \exp(-x)}$. I.e. sigmoid with derivative $\frac{dy}{dx} = y(1 - y) = pq$ 
[[math-concepts-every-scientist-should.pdf#page=224&selection=6,0,6,29|Here is a series of exercises]]
