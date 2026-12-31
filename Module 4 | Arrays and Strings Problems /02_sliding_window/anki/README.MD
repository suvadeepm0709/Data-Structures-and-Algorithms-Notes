# Sliding Window(Anki Deck)

**Q1**: Longest Subarray with Sum at Most k 

Given an array of positive integers `nums` and an integer `k`, find the length of the longest subarray whose sum is less than or equal to `k`. 

Example:

`k = 8` , `nums = [3,1,2,7,4,2,1,1,5]`, Output : `4`

Function defination : 

```python
def find_length(nums, k):
```

**Solution**:

###### Algorithm ➡️

1. Initialise three variables:
   - `left = 0` to track the left boundary.
   - `curr = 0` to maintain the current window sum.
   - `ans = 0` to store the maximum window length.
2. Iterate through the array using `right`:
   - Add `nums[right]` to `curr` to expand the window.
   - While `curr > k`:
     - Subtract `nums[left]` from `curr`.
     - Increment `left` to shrink the window.
   - Update `ans` with the maximum window length: `right - left + 1`.
3. Return `ans`.

###### Implementation ➡️

```python
def find_length(nums, k):
    # curr is the current sum of the window
    left = curr = ans = 0
    for right in range(len(nums)):
        curr += nums[right]
        while curr > k:
            curr -= nums[left]
            left += 1
        ans = max(ans, right - left + 1)
    
    return ans

```

###### Complexity ➡️

- **Time:** O(n)
- **Space:** O(1)

---

**Q2:Longest Substring of 1s After Flipping at Most One 0**

Flip at most 1 0s: You are given a binary string `s` (a string containing only `"0"` and `"1"`). You may choose up to one `"0"` and flip it to a `"1"`. What is the length of the longest substring achievable that contains only `"1"`?

For example, given `s = "1101100111"`, the answer is `5`. If you perform the flip at index `2`, the string becomes `1111100111`.

Function Definition: 

```python
def find_length(s):
```

**Solution**:

###### Algorithm ➡️

1. Initialise three variables:
   - `left = 0` to track the left boundary.
   - `curr = 0` to track the number of zeros in the window.
   - `ans = 0` to store the maximum window length.
2. Iterate through the string using `right`:
   - If `s[right] == "0"`, increment `curr`.
   - While `curr > 1`:
     - If `s[left] == "0"`, decrement `curr`.
     - Increment `left` to shrink the window.
   - Update `ans` with the maximum window length: `right - left + 1`.
3. Return `ans`.

###### Implementation ➡️

```python
def find_length(s):
    # curr is the current number of zeros in the window
    left = curr = ans = 0 
    for right in range(len(s)):
        if s[right] == "0":
            curr += 1
        while curr > 1:
            if s[left] == "0":
                curr -= 1
            left += 1
        ans = max(ans, right - left + 1)
    
    return ans
```

###### Complexity ➡️

- Time : \[O(n)\]
- Space :\[O(1)\]

---

