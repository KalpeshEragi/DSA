# 11. Product of Array Except Self (LC 238)

**LeetCode:** https://leetcode.com/problems/product-of-array-except-self/  |  **Difficulty:** Medium

## ⚡ 10-second revision

- **Question:** Compute products of all other elements without using division.
- **Input:** `nums = [1,2,3,4]`
- **Output:** `[24,12,8,6]`
- **Pattern:** Prefix/Suffix Products
- **Approach:** Build separate `prefix` and `suffix` arrays, then multiply them at each index.
- **Trick:** Result[i] = product(left of i) * product(right of i), no division.
- **Complexity:** Time O(n); Space O(n) auxiliary (excluding output).

---

## My full Java solution

```java
class Solution {
    public int[] productExceptSelf(int[] nums) {
        int[] ans = new int[nums.length];
        int[] prefix= new int[nums.length];
        int[] suffix= new int[nums.length];

        prefix[0]=1;
        for(int i=1;i<nums.length;i++){
            prefix[i]=prefix[i-1]*nums[i-1];
        }

        suffix[nums.length-1]=1;
        for(int j=nums.length-2;j>=0;j--){
            suffix[j]=suffix[j+1]*nums[j+1];
        }

        for(int i=0;i<nums.length;i++){
            ans[i]=prefix[i]*suffix[i];
        }
        return ans;
    }
}
```

**Optimization:** Reuse the result array for prefix products and multiply by a running suffix product to reach O(1) auxiliary space.
