# 06. Best Time to Buy and Sell Stock (LC 121)

**LeetCode:** https://leetcode.com/problems/best-time-to-buy-and-sell-stock/  |  **Difficulty:** Easy

## Quick revision

- **Question:** Choose one buy day and a later sell day for maximum profit.
- **Input:** `prices = [7,1,5,3,6,4]`
- **Output:** `5`
- **Pattern:** Running Minimum
- **Approach:** Track `minPrice`; otherwise calculate `currProfit` and update `maxProfit`.
- **Trick:** Treat each day as the sell day; use the minimum earlier price.
- **Complexity:** Time O(n); Space O(1).

---

## Java solution

```java
class Solution {
    public int maxProfit(int[] prices) {
        int minPrice = prices[0];
        int maxProfit = 0;

        for (int i = 1; i < prices.length; i++) {
            if (prices[i] < minPrice) {
                minPrice = prices[i];
            } else {
                int currProfit = prices[i] - minPrice;
                maxProfit = Math.max(maxProfit, currProfit);
            }
        }

        return maxProfit;
    }
}
```
