## 12.30

LeetCode题目是一个简单题，今天复习**动态规划-线性与背包问题**。写了编号为**2049**的题目，只过了**33.3%**。

仅通过33.3%代码如下：

```c++
#include <algorithm>
#include <iostream>
#include <queue>
#include <sstream>
#include <type_traits>
#include <vector>

using namespace std;

int main() {
  int N;
  cin >> N;
  vector<int> a(N + 1, 0);
  for (int i = 1; i <= N; i++)
    cin >> a[i];
  // 求最长上升子序列
  vector<int> dp(N + 1, 1);
  for (int i = 1; i <= N; i++) {
    for (int j = 1; j < i; j++) {
      if (a[j] < a[i]) {
        dp[i] = max(dp[i], dp[j] + 1);
      }
    }
  }
  cout << dp[N];
  return 0;
}
```

分析一下主要原因：dp[i]表示以i结尾的最长上升子序列，最后我输出的dp[N],但是最长上升子序列不一定就是以N结尾的。应该改成如下：

```c++
 int ans = -1;
  for (int i = 1; i <= N; i++) {
    ans = max(ans, dp[i]);
  }
  cout << ans;
```

### 有关最长公共子序列问题

编号是1189，起初我的代码如下：

```c++
#include <algorithm>
#include <iostream>
#include <queue>
#include <sstream>
#include <type_traits>
#include <vector>

using namespace std;

int main() {
  int N, M;
  cin >> N >> M;
  vector<int> a(N + 1, 0);
  vector<int> b(M + 1, 0);
  for (int i = 1; i <= N; i++)
    cin >> a[i];
  for (int i = 1; i <= M; i++)
    cin >> b[i];
  vector<vector<int>> dp(N + 1, vector<int>(M + 1, 0));
  for (int i = 1; i <= N; i++) {
    for (int j = 1; j <= M; j++) {
      if (a[i] == b[j]) {
        dp[i][j] = max(dp[i][j], dp[i - 1][j - 1] + 1);
      }
    }
  }
  for (int i = 1; i <= N; i++) {
    for (int j = 1; j <= M; j++) {
      printf("dp[%d][%d] = %d ,", i, j, dp[i][j]);
    }
    cout << endl;
  }
  return 0;
}
```

dp\[i]\[j]表示选a数组前i个数字，b数组前j个数组，最大的公共子序列。毫无疑问，当a[i] == b[j]的时候，dp\[i]\[j]是由dp\[i - 1]\[j - 1] + 1更新过来的。但是我一直不清楚，dp\[i - 1]\[j]和dp\[i]\[j - 1]怎么更新到dp\[i]\[j]?比如例子如下：

```
5 6
1 2 3 4 5
2 3 2 1 4 5
```

当i = 1, j =1的时候，显然a[i]和b[j]是不相等的，到底是i增加还是j增加？解决办法是使用双重for循环，j每次完整的循环完，i每次增加1，即使有不等的，先把dp\[i][j]用dp\[i - 1]\[j]和dp\[i]\[j - 1]暂存下来，后续i增加了，可能就用到这些状态了。

### 完全背包问题

编号：**1175**

起初我做这道题的时候，写了三重for循环，虽然通过了，但是时间复杂度是很高的。我的代码如下：

```c++
#include <algorithm>
#include <iostream>
#include <queue>
#include <sstream>
#include <type_traits>
#include <vector>

using namespace std;

int main() {
  int N, V;
  cin >> N >> V;
  vector<int> v(N + 1, 0);
  vector<int> w(N + 1, 0);
  for (int i = 1; i <= N; i++)
    cin >> v[i] >> w[i];
  vector<int> dp(V + 1, 0);
  for (int i = 1; i <= N; i++) {
    for (int j = 0; j <= V; j++) {
      for (int k = 0; k * v[i] <= j; k++) {
        dp[j] = max(dp[j], dp[j - k * v[i]] + k * w[i]);
      }
    }
  }
  cout << dp[V];
  return 0;
}
```

![image-20261230163408289](C:\Users\27857\AppData\Roaming\Typora\typora-user-images\image-20261230163408289.png)

优化后的代码如下：

