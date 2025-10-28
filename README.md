# two-sum_1
find target in dict
class Solution(object):
    def twosum(self,nums, target):
        for i in range (len(nums)):
            for j in range (i+1 , len(nums)):
                if nums [i] + nums [j] == target :
                    return [i , j ]
print (Solution().twosum([3,5,7,9,12],15))
