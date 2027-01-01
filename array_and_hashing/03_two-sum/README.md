# 03. Two Sum (LC 1)

**LeetCode:** https://leetcode.com/problems/two-sum/  |  **Difficulty:** Easy

## ⚡ 10-second revision

- **Question:** Find indices of two distinct elements whose sum is target.
- **Input:** `nums = [2,7,11,15], target = 9`
- **Output:** `[0,1]`
- **Pattern:** HashMap complement lookup
- **Approach:** Scan once; look up complement; otherwise store number to index.
- **Trick:** Before storing x, check whether target - x was seen.
- **Complexity:** Time O(n); Space O(n).

---

## My full Java solution

```java
import java.util.*;

class Solution {
    public int[] twoSum(int[] nums, int target) {
        HashMap<Integer, Integer> map = new HashMap<>();

        for (int i = 0; i < nums.length; i++) {
            int complement = target - nums[i];

            if (map.containsKey(complement)) {
                return new int[]{map.get(complement), i};
            }

            map.put(nums[i], i);
        }

        return new int[]{};
    }
}
```