```c++
#include <algorithm>
#include <iostream>
#include <vector>

using namespace std;

int main() {
  int N, V;
  cin >> N >> V;
  vector<int> dp(V + 1, 0);
  for (int i = 1; i <= N; i++) {
    int v, w; // v 为体积，w 为价值
    cin >> v >> w;
    for (int j = v; j <= V; j++) {
      dp[j] = max(dp[j], dp[j - v] + w);
    }
  }
  cout << dp[V];
  return 0;
}
```



## 12.29

标签：**01背包 + 2022年国赛**

https://www.lanqiao.cn/problems/2201/learning/?page=1&first_category_id=1&tags=01%E8%83%8C%E5%8C%85&tag_relation=intersection

## 12.28

标签：**差分数组**

https://leetcode.cn/problems/minimum-lights-to-illuminate-a-road/description/?envType=daily-question&envId=2026-12-28



一道国赛题：https://www.lanqiao.cn/problems/2195/learning/?page=1&first_category_id=1&tags=01%E8%83%8C%E5%8C%85&tag_relation=intersection

标签：**01背包** 

## 12.24

https://leetcode.cn/problems/bulb-switcher/submissions/764885366/?envType=daily-question&envId=2026-12-24

这是一道数学题

## 12.21

标签：**DFS**

**重点**

https://leetcode.cn/problems/check-if-an-original-string-exists-given-two-encoded-strings/description/?envType=daily-question&envId=2026-12-22



标签：**BFS**

https://www.luogu.com.cn/problem/P1443

## 12.20

标签：***单调栈 + 贡献法***

https://leetcode.cn/problems/sum-of-subarray-ranges/?envType=daily-question&envId=2026-12-1

```c++
class Solution {
public:
    long long subArrayRanges(vector<int>& nums) {
        return sumContribution(nums, true) - sumContribution(nums, false);
    }

private:
    // isMax = true  时求所有子数组的最大值之和
    // isMax = false 时求所有子数组的最小值之和
    long long sumContribution(const vector<int>& nums, bool isMax) {
        int n = nums.size();
        vector<int> left(n, -1), right(n, n);
        vector<int> st; // 用 vector 当栈，速度更快

        // 1. 从左往右找 left[i]
        // 最大值：找左边第一个 >  nums[i] 的位置（弹出 <= 的）
        // 最小值：找左边第一个 <  nums[i] 的位置（弹出 >= 的）
        for (int i = 0; i < n; i++) {
            while (!st.empty() && (isMax ? nums[st.back()] <= nums[i] : nums[st.back()] >= nums[i])) {
                st.pop_back();
            }
            if (!st.empty()) left[i] = st.back();
            st.push_back(i);
        }

        st.clear();

        // 2. 从右往左找 right[i]
        // 最大值：找右边第一个 >= nums[i] 的位置（弹出 < 的）
        // 最小值：找右边第一个 <= nums[i] 的位置（弹出 > 的）
        for (int i = n - 1; i >= 0; i--) {
            while (!st.empty() && (isMax ? nums[st.back()] < nums[i] : nums[st.back()] > nums[i])) {
                st.pop_back();
            }
            if (!st.empty()) right[i] = st.back();
            st.push_back(i);
        }

        // 3. 累加每个元素的贡献
        long long total = 0;
        for (int i = 0; i < n; i++) {
            long long count = static_cast<long long>(i - left[i]) * (right[i] - i);
            total += count * nums[i];
        }
        return total;
    }
};
```

## 12.17

标签：

https://leetcode.cn/problems/longest-arithmetic-sequence-after-changing-at-most-one-element/?envType=daily-question&envId=2026-12-1

## 12.16

标签：**前后缀分解 + dp 重点**

https://leetcode.cn/problems/longest-non-decreasing-subarray-after-replacing-at-most-one-element/description/?envType=daily-question&envId=2026-12-16

## 12.15

https://leetcode.cn/problems/count-fertile-pyramids-in-a-land/submissions/763780581/?envType=daily-question&envId=2026-12-14

## 12.14

标签：**动态规划+双指针**

https://leetcode.cn/problems/subsequence-after-one-replacement/?envType=daily-question&envId=2026-12-11

## 12.13

标签：**哈希表**

https://leetcode.cn/problems/replace-elements-in-an-array/?envType=daily-question&envId=2026-12-10
