## Step 1
とりあえず安直に下記を書いてアクセプトされた。
```python
class Solution:
    def intersection(self, nums1: list[int], nums2: list[int]) -> list[int]:
        return list(set(nums1) & set(nums2))
```

## Step 2
&やintersectionを用いない直感的にわかりやすい実装を探して、
https://github.com/officermushroom-dotcom/leetcode_practice/blob/f3e93442b25d132bbe087476f0d5e33304c999ae/0349-intersection-of-two-arrays/step2.py
の二つ目を見つけ、変数名だけ変えて下記のコードを書いた。通ることを確認した。
```python
class Solution:
    def intersection(self, nums1: list[int], nums2: list[int]) -> list[int]:
        if len(nums1) > len(nums2):
            longer_nums = nums1
            shorter_nums = nums2
        else:
            longer_nums = nums2
            shorter_nums = nums1

        shorter_nums_set = set(shorter_nums)
        result = set()

        for num in longer_nums:
            if num in shorter_nums_set:
                result.add(num)
        return list(result)
```
その後、このコードでは共通要素であってlonger_nums内での重複が多い要素があると無駄なaddが必要になり、遅くなるのかもしれないと考えた。そのような場合によさそうと考えたコードが下記。
```python
class Solution:
    def intersection(self, nums1: list[int], nums2: list[int]) -> list[int]:
        if len(nums1) > len(nums2):
            longer_nums = nums1
            shorter_nums = nums2
        else:
            longer_nums = nums2
            shorter_nums = nums1

        shorter_nums_set = set(shorter_nums)
        result = []

        for num in longer_nums:
            if num in shorter_nums_set:
                result.append(num)
                shorter_nums_set.remove(num)
        return list(result)
```

## Step 3
Step 2の一つ目のコードを3回書いた。
