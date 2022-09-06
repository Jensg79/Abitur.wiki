\begin{tikzpicture}
    \begin{axis}
[axis x line=center, axis y line=center,%
 x=1cm,y=1cm,
    xmin= -2.1, xmax = 7.1,
    ymin= -4.1, ymax=4.1,
        axis lines = middle, 
        ymajorgrids=true,
        xmajorgrids=true,
        xtick={-2,  ..., 7},
        ytick={-4, ..., 4},
        xlabel = $x$,
        ylabel=$y$]
        \addplot[color= black, samples = 300, domain= -0.9:6.5,line width=1.5pt]{((x^3-6*x^2+9*x) / (x^2 -2*x +1)};
        \addplot[color= red, dashed, samples = 300, domain= -0.1:7]{x - 4};
        \draw [ red,dashed,line width=1pt] (1,-4) -- (1,4);
        \draw (-3,-1.3)   node [above] {NS};
        \draw (3,0) -- ++(-2.5pt,-2.5pt) -- ++(5pt,5pt) ++(-5pt,0pt) -- ++(5pt,-5pt);
         \draw (3.3,0.2)   node [above] {TP};
        \draw (6,2.5)   node [above] {$f(x)$};
        \draw[red] (3,-2.2)   node [above] {$y = x-4$};
        \draw[red] (1.7,-1)   node [above] {$x=1$};
        
    \end{axis}
\end{tikzpicture}