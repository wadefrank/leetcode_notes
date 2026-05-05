# 贪心理论基础

## 什么是贪心？

**贪心的本质是选择每一阶段的局部最优，从而达到全局最优**。

## 什么时候用贪心？

**说实话贪心算法并没有固定的套路**。

所以唯一的难点就是如何通过局部最优，推出整体最优。

靠自己手动模拟，如果模拟可行，就可以试一试贪心策略，如果不可行，可能需要动态规划。

**最好用的策略就是举反例，如果想不到反例，那么就试一试贪心吧**。

## 证明贪心

一般数学证明有如下两种方法：

- 数学归纳法
- 反证法

## 贪心一般解题步骤

贪心算法一般分为如下四步：

- 将问题分解为若干个子问题
- 找出适合的贪心策略
- 求解每一个子问题的最优解
- 将局部最优解堆叠成全局最优解

# 题目汇总

## **55. 跳跃游戏**

给定一个非负整数数组 `nums` ，你最初位于数组的 **第一个下标** 。数组中的每个元素代表你在该位置可以跳跃的最大长度。判断你是否能够到达最后一个下标。

```cpp
class Solution {
public:
    bool canJump(vector<int>& nums) {
        int maxDis = 0;
        for (int i = 0; i < nums.size(); i++) {
            if (i <= maxDis) {
                maxDis = max(maxDis, i + nums[i]);
            }
            if (maxDis >= nums.size() - 1) return true;
        }
        return false;
    }
};
```

## 455 分发饼干

```cpp
class Solution {
public:
    int findContentChildren(vector<int>& g, vector<int>& s) {
        sort(g.begin(), g.end());
        sort(s.begin(), s.end());
        int result = 0;
        int index = s.size() - 1;
        for (int i = g.size() - 1; i >= 0; i--) {
            if (index >= 0 && s[index] >= g[i]) {
                result++;
                index--;
            }
        }
        return result;
    }
};
```