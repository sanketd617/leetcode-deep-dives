## ❓ Problem statement ([LeetCode](https://leetcode.com/problems/longest-palindromic-substring/))
Given a string `s`, return the longest palindromic substring in `s`.

## 🤔 Think
What is the minimum and maximum length of `s`?
> 1 <= s.length <= 1000 (From constraints)

## 🧩 Examples
Example 1:
```
Input: s = "babad"
Output: "bab"
Explanation: "aba" is also a valid answer.
```
Example 2:
```
Input: s = "cbbd"
Output: "bb"
```

## 🚀 Deep dive
Let's start with the brute-force approach.

Think about how we can check whether a string is palindrome. We know that for a string to be a palindrome, its first half should be exactly equal to the reverse of its second half. We can simply use two pointers to check this without even reversing the second half, as follows: 

1. We inititialize `left = 0` and `right = length(s) - 1`
2. We compare the characters at the `left` and `right` pointers. 
3. If the characters are not equal, then the string is not a palindrome.
4. Otherwise, we increment the `left` pointer and decrement the `right` pointer.
5. Repeat the steps 2, 3 and 4 until `left < right` i.e. until the first and the second halves are fully compared.

Okay, but our goal is to find the longest palindromic substring of the original string. To do this, we generate all possible substrings using nested `for` loops and keep only the ones that are palindromes. Finally, we select the longest one as the final answer.

Now let's implement this solution.

```java
class Solution {

    public String longestPalindrome(String s) {
        // Initialize the answer to just be the first character.
        String ans = s.substring(0, 1);
        for (int i = 0; i < s.length(); i++) {
            for (int j = i; j < s.length(); j++) {
                // Check if every substring is palindrome
                // and if the substring is longer than the previous value of `ans`, use the substring as the new value of `ans`.
                if (isPalindrome(s, i, j) && ans.length() < j - i + 1) {
                    ans = s.substring(i, j + 1);
                }
            }
        }
        return ans;
    }

    private boolean isPalindrome(String str, int startIndex, int endIndex) {
        int left = startIndex;
        int right = endIndex;

        while (left < right) {
            if (str.charAt(left) != str.charAt(right)) {
                return false;
            }
            left++;
            right--;
        }

        return true;
    }

}
```

Yay! Now let's analyze the time and space complexity of this brute force solution.

* **Time complexity:** The outer `for` loop runs `N` times, the inner `for` loop also runs upto `N` times in the worst case, and the `while` loop for checking if a substring is a palindrome runs upto `N/2` times. Therefore, overall time complexity is `O(N * N * N / 2)`, which simplifies to **O(N<sup>3</sup>)**.
* **Space complexity:** We are only using a constant amount of extra memory for loop variables, so the space complexity is **O(1)**.

Now, can we solve this in better than **O(N<sup>3</sup>)** time complexity?

Let's consider the example `s = "abcdcbd"`. Notice that `bcdcb`, `cdc`, and `d` are all palindromes, with `cdc` being a substring of `bcdcb` and `d` being a substring of `cdc`. Also, observe the repeated work in our brute-force approach, since we process each substring independently.

Can we somehow reuse the results of previously processed substrings? Yes! It can be shown that if a substring is a palindrome, and the characters immediately outside this substring are equal, then we can expand the substring to form a larger palindrome.

For example:
```
abc[d]cbd  ->  ab[cdc]bd  ->  a[bcdcb]d
```

We iterate through each character in the string, treating it as a potential center of a palindrome. For each center, we expand outward to find the longest palindrome and keep track of the overall longest one.

Let's modify our brute-force solution to take advantage of this logic.

```java
class Solution {

    public String longestPalindrome(String s) {
        // Start index of the longest palindrome
        int startIndex = 0;
        // End index of the longest palindrome
        int endIndex = 0;

        for (int center = 0; center < s.length(); center++) {
            // Check for odd-length palindrome (single character center)
            int oddLength = expandAroundCenter(s, center, center);

            // Check for even-length palindrome (two-character center)
            int evenLength = expandAroundCenter(s, center, center + 1);

            // Take the maximum length from odd and even cases
            int maxLength = Math.max(oddLength, evenLength);

            // Update start and end indices if a longer palindrome is found
            if (maxLength > endIndex - startIndex) {
                startIndex = center - (maxLength - 1) / 2;
                endIndex = center + maxLength / 2;
            }
        }

        // Return the longest palindromic substring
        return s.substring(startIndex, endIndex + 1);
    }

    private int expandAroundCenter(String s, int left, int right) {
        while (left >= 0 && right < s.length() && s.charAt(left) == s.charAt(right)) {
            left--;
            right++;
        }
        // Return the length of the longest palindrome found
        return right - left - 1;
    }
}
```

Woah, we did it! Now let's analyze the time and space complexity of this solution.

* **Time complexity:** The `for` loop runs `N` times, and the `while` loop also runs upto `N` times in the worst case. Therefore, overall time complexity is `O(N * N)`, which simplifies to **O(N<sup>2</sup>)**.
* **Space complexity:** We are only using a constant amount of extra memory for loop variables, so the space complexity is still **O(1)**.