**Q3**: [1004. Max Consecutive Ones Ⅲ](https://leetcode.com/problems/max-consecutive-ones-iii/description/)

Given a binary array `nums` and an integer `k`, return *the maximum number of consecutive* `1`*'s in the array if you can flip at most* `k` `0`'s.

**Solution**:

###### Algorithm ➡️

1. Initialise `left = 0`, `curr = 0` and `ans = 0`.
2. Iterate through the array using the `right` pointer.
3. If `nums[right] == 0`, increment `curr` to count the zero.
4. While `curr > k`:
   - If `nums[left] == 0`, decrement `curr`.
   - Increment `left` to shrink the window.
5. Update `ans` with the maximum window length: `right - left + 1`.
6. Return `ans`.

###### Implementation ➡️

```python
class Solution:
    def longestOnes(self, nums: list[int], k: int) -> int:
        left = 0 
        curr = 0
        ans = 0 

        for right in range(len(nums)):
            if nums[right]==0:
                curr += 1
            while curr > k :
                if nums[left] == 0 :
                    curr -= 1
                left += 1
            ans = max(ans,right - left + 1)
        return ans
        
```

###### Complexity ➡️

- Time : \[O(n)\]
- Space : \[O(1)\]

---

**Q4**: [713.Subarray Product Less than K](https://leetcode.com/problems/subarray-product-less-than-k/description/)

You are given an array of integers `nums` and an integer `k`.

Return the number of contiguous subarrays where the **product** of all the elements in the **subarray** is **strictly less** than `k`.

**Solution**:

###### Algorithm ➡️

1. If `k <= 1`, return `0`.
2. Initialise three variables:
   - `left = 0` to track the left boundary.
   - `curr = 1` to maintain the current window product.
   - `ans = 0` to count valid subarrays.
3. Iterate through the array using `right`:
   - Multiply `curr` by `nums[right]` to expand the window.
   - While `curr >= k`:
     - Divide `curr` by `nums[left]`.
     - Increment `left` to shrink the window.
   - Add `right - left + 1` to `ans` to count all valid subarrays ending at `right`.
4. Return `ans`.

###### Implementation ➡️

```python
class Solution:
    def numSubarrayProductLessThanK(self, nums: List[int], k: int) -> int:
        if k <= 1:
            return 0

        ans = left = 0
        curr = 1

        for right in range(len(nums)):
            curr *= nums[right]
            while curr >= k:
                curr //= nums[left]
                left += 1
                
            ans += right - left + 1

        return ans
```

###### Complexity ➡️

- Time :\[O(n)\]
- Space :\[O(1)\]

---

**Q5**: [Max Sum Subarry of size K](https://www.geeksforgeeks.org/problems/max-sum-subarray-of-size-k5313/1)

Given an array of integers **arr[]** and a number **k**. Return the maximum sum of a subarray of size k

**Solution**:

###### Algorithm ➡️

1. Initialise `curr = 0` to track the current window sum.
2. Build the first window of size `k`:
   - Iterate from index `0` to `k - 1`.
   - Add each element to `curr`.
3. Initialise `ans = curr` to store the maximum window sum.
4. Slide the window through the remaining array:
   - Add the new element `arr[i]` to `curr`.
   - Remove the element leaving the window, `arr[i - k]`, from `curr`.
   - Update `ans` with the maximum of `ans` and `curr`.
5. return `ans`

###### Implementation ➡️

```python
class Solution:
    def maxSubarraySum(self, arr: list[int], k: int) -> int:
        # code here 
        curr = 0 
        
        for i in range(k):
            curr += arr[i]
        
        ans = curr
        
        for i in range(k,len(arr)):
            curr += arr[i]
            curr -= arr[i-k]
            ans = max(ans,curr)
        return ans
```

###### Complexity

-  Time :\[O(n)\]
-  Space :\[O(1)\]

---

**Q6**: [643. Maximum Average Subarray Ⅰ](https://leetcode.com/problems/maximum-average-subarray-i/description/)

You are given an integer array `nums` consisting of `n` elements, and an integer `k`.

Find a contiguous subarray whose **length is equal to** `k` that has the maximum average value and return *this value*. Any answer with a calculation error less than `10-5` will be accepted.

**Solution**:

###### Algorithm ➡️

1. Initialise `curr = 0` to track the current window sum.
2. Build the first window of size `k`:
   - Iterate from index `0` to `k - 1`.
   - Add each element to `curr`.
3. Initialise `ans = curr` to store the maximum window sum.
4. Slide the window through the remaining array:
   - Add the incoming element `nums[i]` to `curr`.
   - Subtract the outgoing element `nums[i - k]` from `curr`.
   - Update `ans` with the maximum of `ans` and `curr`.
5. Return `ans / k` to get the maximum average.

###### Implementation ➡️

```python
class Solution:
    def findMaxAverage(self, nums: list[int], k: int) -> float:
        curr = 0 
        for i in range(k):
            curr += nums[i]
        ans = curr

        for i in range(k,len(nums)):
            curr += nums[i]
            curr-= nums[i-k]
            ans = max(ans,curr)
        return ans/k
```

###### Complexity ➡️

- Time :\[O(n)\]
- Space : \[O(1)\]

**Q7**: Template for fixed window size 

Given an array of integers **nums[]** and a number **k**. Return the maximum sum of a subarray of size k.

```python
def fn(nums,k):
```

Example 

```
Input: nums[] = [100, 200, 300, 400], k = 2
Output: 700
Explanation: arr2 + arr3 = 700, which is maximum.
```



**Solution**:

```python
def fn(nums,k):
  curr = 0
  for i in range(k):
    curr += nums[i]
	
  ans = curr
	
  for i in range(k,len(nums)):
    curr += nums[i] - nums[i-k]
		ans = max(ans,curr)
	
	return ans
```

###### Complexity ➡️

- Time :O(n)
- Space :O(1)

**Q8**:Template for best valid subarray

Longest Subarray with Sum at Most K

Given an array of positive integers `nums` and an integer `k`, find the length of the longest subarray whose sum is less than or equal to `k`.

Example:

`k = 8` , `nums = [3,1,2,7,4,2,1,1,5]`, Output : `4` 

Question Link ➡️ [Longest Subarray with Sum at Most K](https://www.geeksforgeeks.org/problems/max-sum-subarray-of-size-k5313/1)

**Solution**:

```python
def find_length(nums, k):
    # curr is the current sum of the window
    left = 0
    curr = 0
    ans = 0
    for right in range(len(nums)):
        curr += nums[right]
        while curr > k:
            curr -= nums[left]
            left += 1
        ans = max(ans, right - left + 1)
    
    return ans

```

Time :O(n)

Space :O(1)

**Q9**: Template for number of valid subarrays

You are given an array of integers `nums` and an integer `k`.

Return the number of contiguous subarrays where the **product** of all the elements in the **subarray** is **strictly less** than `k`.

**Example :**

```
Input:nums = [10, 5, 2, 6]k = 100
Output: 8
Explanation: The 8 subarrays that have product less than 100 are:
[10], [5], [2], [6], [10, 5], [5, 2], [2, 6], [5, 2, 6]
Note that [10, 5, 2] is not included as the product of 100 is not strictly less than k.
```

Question Link ➡️ [Subarray Product Less than K](https://leetcode.com/problems/subarray-product-less-than-k/)



**Solution**:

```python
def numSubarrayProductLessThanK(self, nums: list[int], k: int) -> int:

        if k <=1:
            return 0
        left = 0 
        curr = 1 
        ans = 0 

        for right in range(len(nums)):
            curr *= nums[right]

            while curr>= k :
                curr //= nums[left]
                left += 1
            ans += right - left + 1
        return ans
```

