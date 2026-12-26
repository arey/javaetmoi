---
author: Antoine Rey
categories:
  - experience-report
thumbnail: logo/logo-java-duke.png
usePageBundles: true
date: "2017-09-16T10:28:59+00:00"
summary: |-
  Part of the family of [graph theory algorithms](https://en.wikipedia.org/wiki/Category:Graph_algorithms "Category:Graph algorithms"),
  [Kruskal's algorithm](https://en.wikipedia.org/wiki/Kruskal%27s_algorithm) finds a minimum spanning tree.

  A practical application of Kruskal's algorithm is connecting all the computers of a local network with an optimal length of optical fiber.

  In this post, you will find a Java implementation of this algorithm.
  It helped me solve the [Fibre Optique (optical fiber) problem given in the final of the Meilleur Dev de France 2017 contest](https://www.masterdevfrance.com/)
  (Best Developer in France).

  [![Minimum spanning tree](/2017/09/algo-java-kruskal-recherche-arbre-couvrant-poids-minium/300px-Minimum_spanning_tree.svg_.png)](/2017/09/algo-java-kruskal-recherche-arbre-couvrant-poids-minium/300px-Minimum_spanning_tree.svg_.png)
tags:
  - algorithme
  - java
title: Java implementation of Kruskal's algorithm
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2017/09/kruskal-algorithm-in-java-minimum-spanning-tree/

---
[![Minimum spanning tree:left](300px-Minimum_spanning_tree.svg_.png)](/2017/09/algo-java-kruskal-recherche-arbre-couvrant-poids-minium/300px-Minimum_spanning_tree.svg_.png)

Part of the family of [graph theory algorithms](https://en.wikipedia.org/wiki/Category:Graph_algorithms "Category:Graph algorithms"),
[Kruskal's algorithm](https://en.wikipedia.org/wiki/Kruskal%27s_algorithm) finds a minimum spanning tree.

A practical application of Kruskal's algorithm is connecting all the computers of a local network with an optimal length of optical fiber.

In this post, you will find a Java implementation of this algorithm.
It helped me solve the [Fibre Optique (optical fiber) problem given in the final of the Meilleur Dev de France 2017 contest](https://www.masterdevfrance.com/)
(Best Developer in France).

```java
import java.io.FileNotFoundException;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class KruskalAlgo {

    /**
     * Determines the minimum spanning tree (MST) of a connected, undirected, weighted graph.
     * <p>
     * Uses Kruskal's algorithm
     * @see https://fr.wikipedia.org/wiki/Algorithme_de_Kruskal
     *
     * @param vertices graph made up of a set of points in a 2-dimensional plane.
     * @return edges of the minimum spanning tree of this graph.
     */
    static List<Edge> compute(List<Vertex> vertices) {

        // At first, each vertex forms its own network
        for (int i = 0; i < vertices.size(); i++) {
            vertices.get(i).clusterId = i;
        }

        // Computes the edges and their weights
        List<Edge> allEdges = new ArrayList<>();
        for (int i = 0; i < vertices.size(); i++) {
            for (int j = i + 1; j < vertices.size(); j++) {
                allEdges.add(new Edge(vertices.get(i), vertices.get(j)));
            }
        }

        // Sorts by ascending weight
        allEdges.sort(Comparator.comparingDouble(Edge::getWeight));

        // Applies Kruskal's algorithm
        List<Edge> graph = new ArrayList<>();
        int i = 0;
        while (graph.size() < vertices.size() - 1) {
            Edge edge = allEdges.get(i++);
            int id1 = edge.u.clusterId;
            int id2 = edge.v.clusterId;
            // The edge is added to the graph if its 2 vertices do not belong to the same network
            if (id1 != id2) {
                graph.add(edge);
                // Merges the vertices of the 2 networks that have just been connected
                for (Vertex v : vertices)
                    if (v.clusterId == id2) {
                        v.clusterId = id1;
                    }
            }
        }

        return graph;
    }

    static class Vertex {

        private final int x;

        private final int y;

        private int clusterId;

        Vertex(int x, int y) {
            this.x = x;
            this.y = y;
        }
    }

    static class Edge {

        private final Vertex u;

        private final Vertex v;

        private final double weight;

        Edge(Vertex v1, Vertex v2) {
            this.u = v1;
            this.v = v2;
            this.weight = Math.hypot(Math.abs(v1.x - v2.x), Math.abs(v1.y - v2.y));
        }

        double getWeight() {
            return weight;
        }
    }

    public static void main(String args[]) throws FileNotFoundException {
        List<Vertex> vertices = new ArrayList<>();
        vertices.add(new Vertex(0, 2));
        vertices.add(new Vertex(0, 0));
        vertices.add(new Vertex(1, 1));
        vertices.add(new Vertex(2, 1));
        vertices.add(new Vertex(3, 2));
        vertices.add(new Vertex(4, 2));
        vertices.add(new Vertex(3, 0));

        List<Edge> graph = KruskalAlgo.compute(vertices);

        System.out.println(graph.stream().mapToDouble(Edge::getWeight).sum()); // 7.656854249492381
    }
}
```
