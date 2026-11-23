# BAM 3034 Clustering
---
title: Module9
author: Hitham Jleed
---
## Partitional Clustering

Partitional clustering aims to partition a dataset into a predefined number of clusters (usually denoted as \(k\)), where each data point belongs to exactly one cluster. These algorithms typically optimize an objective function (e.g., minimizing intra-cluster distance or variance).

### Key Characteristics
- Requires specifying the number of clusters \(k\) in advance.
- Produces a flat (non-hierarchical) partitioning.
- Generally faster and more scalable for large datasets compared to hierarchical methods.
- Often assumes clusters are roughly spherical and of similar size/variance.

### K-Means Clustering

**K-Means** is the most popular partitional clustering algorithm. It is a centroid-based method that tries to minimize the *inertia* (within-cluster sum-of-squares).

#### How K-Means Works (Lloyd’s Algorithm)

Given a dataset $(X) with (N)$ data points and a desired number of clusters \(K\):

1. **Initialization**: Choose $(K)$ initial centroids $(\mu_k)$ (often randomly or using the smarter `k-means++` method that spreads initial centroids far apart).
2. **Assignment**: Assign each data point to the nearest centroid:
   $[
   C_k = \{x_n : \|x_n - \mu_k\| \leq \|x_n - \mu_l\| \ \forall l\}
   ]$
3. **Update**: Recalculate each centroid as the mean of all points assigned to it:
   $[
   \mu_k = \frac{1}{|C_k|} \sum_{x_n \in C_k} x_n
   ]$
4. **Repeat** steps 2 and 3 until centroids no longer change significantly (convergence) or a maximum number of iterations is reached.

The objective being minimized is:

$[
\min \sum_{i=1}^{K} \sum_{x_n \in C_i} \| x_n - \mu_i \|^2
]$

#### Advantages of K-Means
- Simple to understand and implement.
- Fast and scales well to large datasets ($(O(n \cdot k \cdot I \cdot d)$), where $(I)$ is iterations and $(d)$ is dimensions).
- Works well when clusters are spherical and well-separated.
- Easy to interpret (centroids represent cluster centers).

#### Disadvantages of K-Means
- Must specify $(k)$ beforehand (often requires domain knowledge or methods like the elbow method).
- Sensitive to initial centroid placement (can converge to local optima).
- Assumes clusters of similar size and variance; struggles with non-spherical, overlapping, or varying-density clusters.
- Sensitive to outliers.
- Only finds a local optimum (not guaranteed global).

#### Common Improvements
- **k-means++**: Better initialization of centroids.
- Running the algorithm multiple times with different random seeds and selecting the best result.
- Mini-batch K-Means for even larger datasets.

---

## Hierarchical Clustering

Hierarchical clustering builds a hierarchy of clusters that can be visualized as a **dendrogram** (a tree diagram). It does **not** require specifying the number of clusters in advance—you can cut the dendrogram at a desired height to obtain any number of clusters.

There are two main strategies:

### 1. Agglomerative Hierarchical Clustering (Bottom-Up)

This is the more common approach.

#### How It Works
1. Start with each data point as its own singleton cluster (\(N\) clusters for \(N\) points).
2. Compute distances between all pairs of clusters.
3. Merge the two closest clusters into one.
4. Update the distance matrix.
5. Repeat until only one cluster remains (or a stopping criterion is met).

The result is a dendrogram showing the nested merging process.

#### Linkage Criteria (How to Measure Distance Between Clusters)
- **Single linkage**: Distance between the closest points of two clusters (can create long chains).
- **Complete linkage**: Distance between the farthest points.
- **Average linkage**: Average distance between all pairs of points.
- **Ward’s linkage**: Minimizes the increase in total within-cluster variance (very popular; similar spirit to K-Means).

#### Advantages
- No need to pre-specify the number of clusters.
- Produces a full hierarchy (useful for exploratory analysis and understanding data structure).
- Can capture clusters of arbitrary shapes (depending on linkage).
- Deterministic (given the same distance metric and linkage).

#### Disadvantages
- Computationally expensive: typically \(O(n^2)\) to \(O(n^3)\) time and \(O(n^2)\) memory.
- Not scalable to very large datasets.
- Sensitive to noise and outliers (especially with single linkage).
- Once a merge is made, it cannot be undone (greedy approach).
- Different linkage criteria can produce very different results.

### 2. Divisive Hierarchical Clustering (Top-Down)

#### How It Works
1. Start with all data points in a single cluster.
2. Recursively split the least cohesive cluster into two (or more) subclusters.
3. Continue until each point is in its own cluster or a stopping criterion is reached.

Splitting is usually done using a partitional method (e.g., K-Means with $(k=2)$) on the current cluster.

#### Advantages
- Can be more efficient than agglomerative methods in some cases when only a few large clusters are needed.
- Also produces a hierarchy.
- Sometimes better at discovering the global structure of the data.

#### Disadvantages
- Generally less commonly used than agglomerative methods.
- Splitting decisions are computationally expensive (need to decide which cluster to split and how).
- Still sensitive to the choice of splitting criterion.
- Can be harder to implement and interpret than agglomerative clustering.
- Not as widely available in standard libraries (e.g., scikit-learn primarily supports agglomerative).

---

## Comparison: Partitional (K-Means) vs. Hierarchical Clustering

| Aspect                      | Partitional (K-Means)                  | Hierarchical (Agglomerative / Divisive)      |
|----------------------------|----------------------------------------|---------------------------------------------|
| **Number of clusters**     | Must specify $(k)$ in advance         | Not required (can cut dendrogram later)    |
| **Output**                 | Flat partition                         | Nested hierarchy (dendrogram)              |
| **Scalability**            | Excellent (large datasets)             | Poor (quadratic/cubic complexity)          |
| **Cluster shapes**         | Prefers spherical, similar-sized       | More flexible (depends on linkage)         |
| **Interpretability**       | Centroids are easy to understand       | Dendrogram shows multi-level structure     |
| **Sensitivity to outliers**| High                                   | High (especially single linkage)           |
| **Determinism**            | Can vary with initialization           | Deterministic                              |
| **Best for**               | Large datasets, known \(k\)            | Small/medium data, exploratory analysis    |

---

## When to Use Which?

| Goal / Situation                          | Recommended Approach          |
|-------------------------------------------|-------------------------------|
| Large dataset, need fast results          | K-Means                       |
| Want to explore data structure at multiple levels | Hierarchical (Agglomerative) |
| Number of clusters is known               | K-Means                       |
| Number of clusters is unknown             | Hierarchical                  |
| Need a dendrogram / taxonomy              | Hierarchical                  |
| Clusters are roughly spherical            | K-Means or Ward’s hierarchical|
| Very large data + hierarchy desired       | Hybrid (K-Means pre-clustering + hierarchical on centroids) |

---


## References

- Sarkar, D. (2019). *Text Analytics with Python* (2nd ed.). Apress. Chapter 7: Text Similarity and Clustering.

