```python

class Solution:
    """
    @param: source: source string to be scanned.
    @param: target: target string containing the sequence of characters to match
    @return: a index to the first occurrence of target in source, or -1  if target is not part of source.
    """

    def __init__(self):
        pass

    def strStr(self, source, target):
        # write your code here
        i, j, res = 0, 0, 0

        if target is None or source is None:
            return -1
        elif target == "":
            return 0

        while self.check_index_range(j, i, source, target):
            while self.check_index_range(j, i, source, target) and source[j] != target[i]:
                j += 1

            if self.check_index_range(j, i, source, target) and source[j] == target[i]:
                res = j
                print(res)

            while self.check_index_range(j, i, source, target):
                if source[j] == target[i]:
                    j += 1
                    i += 1
                    print("j = " + str(j) + ",i = " + str(i))
                    if i == len(target):
                        return res
                elif j < len(source):
                    i = 0
                    break
        return -1

    def check_index_range(self, j, i, source, target):
        if j < len(source) and i < len(target):
            return True
        return False
```