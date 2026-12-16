# Can a linear number of points draw every planar graph?

## Original statement

Is there an absolute $C$ such that for every $n$ there is a universal set for order $n$ of size at most $Cn$?

## Source or original work

TOPP attributes the question to Mohar through János Pach. Gordon leaves the linear bound open.

## Definitions and assumptions

A universal set for order $n$ is a finite set in the real plane on which every simple planar graph on $n$ vertices admits an injective straight-line drawing. Edges meet only at common endpoints. No other vertex lies on an edge. The subset and labeling may depend on the graph.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Smallest Universal Set of Points for Planar Graphs

https://raw.githubusercontent.com/edemaine/topp/f351b28cdf824f3863ab526ae230303789cee27f/Problems/P.000045

File SHA-256: edc30dc36e83a6cfaa69260e249ca7a4b78769e4ff2eec25470df2d986c676bb

Problem 45, Statement, linear growth of the minimum

How many points must be placed in the plane to support planar drawing of
all planar graphs on $n$ vertices?  More precisely, call a set of points
\emph{universal} if every planar graph on $n$ vertices can be drawn with
straight-line edges and without crossings by placing the vertices on a subset
of the points.  What is the smallest universal set of points as a function
of~$n$?  In particular, is it $O(n)$?
