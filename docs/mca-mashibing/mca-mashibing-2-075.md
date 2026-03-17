# 075：二叉树的基本算法

![](img/43b93ba00919aa5b547ab719a01db328_0.png)

![](img/43b93ba00919aa5b547ab719a01db328_2.png)

![](img/43b93ba00919aa5b547ab719a01db328_4.png)

![](img/43b93ba00919aa5b547ab719a01db328_6.png)

![](img/43b93ba00919aa5b547ab719a01db328_8.png)

![](img/43b93ba00919aa5b547ab719a01db328_10.png)

![](img/43b93ba00919aa5b547ab719a01db328_12.png)

## 概述
在本节课中，我们将要学习二叉树的基本概念、三种深度优先遍历（先序、中序、后序）的递归与非递归实现、二叉树的层序遍历、求二叉树的最大宽度，以及二叉树的序列化与反序列化方法。这些内容是理解和解决二叉树相关问题的基石。

![](img/43b93ba00919aa5b547ab719a01db328_14.png)

## 章节 1：二叉树与递归序

### 二叉树结构
二叉树是一种树形数据结构，其中每个节点最多有两个子节点，通常称为左子节点和右子节点。节点结构通常包含一个值（value）和两个指针（left, right），分别指向其左子节点和右子节点。二叉树不能形成环，即子节点不能指向其祖先节点。

![](img/43b93ba00919aa5b547ab719a01db328_16.png)

**节点结构代码示例：**
```java
class Node {
    int value;
    Node left;
    Node right;
}
```

![](img/43b93ba00919aa5b547ab719a01db328_18.png)

![](img/43b93ba00919aa5b547ab719a01db328_20.png)

![](img/43b93ba00919aa5b547ab719a01db328_22.png)

### 递归序：理解遍历的本质
递归序是理解二叉树遍历的核心。当我们使用一个递归函数遍历二叉树时，每个节点都会被访问三次：
1.  第一次进入该节点时。
2.  从左子树递归返回后，第二次到达该节点时。
3.  从右子树递归返回后，第三次到达该节点时。

**递归序示例代码：**
```java
void f(Node head) {
    if (head == null) {
        return;
    }
    // 第一次到达 head
    f(head.left); // 进入左子树
    // 第二次到达 head
    f(head.right); // 进入右子树
    // 第三次到达 head
}
```

![](img/43b93ba00919aa5b547ab719a01db328_24.png)

![](img/43b93ba00919aa5b547ab719a01db328_26.png)

![](img/43b93ba00919aa5b547ab719a01db328_28.png)

基于递归序，我们只需在不同的时机执行打印操作，即可得到不同的遍历序列：
*   **先序遍历**：在第一次到达节点时打印。
*   **中序遍历**：在第二次到达节点时打印。
*   **后序遍历**：在第三次到达节点时打印。

![](img/43b93ba00919aa5b547ab719a01db328_30.png)

![](img/43b93ba00919aa5b547ab719a01db328_32.png)

这种“一个节点访问三次”的特性，为后续在树上进行动态规划（树形DP）提供了基础，因为它允许我们在处理一个节点时，收集其左右子树的信息并进行整合。

![](img/43b93ba00919aa5b547ab719a01db328_34.png)

![](img/43b93ba00919aa5b547ab719a01db328_36.png)

![](img/43b93ba00919aa5b547ab719a01db328_38.png)

## 章节 2：二叉树的深度优先遍历

![](img/43b93ba00919aa5b547ab719a01db328_40.png)

![](img/43b93ba00919aa5b547ab719a01db328_42.png)

![](img/43b93ba00919aa5b547ab719a01db328_44.png)

上一节我们介绍了递归序，本节中我们来看看如何基于递归序实现三种深度优先遍历，以及如何用非递归（迭代）的方式实现它们。

![](img/43b93ba00919aa5b547ab719a01db328_46.png)

![](img/43b93ba00919aa5b547ab719a01db328_48.png)

![](img/43b93ba00919aa5b547ab719a01db328_50.png)

![](img/43b93ba00919aa5b547ab719a01db328_52.png)

### 递归实现
递归实现非常直观，只需调整打印语句在递归调用中的位置。

![](img/43b93ba00919aa5b547ab719a01db328_54.png)

![](img/43b93ba00919aa5b547ab719a01db328_56.png)

![](img/43b93ba00919aa5b547ab719a01db328_58.png)

