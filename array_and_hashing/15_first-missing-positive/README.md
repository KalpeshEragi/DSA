# 15. First Missing Positive (LC 41)

**LeetCode:** https://leetcode.com/problems/first-missing-positive/  |  **Difficulty:** Hard

## ⚡ 10-second revision

- **Question:** Find the smallest positive integer absent from the array, in linear time and constant extra space.
- **Input:** `nums = [3,4,-1,1]`
- **Output:** `2`
- **Pattern:** Cyclic Placement / Index Mapping
- **Approach:** While valid x in 1..n is misplaced, swap to index x-1; scan for first mismatch.
- **Trick:** Values 1..n belong at indices 0..n-1.
- **Complexity:** Time O(n); Space O(1).

---

## My full Java solution

```java
class Solution {
    public void swap(int[] nums,int i , int pos){
        int temp = nums[i];
        nums[i]=nums[pos];
        nums[pos]=temp;
    }

    public int firstMissingPositive(int[] nums) {
        int n = nums.length;
        for (int i = 0; i < n; i++) {
            while (nums[i] > 0 && nums[i] <= n 
                   && nums[i] != nums[nums[i] - 1]) {

                int pos = nums[i] - 1;
                swap(nums, i, pos);
            }
        }

        for(int i =0;i<nums.length;i++){
            if(nums[i]!=i+1){
                return i+1;
            }
        }
        return n+1;
    }
}
```
