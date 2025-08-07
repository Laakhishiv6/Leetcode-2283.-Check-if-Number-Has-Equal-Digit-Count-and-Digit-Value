# Leetcode-2283.-Check-if-Number-Has-Equal-Digit-Count-and-Digit-Value
# Description
Given a string num representing a number, return true if for every index i, the digit i appears num[i] times in num.
Otherwise, return false.
# Solution
We count how many times each digit 0-9 appears using a fixed-size array freq[10].

Then, we check if the count of digit i is equal to the number at position i in the string (i.e., num[i]).

If any mismatch is found, return false. If all are valid, return true.

Example:

Input: num = "1210"

Output: true

Explanation:

- Index 0 → num[0] = '1' → digit '0' should appear 1 time 
- 
- Index 1 → num[1] = '2' → digit '1' should appear 2 times 
- 
- Index 2 → num[2] = '1' → digit '2' should appear 1 time 
- 
- Index 3 → num[3] = '0' → digit '3' should appear 0 times
# Algorithm
1. Initialize an array freq[10] to store the frequency of digits 0 to 9.
2. Loop through each character c in num:
3. Convert it to an integer and increment the corresponding count in freq.
4. Loop from i = 0 to num.size():
5. Check if freq[i] is equal to num[i] - '0'
6. If not equal, return false.
7. If all positions are valid, return true.
# Code

class Solution {
public:

    bool digitCount(string num) {
        int freq[10]={0};
        for(char c:num){
            freq[c]++;
        }
        for(int i=0;i<num.size();i++){
            if(freq[i]!=i){
                return false;
            }
        }
        return true;
    }
};
# Complexity
Time Complexity: O(n)

One pass to count digits → O(n)

One pass to compare → O(n)

Space Complexity: O(1)

Frequency array size is fixed (10), so constant space.
