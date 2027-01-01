# 07. Missing Number (LC 268)

**LeetCode:** https://leetcode.com/problems/missing-number/  |  **Difficulty:** Easy

## ⚡ 10-second revision

- **Question:** Find the missing value among distinct numbers from 0 to n.
- **Input:** `nums = [3,0,1]`
- **Output:** `2`
- **Pattern:** Arithmetic Sum
- **Approach:** Compute `n * (n + 1) / 2`, subtract the actual array sum.
- **Trick:** Expected sum minus actual sum gives the missing value.
- **Complexity:** Time O(n); Space O(1).

---

## My full Java solution

```java
class Solution {
    public int missingNumber(int[] nums) {
        int n = nums.length;
        int originalSum = (n*(n+1))/2 ;
        int currSum = 0 ;
        for(int i = 0; i<n ;i++){
            currSum+=nums[i];
        }
        return originalSum - currSum ;
        
    }
}
```
