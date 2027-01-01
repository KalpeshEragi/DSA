# 05. Move Zeroes (LC 283)

**LeetCode:** https://leetcode.com/problems/move-zeroes/  |  **Difficulty:** Easy

## ⚡ 10-second revision

- **Question:** Move all zeros to the end, preserving nonzero order, in place.
- **Input:** `nums = [0,1,0,3,12]`
- **Output:** `[1,3,12,0,0]`
- **Pattern:** Two Pointers
- **Approach:** Scan with `i`; whenever `nums[i] != 0`, swap with `nums[j]` and increment `j`.
- **Trick:** `j` marks the next nonzero position; swaps preserve the nonzero order.
- **Complexity:** Time O(n); Space O(1).

---

## My full Java solution

```java
class Solution {
    public void moveZeroes(int[] nums) {
        int j=0;
        for(int i=0;i<nums.length;i++){
            if(nums[i]!=0){
                int temp = nums[i];
                nums[i]=nums[j];
                nums[j]=temp;
                j++;
            }
        }
    }
}
```
