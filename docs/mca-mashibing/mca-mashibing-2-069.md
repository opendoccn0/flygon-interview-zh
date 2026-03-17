# 069：暴力递归与图算法基础

![](img/0a57afce80e313d69e5e1f2e2794622e_0.png)

![](img/0a57afce80e313d69e5e1f2e2794622e_2.png)

![](img/0a57afce80e313d69e5e1f2e2794622e_3.png)

## 概述
在本节课中，我们将学习图算法的核心概念与实现。课程内容涵盖图的基本数据结构、图的遍历（广度优先与深度优先）、拓扑排序以及最小生成树算法（Kruskal和Prim算法）。我们将使用一种易于理解和实现的图结构模板，并在此基础上讲解算法，以降低编码复杂度，帮助初学者掌握图算法的核心思想。

---

## 图的基本概念与数据结构

![](img/0a57afce80e313d69e5e1f2e2794622e_5.png)

![](img/0a57afce80e313d69e5e1f2e2794622e_6.png)

图由**点集**和**边集**构成。虽然存在有向图和无向图的概念，但无向图可以理解为两个点之间存在两条方向相反的有向边。边可以带有权重。

图的常见表达方法有**邻接表法**和**邻接矩阵法**。但在实际解题中，可能会遇到各种不同的输入格式。为了避免为每种格式重复编写算法，我们建议将输入统一转化为一种熟悉且易于操作的结构。

### 推荐图结构模板

以下是我们推荐使用的图结构，它直观地反映了图的本质，便于实现各种算法。

![](img/0a57afce80e313d69e5e1f2e2794622e_8.png)

#### 点结构 (Node)
```java
public class Node {
    public int value; // 点的编号或值
    public int in;    // 入度：有多少边指向该点
    public int out;   // 出度：从该点出发的边数
    public ArrayList<Node> nexts; // 从该点出发能到达的直接邻居
    public ArrayList<Edge> edges; // 从该点出发的边
}
```

#### 边结构 (Edge)
```java
public class Edge {
    public int weight; // 边的权重
    public Node from;  // 边的起点
    public Node to;    // 边的终点
}
```

#### 图结构 (Graph)
```java
public class Graph {
    public HashMap<Integer, Node> nodes; // 点集：key为点编号，value为点实例
    public HashSet<Edge> edges;          // 边集
}
```

### 结构转换器

当题目输入是其他格式（例如，一个 `N*3` 的矩阵，每行代表 `[权重, from节点, to节点]`）时，我们可以编写一个转换器，将其转化为我们的标准图结构。

以下是转换逻辑：
1.  遍历输入的每一条边数据。
2.  检查 `from` 和 `to` 节点是否已存在于图的点集中，若不存在则创建并加入。
3.  创建新的边实例，设置其权重、起点和终点。
4.  更新起点节点的 `out` 度、`nexts` 邻居列表和 `edges` 边列表。
5.  更新终点节点的 `in` 度。
6.  将新边加入图的边集。

通过这种方式，我们可以将任何输入格式统一到我们的模板上，后续算法只需基于此模板编写一次。

---

## 图的遍历

上一节我们介绍了图的基本数据结构，本节中我们来看看图的两种基本遍历方式：广度优先遍历和深度优先遍历。

### 广度优先遍历 (BFS)

广度优先遍历从某个起始点开始，逐层访问节点。它使用一个队列和一个集合（用于记录已访问节点，防止因环导致重复访问）。

**算法步骤：**
1.  将起始节点放入队列和已访问集合。
2.  当队列不为空时：
    a. 从队列中弹出一个节点 `cur` 并处理（例如打印）。
    b. 遍历 `cur` 的所有直接邻居 `next`：
        - 如果 `next` 未被访问过（不在集合中），则将其加入队列和已访问集合。

**核心代码逻辑：**
```java
public static void bfs(Node start) {
    if (start == null) return;
    Queue<Node> queue = new LinkedList<>();
    HashSet<Node> visited = new HashSet<>();
    queue.add(start);
    visited.add(start);
    while (!queue.isEmpty()) {
        Node cur = queue.poll();
        System.out.println(cur.value); // 处理当前节点
        for (Node next : cur.nexts) {
            if (!visited.contains(next)) {
                visited.add(next);
                queue.add(next);
            }
        }
    }
}
```

### 深度优先遍历 (DFS)

深度优先遍历沿着一条路径深入访问，直到尽头再回溯。它使用一个栈和一个集合。

**算法步骤：**
1.  将起始节点压入栈并加入已访问集合，同时处理该节点（例如打印）。
2.  当栈不为空时：
    a. 弹出栈顶节点 `cur`。
    b. 遍历 `cur` 的所有直接邻居 `next`：
        - 如果发现某个 `next` 未被访问过，则：
            i. 将 `cur` 重新压回栈。
            ii. 将 `next` 压入栈并加入已访问集合，同时处理 `next`。
            iii. `break` 本次循环（即选择这条支路深入下去）。

![](img/0a57afce80e313d69e5e1f2e2794622e_10.png)

**核心代码逻辑：**
```java
public static void dfs(Node start) {
    if (start == null) return;
    Stack<Node> stack = new Stack<>();
    HashSet<Node> visited = new HashSet<>();
    stack.push(start);
    visited.add(start);
    System.out.println(start.value); // 处理起始节点
    while (!stack.isEmpty()) {
        Node cur = stack.pop();
        for (Node next : cur.nexts) {
            if (!visited.contains(next)) {
                stack.push(cur); // 重新压回父节点
                stack.push(next);
                visited.add(next);
                System.out.println(next.value); // 处理新节点
                break; // 深入这条支路
            }
        }
    }
}
```