![](img/43b93ba00919aa5b547ab719a01db328_60.png)

![](img/43b93ba00919aa5b547ab719a01db328_62.png)

**先序遍历（中-左-右）：**
```java
void preOrder(Node head) {
    if (head == null) return;
    System.out.print(head.value + " "); // 第一次到达时打印
    preOrder(head.left);
    preOrder(head.right);
}
```

![](img/43b93ba00919aa5b547ab719a01db328_64.png)

**中序遍历（左-中-右）：**
```java
void inOrder(Node head) {
    if (head == null) return;
    inOrder(head.left);
    System.out.print(head.value + " "); // 第二次到达时打印
    inOrder(head.right);
}
```

![](img/43b93ba00919aa5b547ab719a01db328_66.png)

![](img/43b93ba00919aa5b547ab719a01db328_68.png)

**后序遍历（左-右-中）：**
```java
void postOrder(Node head) {
    if (head == null) return;
    postOrder(head.left);
    postOrder(head.right);
    System.out.print(head.value + " "); // 第三次到达时打印
}
```

![](img/43b93ba00919aa5b547ab719a01db328_70.png)

![](img/43b93ba00919aa5b547ab719a01db328_72.png)

![](img/43b93ba00919aa5b547ab719a01db328_74.png)

![](img/43b93ba00919aa5b547ab719a01db328_76.png)

### 非递归实现
任何递归函数都可以用栈来改为迭代实现。以下是三种遍历的非递归实现方法。

![](img/43b93ba00919aa5b547ab719a01db328_78.png)

![](img/43b93ba00919aa5b547ab719a01db328_80.png)

![](img/43b93ba00919aa5b547ab719a01db328_82.png)

![](img/43b93ba00919aa5b547ab719a01db328_84.png)

![](img/43b93ba00919aa5b547ab719a01db328_86.png)

![](img/43b93ba00919aa5b547ab719a01db328_88.png)

![](img/43b93ba00919aa5b547ab719a01db328_90.png)

#### 先序遍历的非递归实现
流程如下：
1.  将头节点压入栈。
2.  循环执行以下步骤，直到栈为空：
    *   弹出栈顶节点并打印。
    *   如果该节点有右子节点，将其压入栈。
    *   如果该节点有左子节点，将其压入栈。
（注意：先右后左的压栈顺序保证了出栈时是左先于右）

![](img/43b93ba00919aa5b547ab719a01db328_92.png)

![](img/43b93ba00919aa5b547ab719a01db328_94.png)

![](img/43b93ba00919aa5b547ab719a01db328_96.png)

![](img/43b93ba00919aa5b547ab719a01db328_98.png)

![](img/43b93ba00919aa5b547ab719a01db328_100.png)

![](img/43b93ba00919aa5b547ab719a01db328_102.png)

![](img/43b93ba00919aa5b547ab719a01db328_104.png)

**代码示例：**
```java
void preOrderUnRecur(Node head) {
    if (head != null) {
        Stack<Node> stack = new Stack<>();
        stack.push(head);
        while (!stack.isEmpty()) {
            head = stack.pop();
            System.out.print(head.value + " ");
            if (head.right != null) stack.push(head.right);
            if (head.left != null) stack.push(head.left);
        }
    }
}
```

![](img/43b93ba00919aa5b547ab719a01db328_106.png)

![](img/43b93ba00919aa5b547ab719a01db328_108.png)

![](img/43b93ba00919aa5b547ab719a01db328_110.png)

![](img/43b93ba00919aa5b547ab719a01db328_112.png)

![](img/43b93ba00919aa5b547ab719a01db328_114.png)

![](img/43b93ba00919aa5b547ab719a01db328_116.png)

![](img/43b93ba00919aa5b547ab719a01db328_118.png)

![](img/43b93ba00919aa5b547ab719a01db328_120.png)

![](img/43b93ba00919aa5b547ab719a01db328_122.png)

![](img/43b93ba00919aa5b547ab719a01db328_124.png)

#### 后序遍历的非递归实现（双栈法）
后序遍历是“左-右-中”。我们可以利用先序遍历“中-右-左”的顺序，再将其逆序，即可得到“左-右-中”。
1.  准备两个栈：`s1`（处理栈）和`s2`（收集栈）。
2.  将头节点压入`s1`。
3.  循环执行以下步骤，直到`s1`为空：
    *   从`s1`弹出节点，压入`s2`。
    *   将该节点的左子节点压入`s1`（如果存在）。
    *   将该节点的右子节点压入`s1`（如果存在）。
