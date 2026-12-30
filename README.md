nums = [2, 3, 2, 5, 3, 2, 7, 5]
freq = {}

for num in nums:
    if num in freq:
        print( True)
    else:
        freq[num] = 1
print(False)
    
