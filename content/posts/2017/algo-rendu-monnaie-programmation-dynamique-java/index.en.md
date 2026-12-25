---
author: Antoine Rey
categories:
  - experience-report
thumbnail: logo/logo-java-duke.png
usePageBundles: true
date: "2017-07-01T08:07:45+00:00"
summary: |-
  In this post, I felt like sharing with you my Java implementation of the very famous
  [change-making problem](https://en.wikipedia.org/wiki/Change-making_problem), which is stated as follows:
  given a coin system, how can you give a certain amount of change optimally, that is, with the minimum number of coins and bills?
  For example, in the euro system, the most optimal way to give 6 euros in change is one €5 bill and one €1 coin,
  even though other combinations exist (e.g. 3 x €2 or 6 x €1).

  With a non-canonical coin system, using a [greedy algorithm](https://en.wikipedia.org/wiki/Greedy_algorithm) will not necessarily give an optimal result.
  You need to resort to the algorithmic method known as [dynamic programming](https://en.wikipedia.org/wiki/Dynamic_programming).

  ![Illustration of the change-making algorithm](/2017/07/algo-rendu-monnaie-programmation-dynamique-java/300px-Rendu_monnaie.svg_.png)
tags:
  - algorithme
  - java
title: Java implementation of the change-making algorithm using dynamic programming
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2017/07/change-making-problem-dynamic-programming-in-java/

---
![Illustration of the change-making algorithm:left](300px-Rendu_monnaie.svg_.png)
In this post, I felt like sharing with you my Java implementation of the very famous
[change-making problem](https://en.wikipedia.org/wiki/Change-making_problem), which is stated as follows:
given a coin system, how can you give a certain amount of change optimally, that is, with the minimum number of coins and bills?
For example, in the euro system, the most optimal way to give 6 euros in change is one €5 bill and one €1 coin,
even though other combinations exist (e.g. 3 x €2 or 6 x €1).

With a non-canonical coin system, using a [greedy algorithm](https://en.wikipedia.org/wiki/Greedy_algorithm) will not necessarily give an optimal result.
You need to resort to the algorithmic method known as [dynamic programming](https://en.wikipedia.org/wiki/Dynamic_programming).

Here is the **recursive Java implementation** of **change-making** using **dynamic programming**:

```java
package com.javaetmoi.algo;

import java.util.HashMap;
import java.util.Map;

/**
 * Solves the change-making problem using dynamic programming and recursion.
 */
public class AlgoRenduMonnaie {

    /**
     * Coin system (example for the euro: [1, 2, 5, 10, 20, 50, 100, 200, 500])
     */
    private long[] pieces;

    /**
     * Cache of intermediate results.
     * <p>
     * Format: Map<Amount, Map<CoinIndex, RenduMonnaie>>
     */
    private Map<Long, Map<Integer, RenduMonnaie>> resultatsIntermediaires = new HashMap<>();

    /**
     * Constructor
     *
     * @param pieces coin system used by the algorithm.
     */
    public AlgoRenduMonnaie(long[] pieces) {
        this.pieces = pieces;
    }

    /**
     * Main method running the change-making algorithm.
     * <p>
     * This method can be called several times.
     * It will reuse the results of previous calls.
     *
     * @param montant amount of change to give
     * @return optimal result, or <code>null</code> if the change cannot be made
     */
    public RenduMonnaie calculerRenduMonnaieOptimal(long montant) {
        initResultatsIntermediaires();
        return montant == 0 ? new RenduMonnaie() : calculeMonnaie(montant);
    }

    /**
     * Data structure returned by the algorithm and also used for intermediate computations.
     */
    public class RenduMonnaie {

        private final long montant;
        /**
         * For each coin of the coin system, holds the minimum number of coins to give for the given amount.
         */
        private final int[] nbPiecesARendre;

        /**
         * Constructor for an amount of 0.
         */
        RenduMonnaie() {
            this.montant = 0;
            this.nbPiecesARendre = new int[pieces.length];
        }

        RenduMonnaie(long montant, RenduMonnaie precedent, int indexPiece) {
            this.montant = montant;
            int length = precedent.nbPiecesARendre.length;
            nbPiecesARendre = new int[length];
            System.arraycopy(precedent.nbPiecesARendre, 0, nbPiecesARendre, 0, length);
            nbPiecesARendre[indexPiece]++;
        }

        public int[] getNbPiecesARendre() {
            return nbPiecesARendre;
        }

        public long getMontant() {
            return montant;
        }

        public int nbPieces() {
            int nbPieces = 0;
            for (int i = 0; i < pieces.length; i++) {
                nbPieces += nbPiecesARendre[i];
            }
            return nbPieces;
        }

        public String toString() {
            StringBuilder str = new StringBuilder();
            for (int i = 0; i < nbPiecesARendre.length; i++) {
                if (nbPiecesARendre[i] != 0) {
                    str.append(nbPiecesARendre[i]).append("x").append(pieces[i]).append("€ ");
                }
            }
            return str.toString();
        }
    }

    /**
     * Returns the index of the coin closest to an amount.
     */
    private Integer getIndexPieceMax(long montant) {
        Integer pieceMax = null;
        for (int i = 0; i < pieces.length; i++) {
            if (pieces[i] <= montant) {
                pieceMax = i;
            }
        }
        return pieceMax;
    }

    /**
     * Initializes the cache with the 1st result: giving change for an amount of zero means giving no coins.
     */
    private void initResultatsIntermediaires() {
        RenduMonnaie renduZero = new RenduMonnaie();
        Map<Integer, RenduMonnaie> zeroMap = new HashMap<>();
        for (int i = 0; i < pieces.length; i++) {
            zeroMap.put(i, renduZero);
        }
        resultatsIntermediaires.put(0L, zeroMap);
    }

    /**
     * Method called recursively.
     *
     * @param montant amount of change to give
     * @return optimal result, or <code>null</code> if the change cannot be made
     */
    private RenduMonnaie calculeMonnaie(long montant) {
        Integer indexPieceMax = getIndexPieceMax(montant);
        if (indexPieceMax == null) {
            return null;
        }
        resultatsIntermediaires.putIfAbsent(montant, new HashMap<>());
        RenduMonnaie meilleurRendu = null;
        int meilleurePiece = -1;
        for (int indexPiece = indexPieceMax; indexPiece >= 0; indexPiece--) {
            long nouveauMontant = montant - pieces[indexPiece];
            resultatsIntermediaires.putIfAbsent(nouveauMontant, new HashMap<>());
            RenduMonnaie renduOptimal = resultatsIntermediaires.get(nouveauMontant).get(indexPiece);
            if (!resultatsIntermediaires.get(nouveauMontant).containsKey(indexPiece)) {
                renduOptimal = calculeMonnaie(nouveauMontant);
                resultatsIntermediaires.get(nouveauMontant).put(indexPiece, renduOptimal);
            }
            if (renduOptimal != null) {
                if ((meilleurRendu == null) || (meilleurRendu.nbPieces() > renduOptimal.nbPieces())) {
                    meilleurRendu = renduOptimal;
                    meilleurePiece = indexPiece;
                }
            }
        }
        if (meilleurRendu != null) {
            meilleurRendu = new RenduMonnaie(montant, meilleurRendu, meilleurePiece);
            resultatsIntermediaires.get(montant).put(meilleurePiece, meilleurRendu);
        }
        return meilleurRendu;
    }
}
```

The associated JUnit unit test validates various test cases and documents how to use it:

```java
package com.javaetmoi.algo;

import org.junit.Test;

import static org.junit.Assert.*;

public class MonnaieTest {

    @Test
    public void monnaie_2_5_10_montant_1() {
        calculerMonnaie(new long[]{2, 5, 10}, 1L, null);
    }

    @Test
    public void monnaie_2_5_10_montant_5() {
        calculerMonnaie(new long[]{2, 5, 10}, 5L, 1);
    }

    @Test
    public void monnaie_2_5_10_montant_6() {
        calculerMonnaie(new long[]{2, 5, 10}, 6L, 3);
    }

    @Test
    public void monnaie_2_5_10_montant_10() {
        calculerMonnaie(new long[]{2, 5, 10}, 10L, 1);
    }

    @Test
    public void monnaie_2_5_10_montant_37() {
        calculerMonnaie(new long[]{2, 5, 10}, 37L, 5);
    }

    @Test
    public void monnaie_1_3_4_montant_6() {
        calculerMonnaie(new long[]{1, 3, 4}, 6L, 2);
    }

    @Test
    public void monnaie_1_2_5_10_20_50_100_200_500_montant_1989() {
        calculerMonnaie(new long[]{1, 2, 5, 10, 20, 50, 100, 200, 500}, 1989L, 11);
    }

    private void calculerMonnaie(long[] pieces, long montant, Integer nbPiecesAttendues) {
        AlgoRenduMonnaie algo = new AlgoRenduMonnaie(pieces);
        AlgoRenduMonnaie.RenduMonnaie rendu = algo.calculerRenduMonnaieOptimal(montant);

        if (nbPiecesAttendues == null) {
            assertNull(rendu);
            return;
        }
        assertNotNull(rendu);
        for (int i = 0; i < pieces.length; i++) {
            if (rendu.getNbPiecesARendre()[i] != 0) {
                System.out.println("Number of coins of " + pieces[i] + " €: " + rendu.getNbPiecesARendre()[i]);
            }
        }

        assertEquals(montant, rendu.getMontant());
        assertEquals(nbPiecesAttendues.intValue(), rendu.nbPieces());
    }

}
```

The higher the amount of change to give relative to the largest coin in the system, the more likely the recursion is to cause call stack overflows
(I invite you to try an amount of 100,000 with the coin system `{1, 2}`).
Switching to an iterative implementation would solve this problem.

To make the problem more complex, we could take into account the number of coins available in the cash register and adapt the change given accordingly.
Caching the intermediate results would then no longer be possible.

References:

- [Change-making problem](https://en.wikipedia.org/wiki/Change-making_problem), Wikipedia
- Rendu de monnaie, bases de programmation dynamique (Change-making, dynamic programming basics), Jill-Jênn Vie & Clémence
- [Answer key to the Algorithms & Programming exam (INF431)](http://www.enseignement.polytechnique.fr/informatique/INF431/X12-2013-2014/Annales/X11-2012-2013/cc2-corrige.pdf)