4.  依次弹出`s2`中的节点并打印，即为后序遍历结果。

![](img/43b93ba00919aa5b547ab719a01db328_126.png)

![](img/43b93ba00919aa5b547ab719a01db328_128.png)

![](img/43b93ba00919aa5b547ab719a01db328_130.png)

![](img/43b93ba00919aa5b547ab719a01db328_132.png)

![](img/43b93ba00919aa5b547ab719a01db328_134.png)

![](img/43b93ba00919aa5b547ab719a01db328_136.png)

![](img/43b93ba00919aa5b547ab719a01db328_138.png)

![](img/43b93ba00919aa5b547ab719a01db328_139.png)

![](img/43b93ba00919aa5b547ab719a01db328_141.png)

![](img/43b93ba00919aa5b547ab719a01db328_143.png)

**代码示例：**
```java
void postOrderUnRecur1(Node head) {
    if (head != null) {
        Stack<Node> s1 = new Stack<>();
        Stack<Node> s2 = new Stack<>();
        s1.push(head);
        while (!s1.isEmpty()) {
            head = s1.pop();
            s2.push(head); // 收集到s2
            if (head.left != null) s1.push(head.left);
            if (head.right != null) s1.push(head.right);
        }
        while (!s2.isEmpty()) {
            System.out.print(s2.pop().value + " ");
        }
    }
}
```

![](img/43b93ba00919aa5b547ab719a01db328_145.png)

![](img/43b93ba00919aa5b547ab719a01db328_147.png)

![](img/43b93ba00919aa5b547ab719a01db328_149.png)

![](img/43b93ba00919aa5b547ab719a01db328_151.png)

#### 中序遍历的非递归实现
中序遍历的非递归实现稍复杂，其核心思想是“将整棵树的左边界依次压栈”。
1.  准备一个栈。令`cur`指针指向头节点。
2.  循环执行以下步骤，直到栈为空且`cur`为空：
    *   如果`cur`不为空，将`cur`压栈，然后`cur`指向其左子节点（`cur = cur.left`）。此步骤将整条左边界压入栈中。
    *   如果`cur`为空，从栈中弹出一个节点并打印，然后令`cur`指向该节点的右子节点（`cur = node.right`），并继续循环。

![](img/43b93ba00919aa5b547ab719a01db328_153.png)

![](img/43b93ba00919aa5b547ab719a01db328_155.png)

![](img/43b93ba00919aa5b547ab719a01db328_157.png)

![](img/43b93ba00919aa5b547ab719a01db328_159.png)

**代码示例：**
```java
void inOrderUnRecur(Node head) {
    if (head != null) {
        Stack<Node> stack = new Stack<>();
        while (!stack.isEmpty() || head != null) {
            if (head != null) {
                stack.push(head);
                head = head.left; // 左边界入栈
            } else {
                head = stack.pop();
                System.out.print(head.value + " ");
                head = head.right; // 处理右子树
            }
        }
    }
}
```

![](img/43b93ba00919aa5b547ab719a01db328_161.png)

![](img/43b93ba00919aa5b547ab719a01db328_163.png)

![](img/43b93ba00919aa5b547ab719a01db328_165.png)

![](img/43b93ba00919aa5b547ab719a01db328_167.png)

![](img/43b93ba00919aa5b547ab719a01db328_169.png)

![](img/43b93ba00919aa5b547ab719a01db328_171.png)

#### 后序遍历的非递归实现（单栈法 - 进阶）
此方法仅使用一个栈和两个指针（`h`和`c`），通过记录上一次打印的节点来判断当前节点的子树处理状态，逻辑较为巧妙。
*   `c`：指向当前栈顶节点。
*   `h`：指向上一次打印的节点。
核心逻辑分支：
1.  如果`c`的左子节点不为空，且`h`不是`c`的左子节点也不是`c`的右子节点，说明左子树未处理，将左子节点压栈。
2.  否则，如果`c`的右子节点不为空，且`h`不是`c`的右子节点，说明右子树未处理，将右子节点压栈。
3.  否则，说明左右子树均已处理完毕，弹出并打印`c`节点，并更新`h`为`c`。

![](img/43b93ba00919aa5b547ab719a01db328_173.png)

![](img/43b93ba00919aa5b547ab719a01db328_175.png)

