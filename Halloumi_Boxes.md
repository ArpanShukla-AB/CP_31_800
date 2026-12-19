a = {a0 , a1 , a2 , a3 , ... , an-1} is an array of n integers. We need to find the maximum sum of any
subarray of size = x
x <= k should be considered for the problem. The goal is to find the maximum sum of any subarray of size x that does not exceed k.

subarray = {a1 , a2 , a3}

reverse_subarray = {a3 , a2 , a1}

non_decreasing_subarray = {a1 , a2 , a3} where a1 <= a2 <= a3 increasing order.


case1: a = {6,4,2,1}
subarray = {6,4,2,1}
reverse_subarray = {1,2,4,6} 


yes

if k = 2 i have the power to make any element move from pos to desired position.

