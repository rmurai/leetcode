## Step 1
ハッシュマップの使いどころがわからず、とりあえずハッシュマップは使わないが正しそうな以下のプログラムを書いてみたところ、通った。
```python
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        length = len(nums)
        for i in range(length):
            candidate = nums[i]
            the_other_candidate = target - candidate
            for j in range(i + 1, length):
                if nums[j] == the_other_candidate:
                    return [i, j]
```

## Step 2
LeetCodeの解答や他の参加者の方の解答を見て、ハッシュマップ（辞書）を使う方針で書き直したのが下記。
```python
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        num2index = {}
        for i, num in enumerate(nums):
            complement = target - num
            if complement in num2index:
                return [num2index[complement], i]
            num2index[num] = i
        raise ValueError("No solution found.")
```

## Step 3
Step 2のコードの、例外を投げる部分を含めるのを忘れて、下記を3度書いた。
```python
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        num2index = {}
        for i, num in enumerate(nums):
            complement = target - num
            if complement in num2index:
                return [num2index[complement], i]
            num2index[num] = i
```