![](img/43b93ba00919aa5b547ab719a01db328_177.png)

![](img/43b93ba00919aa5b547ab719a01db328_179.png)

此方法通过`h`跟踪打印历史，精妙地控制了处理顺序。

![](img/43b93ba00919aa5b547ab719a01db328_181.png)

![](img/43b93ba00919aa5b547ab719a01db328_183.png)

![](img/43b93ba00919aa5b547ab719a01db328_185.png)

![](img/43b93ba00919aa5b547ab719a01db328_187.png)

![](img/43b93ba00919aa5b547ab719a01db328_189.png)

## 章节 3：二叉树的层序遍历与最大宽度

![](img/43b93ba00919aa5b547ab719a01db328_191.png)

![](img/43b93ba00919aa5b547ab719a01db328_193.png)

![](img/43b93ba00919aa5b547ab719a01db328_195.png)

![](img/43b93ba00919aa5b547ab719a01db328_197.png)

上一节我们深入探讨了深度优先遍历，本节中我们来看看另一种重要的遍历方式——层序遍历（广度优先遍历），并学习如何求解二叉树的最大宽度。

![](img/43b93ba00919aa5b547ab719a01db328_199.png)

![](img/43b93ba00919aa5b547ab719a01db328_201.png)

![](img/43b93ba00919aa5b547ab719a01db328_203.png)

![](img/43b93ba00919aa5b547ab719a01db328_205.png)

![](img/43b93ba00919aa5b547ab719a01db328_207.png)

### 层序遍历（宽度优先遍历）
层序遍历使用队列（Queue）实现，按层依次输出节点。
1.  将头节点加入队列。
2.  循环执行以下步骤，直到队列为空：
    *   从队列中弹出队首节点并打印。
    *   如果该节点有左子节点，将其加入队列。
    *   如果该节点有右子节点，将其加入队列。

![](img/43b93ba00919aa5b547ab719a01db328_209.png)

![](img/43b93ba00919aa5b547ab719a01db328_211.png)

![](img/43b93ba00919aa5b547ab719a01db328_213.png)

![](img/43b93ba00919aa5b547ab719a01db328_215.png)

![](img/43b93ba00919aa5b547ab719a01db328_217.png)

![](img/43b93ba00919aa5b547ab719a01db328_219.png)

![](img/43b93ba00919aa5b547ab719a01db328_221.png)

![](img/43b93ba00919aa5b547ab719a01db328_223.png)

**代码示例：**
```java
void levelOrder(Node head) {
    if (head == null) return;
    Queue<Node> queue = new LinkedList<>();
    queue.add(head);
    while (!queue.isEmpty()) {
        Node cur = queue.poll();
        System.out.print(cur.value + " ");
        if (cur.left != null) queue.add(cur.left);
        if (cur.right != null) queue.add(cur.right);
    }
}
```

![](img/43b93ba00919aa5b547ab719a01db328_225.png)

![](img/43b93ba00919aa5b547ab719a01db328_227.png)

![](img/43b93ba00919aa5b547ab719a01db328_229.png)

### 求二叉树的最大宽度
最大宽度指的是节点数最多的那一层的节点数量。我们需要在层序遍历的基础上，增加发现每一层开始或结束的机制。

![](img/43b93ba00919aa5b547ab719a01db328_231.png)

![](img/43b93ba00919aa5b547ab719a01db328_233.png)

![](img/43b93ba00919aa5b547ab719a01db328_235.png)

以下是两种常见方法：

![](img/43b93ba00919aa5b547ab719a01db328_237.png)

![](img/43b93ba00919aa5b547ab719a01db328_239.png)

![](img/43b93ba00919aa5b547ab719a01db328_241.png)

![](img/43b93ba00919aa5b547ab719a01db328_243.png)

![](img/43b93ba00919aa5b547ab719a01db328_245.png)

![](img/43b93ba00919aa5b547ab719a01db328_247.png)

#### 方法一：使用哈希表记录层数
1.  使用队列进行层序遍历，同时使用一个Map（`levelMap`）记录每个节点所在的层数。
2.  使用变量`curLevel`记录当前正在统计的层，`curLevelNodes`记录当前层的节点数，`max`记录全局最大宽度。
3.  节点入队时，在`levelMap`中记录其层数（父节点层数+1）。
4.  节点出队时，获取其层数`curNodeLevel`。
    *   如果`curNodeLevel`等于`curLevel`，则`curLevelNodes++`。
    *   否则，说明新的一层开始了。用`curLevelNodes`更新`max`，然后重置`curLevel`为`curNodeLevel`，`curLevelNodes`为1（因为当前弹出的节点是新层的第一个节点）。
