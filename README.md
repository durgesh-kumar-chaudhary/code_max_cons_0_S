# code_max_cons_0_S
code_max_cons_0_S

def max_con_0S(nums): #find out largest consecutive of 0S
    count=0
    max_count=0
    for i in nums:
        if i==0:
            count+=1
            max_count=max(max_count,count)
        else:
            count=0
    return max_count
nums=[1,0,0,1,1,1,0]
print(max_con_0S(nums))

