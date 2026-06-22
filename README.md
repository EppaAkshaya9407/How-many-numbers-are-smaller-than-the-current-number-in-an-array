# How-many-numbers-are-smaller-than-the-current-number-in-an-array
nums=list(map(int,input("Enter numbers:").split()))
n=len(nums)
result=[]
for i in range(n):
    count=0
    for j in range(n):
        if j!=i and nums[j]<nums[i]:
            count+=1
    result.append(count)
print("Output:",result)