5.  遍历结束后，还需要用最后一层的`curLevelNodes`再更新一次`max`。

![](img/43b93ba00919aa5b547ab719a01db328_249.png)

![](img/43b93ba00919aa5b547ab719a01db328_251.png)

![](img/43b93ba00919aa5b547ab719a01db328_253.png)

![](img/43b93ba00919aa5b547ab719a01db328_255.png)

![](img/43b93ba00919aa5b547ab719a01db328_257.png)

![](img/43b93ba00919aa5b547ab719a01db328_259.png)

![](img/43b93ba00919aa5b547ab719a01db328_261.png)

#### 方法二：使用有限变量（推荐）
此方法无需Map，仅用几个变量。
1.  使用队列进行层序遍历。
2.  使用变量`curEnd`记录当前层最右的节点，`nextEnd`记录下一层最右的节点，`curLevelNodes`记录当前层节点数，`max`记录全局最大宽度。
3.  初始化：`curEnd = head`, `nextEnd = null`, `curLevelNodes = 0`, `max = 0`。
4.  节点出队时，`curLevelNodes++`。
5.  如果该节点有左子节点，让左子节点入队，并更新`nextEnd`为该左子节点。
6.  如果该节点有右子节点，让右子节点入队，并更新`nextEnd`为该右子节点。
7.  关键判断：如果出队的节点等于`curEnd`，说明当前层已遍历完毕。
    *   用`curLevelNodes`更新`max`。
    *   将`curEnd`设置为`nextEnd`（下一层的最右节点变成了新的当前层最右节点）。
    *   重置`curLevelNodes = 0`。
8.  循环直到队列为空。

![](img/43b93ba00919aa5b547ab719a01db328_263.png)

![](img/43b93ba00919aa5b547ab719a01db328_265.png)

![](img/43b93ba00919aa5b547ab719a01db328_267.png)

![](img/43b93ba00919aa5b547ab719a01db328_269.png)

![](img/43b93ba00919aa5b547ab719a01db328_271.png)

方法二在每一层结束时直接结算，逻辑清晰，且无需在最后额外处理。

![](img/43b93ba00919aa5b547ab719a01db328_273.png)

## 章节 4：二叉树的序列化与反序列化

![](img/43b93ba00919aa5b547ab719a01db328_275.png)

![](img/43b93ba00919aa5b547ab719a01db328_277.png)

![](img/43b93ba00919aa5b547ab719a01db328_279.png)

![](img/43b93ba00919aa5b547ab719a01db328_281.png)

上一节我们学习了如何遍历和测量二叉树，本节中我们来看看如何将一棵二叉树转换为线性结构（序列化）存储，并能从该结构还原出原树（反序列化）。这在持久化存储或网络传输中非常有用。

![](img/43b93ba00919aa5b547ab719a01db328_283.png)

![](img/43b93ba00919aa5b547ab719a01db328_285.png)

![](img/43b93ba00919aa5b547ab719a01db328_287.png)

![](img/43b93ba00919aa5b547ab719a01db328_289.png)

![](img/43b93ba00919aa5b547ab719a01db328_291.png)

![](img/43b93ba00919aa5b547ab719a01db328_293.png)

### 序列化（Serialization）
序列化是指将内存中的二叉树结构转换成字符串或数组等线性格式。为了能够唯一还原树的结构，在遍历过程中**必须用特殊符号（如`null`或`#`）记录空节点**。

![](img/43b93ba00919aa5b547ab719a01db328_295.png)

![](img/43b93ba00919aa5b547ab719a01db328_297.png)

![](img/43b93ba00919aa5b547ab719a01db328_299.png)

![](img/43b93ba00919aa5b547ab719a01db328_301.png)

![](img/43b93ba00919aa5b547ab719a01db328_303.png)

![](img/43b93ba00919aa5b547ab719a01db328_305.png)

![](img/43b93ba00919aa5b547ab719a01db328_307.png)

![](img/43b93ba00919aa5b547ab719a01db328_309.png)

#### 先序方式序列化
按照先序遍历的顺序，依次记录节点值，遇到空节点则记录一个代表空的标记。
例如，对于一棵简单的树，其先序序列化结果可能为：`[1, 2, null, null, 3, null, null]`。

