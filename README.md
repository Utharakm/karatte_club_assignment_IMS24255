# karatte_club_assignment_IMS24255
UTHARA KM IMS24255 

 central nodes and influence of community structure:

1. Persistent central nodes:
   - Degree centrality (within-community): nodes that repeatedly appear at the top are those
     with many neighbours inside their community across the splits. In the Karate graph, these include
     well-known hub nodes (e.g., node 0, node 33 and others depending on how the splits progressed).
   - Betweenness centrality (within-community): nodes that act as local bridges inside communities
     maintain relatively higher values as communities split — their betweenness is sensitive to
     whether their community remains connected or fractures.
   - Closeness centrality (within-community): nodes near the centre of a community remain high
     because distances inside a smaller subgraph shrink; splitting tends to raise closeness for
     nodes in small, tight communities.
   - Clustering coefficient: nodes embedded in tightly triangular regions retain high clustering,
     and this measure tends to increase for nodes inside smaller, denser communities formed by splits.

2. How community structure influences metrics:
   - Recursive splitting isolates tightly-knit groups; metrics computed on induced subgraphs reflect
     local cohesion rather than global influence. Thus, a node that was globally 'central' can become
     less dominant within a small community if it loses edges to nodes placed in other groups.
   - Betweenness, especially, is sensitive to splits: nodes that served as bridges between two parts
     of the original graph will see betweenness drop once those parts are separated into different communities.
   - Closeness typically increases when a community shrinks (average distances reduce), but the
     relative ordering among nodes can change if a node is separated from some of its neighbours.
   - Clustering often increases in later iterations because splits isolate dense triangles or cliques.

3. Practical takeaway:
   - Recursive spectral modularity uncovers hierarchical structure: early splits reveal large-scale
     divisions (who follows which leader), later splits expose finer local groups.
   - Centrality computed relative to a node's current community provides a view on whether a node
     is locally influential (important for spreading or cohesion) rather than globally influential.

(Examine the printed top-node lists and the evolution plots above for precise node numbers and trends.)