![](img/0a57afce80e313d69e5e1f2e2794622e_12.png)

![](img/0a57afce80e313d69e5e1f2e2794622e_14.png)

![](img/0a57afce80e313d69e5e1f2e2794622e_16.png)

---

## 拓扑排序

![](img/0a57afce80e313d69e5e1f2e2794622e_18.png)

拓扑排序针对的是**有向无环图**。它给出了一个线性序列，使得对于图中的每一条有向边 `(u, v)`，`u` 在序列中都出现在 `v` 之前。这常用于任务调度、编译顺序确定等场景。

**算法思路（基于入度）：**
1.  统计图中所有节点的入度。
2.  将所有入度为 0 的节点加入一个队列。
3.  当队列不为空时：
    a. 弹出队首节点 `cur`，将其加入结果序列。
    b. 对于 `cur` 的每一个直接邻居 `next`，将其入度减 1。
    c. 如果某个邻居的入度减为 0，则将其加入队列。
4.  如果结果序列包含所有节点，则排序成功；否则，说明图中存在环。

**核心代码逻辑：**
```java
public static List<Node> topoSort(Graph graph) {
    // key: 节点, value: 剩余的入度
    HashMap<Node, Integer> inMap = new HashMap<>();
    // 入度为0的节点才能进这个队列
    Queue<Node> zeroInQueue = new LinkedList<>();
    for (Node node : graph.nodes.values()) {
        inMap.put(node, node.in);
        if (node.in == 0) {
            zeroInQueue.add(node);
        }
    }
    List<Node> result = new ArrayList<>();
    while (!zeroInQueue.isEmpty()) {
        Node cur = zeroInQueue.poll();
        result.add(cur);
        for (Node next : cur.nexts) {
            inMap.put(next, inMap.get(next) - 1); // 消除当前节点的影响
            if (inMap.get(next) == 0) {
                zeroInQueue.add(next);
            }
        }
    }
    return result;
}
```

---

## 最小生成树算法

![](img/0a57afce80e313d69e5e1f2e2794622e_20.png)

最小生成树用于在连通的无向带权图中，找出一棵包含所有顶点且总边权最小的树。我们介绍两种经典算法：Kruskal算法和Prim算法。

### Kruskal算法

Kruskal算法的核心思想是**从小到大考察边，并利用并查集判断边的两个端点是否已连通**，避免形成环。

![](img/0a57afce80e313d69e5e1f2e2794622e_22.png)

**算法步骤：**
1.  将图中所有边按权重从小到大排序。
2.  初始化一个并查集，每个节点自成一个集合。
3.  依次考察排序后的每条边：
    - 如果这条边的两个端点不属于同一个集合（即不连通），则选中这条边，并将两个端点所在的集合合并。
    - 如果属于同一个集合，则跳过（选中会形成环）。
4.  当选中边数达到 `节点数-1` 时，算法结束。

![](img/0a57afce80e313d69e5e1f2e2794622e_24.png)

**核心依赖：并查集**
并查集支持两个高效操作：
-   `boolean isSameSet(Node a, Node b)`: 查询 `a` 和 `b` 是否属于同一集合。
-   `void union(Node a, Node b)`: 将 `a` 和 `b` 所在的集合合并。

### Prim算法

![](img/0a57afce80e313d69e5e1f2e2794622e_26.png)

![](img/0a57afce80e313d69e5e1f2e2794622e_28.png)

Prim算法从一个顶点开始，逐步“生长”出一棵最小生成树。

**算法步骤：**
1.  任选一个起始节点，将其解锁（加入已访问集合）。
2.  将这个节点连接的所有边加入一个**小根堆**（按权重排序）。
3.  当堆不为空且已访问节点未包含所有节点时：
    a. 弹出堆顶边（当前权重最小的边）。
    b. 检查这条边的 `to` 节点是否已被访问：
        - 如果未被访问，则选中这条边，并解锁 `to` 节点（加入已访问集合）。
        - 将 `to` 节点连接的所有**未被考虑过**的边加入小根堆。
    c. 如果已被访问，则跳过这条边。
4.  选中的边构成最小生成树。

![](img/0a57afce80e313d69e5e1f2e2794622e_30.png)

**注意**：对于无向图，每条边会被两个节点各加入堆一次，需要通过额外集合判断边是否已入堆，避免重复和低效，但这不影响最终结果的正确性。

![](img/0a57afce80e313d69e5e1f2e2794622e_32.png)

![](img/0a57afce80e313d69e5e1f2e2794622e_34.png)

---

## 总结

本节课我们一起学习了图算法的基础知识。我们从定义一种清晰、易于操作的图数据结构模板开始，讲解了如何将不同的输入格式转化为统一模板。在此基础上，我们深入探讨了图的广度优先遍历和深度优先遍历，这两种遍历是许多图算法的基础。接着，我们学习了针对有向无环图的拓扑排序算法。最后，我们介绍了两种求解最小生成树的经典算法：基于并查集的Kruskal算法和基于贪心思想的Prim算法。

![](img/0a57afce80e313d69e5e1f2e2794622e_36.png)

![](img/0a57afce80e313d69e5e1f2e2794622e_38.png)

掌握这些核心概念和算法，并配合统一的图结构模板，能够有效降低解决图相关问题的编码复杂度，为应对更复杂的图算法题目打下坚实基础。