![](img/43b93ba00919aa5b547ab719a01db328_311.png)

![](img/43b93ba00919aa5b547ab719a01db328_313.png)

![](img/43b93ba00919aa5b547ab719a01db328_315.png)

**递归代码示例：**
```java
Queue<String> preSerial(Node head) {
    Queue<String> ans = new LinkedList<>();
    pres(head, ans);
    return ans;
}
void pres(Node head, Queue<String> ans) {
    if (head == null) {
        ans.add(null); // 记录空节点
    } else {
        ans.add(String.valueOf(head.value));
        pres(head.left, ans);
        pres(head.right, ans);
    }
}
```

![](img/43b93ba00919aa5b547ab719a01db328_317.png)

#### 层序方式序列化
按照层序遍历的顺序，依次记录节点值，同样需要记录空节点。
1.  准备一个队列用于BFS，一个列表`ans`用于存储序列化结果。
2.  将头节点加入队列，并将其值加入`ans`。
3.  循环直到队列为空：
    *   弹出队首节点。
    *   如果该节点有左子节点，将左子节点入队，并将其值加入`ans`；否则，只将空标记加入`ans`。
    *   如果该节点有右子节点，将右子节点入队，并将其值加入`ans`；否则，只将空标记加入`ans`。

![](img/43b93ba00919aa5b547ab719a01db328_319.png)

![](img/43b93ba00919aa5b547ab719a01db328_321.png)

### 反序列化（Deserialization）
反序列化是序列化的逆过程，根据给定的线性序列，重建出原始的二叉树结构。必须使用与序列化时相同的遍历顺序。

![](img/43b93ba00919aa5b547ab719a01db328_323.png)

#### 先序方式反序列化
给定一个先序序列化队列，依次消费队列元素来建树。
1.  弹出队首元素。
2.  如果该元素是空标记，则返回`null`。
3.  否则，用该值创建当前节点。
4.  递归地用剩余队列构建左子树，并连接到当前节点。
5.  递归地用剩余队列构建右子树，并连接到当前节点。
6.  返回当前节点作为子树的根。

![](img/43b93ba00919aa5b547ab719a01db328_325.png)

![](img/43b93ba00919aa5b547ab719a01db328_327.png)

![](img/43b93ba00919aa5b547ab719a01db328_329.png)

![](img/43b93ba00919aa5b547ab719a01db328_331.png)

![](img/43b93ba00919aa5b547ab719a01db328_333.png)

**代码示例：**
```java
Node buildByPreQueue(Queue<String> prelist) {
    if (prelist == null || prelist.size() == 0) return null;
    return preb(prelist);
}
Node preb(Queue<String> prelist) {
    String value = prelist.poll();
    if (value == null) return null; // 遇到空标记
    Node head = new Node(Integer.parseInt(value));
    head.left = preb(prelist);
    head.right = preb(prelist);
    return head;
}
```

![](img/43b93ba00919aa5b547ab719a01db328_335.png)

![](img/43b93ba00919aa5b547ab719a01db328_337.png)

![](img/43b93ba00919aa5b547ab719a01db328_339.png)

#### 层序方式反序列化
给定一个层序序列化队列，使用BFS的方式建树。
1.  弹出队首元素创建头节点（如果不是空标记），并将其加入一个辅助队列（用于BFS）。
2.  循环直到辅助队列为空：
    *   从辅助队列弹出一个节点`node`。
    *   从序列化队列中弹出两个元素，分别作为`node`的左子节点和右子节点的值（如果是空标记则对应子节点为`null`）。
    *   如果左/右子节点值不为空，则创建对应节点并连接到`node`，同时将这个新节点加入辅助队列。

![](img/43b93ba00919aa5b547ab719a01db328_341.png)

![](img/43b93ba00919aa5b547ab719a01db328_343.png)

![](img/43b93ba00919aa5b547ab719a01db328_345.png)

## 总结
本节课我们一起学习了二叉树的核心基础知识。我们从二叉树的递归序出发，深刻理解了先序、中序、后序遍历的本质，并掌握了它们的递归与非递归实现。接着，我们学习了层序遍历以及如何在此基础上求解二叉树的最大宽度。最后，我们探讨了二叉树的序列化与反序列化，这是将树结构进行持久化或传输的关键技术。理解并熟练运用这些基本算法，是解决更复杂二叉树问题的重要前提。