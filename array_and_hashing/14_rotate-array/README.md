# 14. Rotate Array (LC 189)

**LeetCode:** https://leetcode.com/problems/rotate-array/  |  **Difficulty:** Medium

## ⚡ 10-second revision

- **Question:** Rotate array right by k steps, in place.
- **Input:** `nums = [1,2,3,4,5,6,7], k = 3`
- **Output:** `[5,6,7,1,2,3,4]`
- **Pattern:** Three Reversals
- **Approach:** Reduce k %= n and do three in-place reversals.
- **Trick:** Right rotate by k: reverse all, reverse first k, reverse rest.
- **Complexity:** Time O(n); Space O(1).

---

## My full Java solution

```java
class Solution {

    public void reverse(int[] nums,int start,int end){
        while(start<end){
            int temp = nums[start];
            nums[start]=nums[end];
            nums[end]=temp;
            start++;
            end--;
        }
        return ;
    }

    public void rotate(int[] nums, int k) {

        k = k % nums.length;
        
        reverse(nums,0,nums.length-1);
        reverse(nums,0,k-1);
        reverse(nums,k,nums.length-1);
    }
}
```
