# 并查集定义

并查集主要是解决图论中的动态连通性问题的。

这⾥所说的「连通」是⼀种等价关系，也就是说具有如下三个性质：

1. ⾃反性：节点 p 和 p 是连通的。
2. 对称性：如果节点 p 和 q 连通，那么 q 和 p 也连通。
3. 传递性：如果节点 p 和 q 连通， q 和 r 连通，那么 p 和 r 也连通。

# 代码

```cpp
class UnionFind{
public:
    // 初始化
    UnionFind(int n) : count_(n) {
        parent = vector<int>(n);
        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }
    }

    // 合并
    void unionNode(int p, int q) {
        int rootP = find(p);
        int rootQ = find(q);
        if (rootP == rootQ) return;
        parent[rootQ] = rootP;
        count_--;
    }

    // 查找
    int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]);
        }
        return parent[x];
    }

    // 返回连通分量的个数
    int count() {
        return count_;
    }

private:
    int count_;
    vector<int> parent;
};
```

# 题目汇总

## **323. 无向图中连通分量的数目**

你有一个包含 n 个节点的图。给定一个整数 n 和一个数组 edges ，其中 edges[i] = [ai, bi] 表示图中 ai 和 bi 之间有一条边。

返回 _图中已连接分量的数目_。

```cpp
class UnionFind{
public:
    // 初始化
    UnionFind(int n) : count_(n) {
        parent = vector<int>(n);
        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }
    }

    // 合并
    void unionNode(int p, int q) {
        int rootP = find(p);
        int rootQ = find(q);
        if (rootP == rootQ) return;
        parent[rootQ] = rootP;
        count_--;
    }

    // 查找
    int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]);
        }
        return parent[x];
    }

    // 返回连通分量的个数
    int count() {
        return count_;
    }

private:
    int count_;
    vector<int> parent;
};

class Solution {
public:
    int countComponents(int n, vector<vector<int>>& edges) {
        UnionFind UF(n);
        for (auto edge : edges) {
            UF.unionNode(edge[0], edge[1]);
        }
        return UF.count();
    }
};
```