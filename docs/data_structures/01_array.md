# 数组简介

**数组是存放在连续内存空间上的相同类型数据的集合。**主要有以下特点：

- 数组下标都是从0开始的
- 数组内存空间的地址是连续的。
- 在删除或者增添元素的时候，要移动其他元素的地址

# 例题

## 1 二分查找

给定一个 n 个元素有序的（升序）整型数组 nums 和一个目标值 target  ，写一个函数搜索 nums 中的 target，如果目标值存在返回下标，否则返回 -1。

【注意】二分查找的while判断需要加上等号！

```cpp
class Solution {
public:
    int search(vector<int>& nums, int target) {
        int left = 0, right = nums.size() - 1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] == target) return mid;
            else if (nums[mid] < target) left = mid + 1;
            else right = mid - 1;
        }
        return -1;
    }
};
```

时间复杂度：O(logn)

空间复杂度：O(1)

## 2 移除元素

给你一个数组 nums 和一个值 val，你需要 原地 移除所有数值等于 val 的元素，并返回移除后数组的新长度。

不要使用额外的数组空间，你必须仅使用 O(1) 额外空间并 原地 修改输入数组。

元素的顺序可以改变。你不需要考虑数组中超出新长度后面的元素。

```cpp
class Solution {
public:
    int removeElement(vector<int>& nums, int val) {
        int index = 0;
        for (int i = 0; i < nums.size(); i++) {
            if (nums[i] != val) {
                nums[index] = nums[i];
                index++;
            }
        }
        return index;
    }
};
```

时间复杂度：O(n)

空间复杂度：O(1)

## 3 **有序数组的平方**

给你一个按 **非递减顺序** 排序的整数数组 `nums`，返回 **每个数字的平方** 组成的新数组，要求也按 **非递减顺序** 排序。

【注意】要新开辟数组。

```cpp
class Solution {
public:
    vector<int> sortedSquares(vector<int>& nums) {
        int left = 0, right = nums.size() - 1;
        vector<int> result(nums.size());
        for (int i = nums.size() - 1; i >= 0 ; i--) {
            if (abs(nums[left]) > abs(nums[right])) {
                result[i] = nums[left] * nums[left];
                left++;
            } else {
                result[i] = nums[right] * nums[right];
                right--;
            }
        }
        return result;
    }
};
```

时间复杂度：O(n)

空间复杂度：O(n)

## 4 **长度最小的子数组**

给定一个含有 n 个正整数的数组和一个正整数 target 。

找出该数组中满足其和 ≥ target 的长度最小的连续子数组 [numsl, numsl+1, ..., numsr-1, numsr] ，并返回其长度。如果不存在符合条件的子数组，返回 0 。

【注意】滑动窗口。

```cpp
class Solution {
public:
    int minSubArrayLen(int target, vector<int>& nums) {
        int start = 0, sum = 0, result = INT_MAX;
        for (int end = 0; end < nums.size(); end++) {
            sum += nums[end];
            while (sum >= target) {
                result = min(result, end - start + 1);
                sum -= nums[start];
                start++;
            }
        }
        if (result == INT_MAX) return 0;
        return result;
    }
};
```

## 5 **螺旋矩阵II**

给你一个正整数 `n` ，生成一个包含 `1` 到 `n2` 所有元素，且元素按顺时针顺序螺旋排列的 `n x n` 正方形矩阵 `matrix` 。

```cpp
class Solution {
public:
    vector<vector<int>> generateMatrix(int n) {
        vector<vector<int>> result(n, vector<int>(n));
        int circleNum = n / 2;
        int startX = 0, startY = 0, offset = 1, count = 1;
        int i = 0, j = 0;
        while (circleNum--) {
            for (j = startY; j < n - offset; j++) {
                result[startX][j] = count++;
            }
            for (i = startX; i < n - offset; i++) {
                result[i][j] = count++;
            }
            for (; j > startY; j--) {
                result[i][j] = count++;
            }
            for (; i > startX; i--) {
                result[i][j] = count++;
            }
            startX++;
            startY++;
            offset++;
        }
        if (n % 2 == 1) result[startX][startY] = count;
        return result;
    }
};
```

## [**1351. 统计有序矩阵中的负数**](https://leetcode.cn/problems/count-negative-numbers-in-a-sorted-matrix/)

给你一个 `m * n` 的矩阵 `grid`，矩阵中的元素无论是按行还是按列，都以非递增顺序排列。 请你统计并返回 `grid` 中 **负数** 的数目。

```cpp
class Solution {
public:
    int countNegatives(vector<vector<int>>& grid) {
        int m = grid.size(), n = grid[0].size();
        int count = 0;
        int curIndex = n - 1;
        for (int i = 0; i < m; i++) {
            while (curIndex >= 0 && grid[i][curIndex] < 0) {
                curIndex--;
            }
            if (curIndex == -1) count += n;
            else count += n - 1 - curIndex;
        }
        return count;
    }
};
```