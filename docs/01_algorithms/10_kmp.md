
# KMP算法定义

KMP算法(Knuth-Morris-Pratt Algorithm)是一种**字符串匹配算法**，用来在一个主串中快速查找某个模式串是否出现。


KMP算法中的定义：
- 前缀：包含首字母，不包含尾字母的所有子串
- 后缀：包含尾字母，不包含首字母的所有子串

## 前缀表

最长相等前后缀的长度

示例：
- 主串：aabaabaaf
- 模式串：aabaaf

| 子串     | 最长相等前后缀 |
| ------ | ------- |
| a      | 0       |
| aa     | 1       |
| aab    | 0       |
| aaba   | 1       |
| aabaa  | 2       |
| aabaaf | 0       |

前缀表：
aabaaf
010120

## next 数组

在前缀表的基础上进行微调，原理都是基于前缀表，只是实现方式上的区别，主要有三种做法：
- 直接使用前缀表
- 整体右移
- 统一减1

# 代码实现

## getNext()

求next的数组，主要有四个步骤：
1. 初始化
2. 处理前后缀不相同的情况
3. 处理前后缀相同的情况
4. 更新next数组的值

```C++

vector<int> getNext(const string& s) {
	int m = s.size();  
	vector<int> next(m, 0);

	# i 后缀末尾，j 前缀末尾
	
	# 1.初始化
	int j = 0;
	next[0] = 0;
	
	for (int i = 1; i < s.size(); i++) {
		# 2.处理前后缀不相同的情况
		while (j > 0 && s[i] != s[j]) {
			j = next[j - 1];
		}
		
		# 3. 处理前后缀相同的情况
		if (s[i] == s[j]) {
			j++;
		}
		
		# 4. 更新next数组的值
		next[i] = j;
	}
	
	return next;
}

```

# 算法复杂度分析

|      | 时间复杂度    | 空间复杂度 |
| ---- | -------- | ----- |
| 暴力匹配 | O(n * m) | O(1)  |
| KMP  | O(n + m) | O(m)  |

其中：
- n表示主串的长度
- m表示模式串的长度




# 题目汇总

## 28. 找出字符串中第一个匹配项的下标

给你两个字符串 haystack 和 needle ，请你在 haystack 字符串中找出 needle 字符串出现的第一个位置（下标从 0 开始）。如果不存在，则返回  -1 。

说明：

当 needle 是空字符串时，我们应当返回什么值呢？这是一个在面试中很好的问题。

### 求next数组

1. 初始化（j表示前缀的末尾，i表示后缀的末尾）
2. 前后缀相同
3. 前后缀不同
4. next

```cpp
void getNext(vector<int>& next, string& s) {
    int j = 0;
    next[0] = j;
    for (int i = 1; i < s.size(); i++) {
        while (j > 0 && s[i] != s[j]) {
            j = next[j - 1];
        }
        if (s[i] == s[j]) {
            j++;
        }
        next[i] = j;
    }
}
```

### 完整代码

```cpp
class Solution {
public:
    void getNext(vector<int>& next, string& s) {
        int j = 0;
        next[0] = j;
        for (int i = 1; i < s.size(); i++) {
            while (j > 0 && s[i] != s[j]) {
                j = next[j - 1];
            }
            if (s[i] == s[j]) {
                j++;
            }
            next[i] = j;
        }
    }

    int strStr(string haystack, string needle) {
        if (haystack.size() == 0) {
            return 0;
        }
        vector<int> next(needle.size());
        getNext(next, needle);
        int j = 0;
        for (int i = 0; i < haystack.size(); i++) {
            while(j > 0 && haystack[i] != needle[j]) {
                j = next[j - 1];
            }
            if (haystack[i] == needle[j]) {
                j++;
            }
            if (j == needle.size()) {
                return (i - needle.size() + 1);
            }
        }
        return -1;
    }
};
```


# 参考资料


[代码随想录: KMP算法（理论篇）](https://www.bilibili.com/video/BV1PD4y1o7nd?spm_id_from=333.788.videopod.sections&vd_source=45bb2c2960a5fd61cfffe3668d0a3b2b))

[代码随想录: KMP算法（代码篇）](https://www.bilibili.com/video/BV1M5411j7Xx?spm_id_from=333.788.videopod.sections&vd_source=45bb2c2960a5fd61cfffe3668d0a3b2b)

