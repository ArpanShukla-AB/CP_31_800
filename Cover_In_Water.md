N = s = s1 s2 s3 s4 ... sn
'.'=> empty 
'#' => blocked water
s = ...##.#..##

1.I can fill water cell with water
2. If  have some cell filled with water then i can move it to empty

w   .  w
i-1. i i+1 middle one ois automatically filled with water.

Arg = > If i have 3 continous empty cells answer is 2 else answer is count of all empty cells

i-1 } -=> with water 2 times operation 1 
i+1 }