## ❓ Problem statement ([LeetCode](https://leetcode.com/problems/daily-temperatures/))
Given an array of integers `temperatures` represents the daily temperatures, return an array `answer` such that `answer[i]` is the number of days you have to wait after the `i`th day to get a warmer temperature. If there is no future day for which this is possible, keep `answer[i] == 0` instead.

## 🤔 Think
What is the minimum and maximum size of the `temperatures` array?
> 1 <= temperatures.length <= 10<sup>5</sup> (From constraints)

What is the minimum and maximum value of temperature?
> 30 <= temperatures[i] <= 100 (From constraints)

## 🧩 Examples
Example 1:

```
Input: temperatures = [73,74,75,71,69,72,76,73]
Output: [1,1,4,2,1,1,0,0]
```

Example 2:

```
Input: temperatures = [30,40,50,60]
Output: [1,1,1,0]
```

Example 3:

```
Input: temperatures = [30,60,90]
Output: [1,1,0]
```

## 🚀 Deep dive
Let's think about the brute force solution.

We look at temperatures on every `i`th day i.e. `temperatures[i]`, in the given array `temperatures`, and scan the remaining temperature values for `j`th day such that `i < j < temperatures.length` and `temperatures[i] < temperatures[j]`. 

If there exists a value of `j` that satisfies the above condition, then the answer for the `i`th day will simply be the number of days between `i` and `j` i.e. `answer[i] = j - i`. If not, the answer will be `0` as instructed in the problem description.

Lets write the code for this.

```java
class Solution {
    public int[] dailyTemperatures(int[] temperatures) {
        int[] answer = new int[temperatures.length];
        for (int i = 0; i < temperatures.length; i++) {
            for (int j = i + 1; j < temperatures.length; j++) {
                if (temperatures[i] >= temperatures[j]) {
                    // The temperature on the jth day is not higher than that on the ith day.
                    // So, we continue with the next iteration of the inner loop.
                    continue;
                }
                // We found the jth day with a higher temperature than the ith day.
                // So, we update the answer and exit the inner loop here.
                answer[i] = j - i;
                break;
            }
        }
        return answer;
    }
}
```

Yay! Now lets analyze the time and space complexity of this brute force solution.

* **Time complexity:** For each day, we scan all the following days to find the next warmer temperature. This results in a nested loop where the outer loop runs `N` times and the inner loop, in the worst case, also runs up to `N` times. Hence, the overall time complexity is **O(N<sup>2</sup>)**.
* **Space complexity:** Since we are only using the loop variables `i` and `j`, which do not change with the input size, the space complexity will be **O(1)**, i.e., constant space.

Now, can we solve this in better than **O(N<sup>2</sup>)** time complexity?

Let's think about it differently. Imagine that each time the weather gets colder, we put on a layer of jacket, and each time the weather gets warmer, we start taking of the jackets until it's no longer warm enough to remove more. Notice that whenever we put on a layer of jacket, we put it on "top" of the previous layers. We can only take off the jacket that's on the "top". 

Do you notice the LIFO (Last-in first-out) pattern here? Which data structure follows the LIFO access pattern? Yes, that's a stack!

Great! Now we can use the same principle to solve this problem efficiently. We maintain a stack to store the index of the temperature values. 

We loop through each index of the `temperatures` array. For every index `i`, 
- If the temperature at `i` is lower than or equal to the temperature at the index on the top of the stack (or if the stack is empty), we push `i` onto the stack (i.e. we put on a layer of jacket). 
- If the temperature at `i` is higher than the temperature at the index on the top of the stack (say `j`), we pop `j` from the stack top (i.e. we take off the jacket that's on the top). In this case, we set the answer for `j` as the difference between the index `i` and `j` i.e. `answer[j] = i - j`.

Now let's implement this solution.

```java
class Solution {
    public int[] dailyTemperatures(int[] temperatures) {
        int[] ans = new int[temperatures.length];
        Stack<Integer> stack = new Stack<>();

        for (int i = 0; i < temperatures.length; i++) {
            // Take off the jacket layers until its not warm enough
            while (!stack.isEmpty() && temperatures[stack.peek()] < temperatures[i]) {
                // Save the answer
                ans[stack.peek()] = i - stack.pop();
            }
            // Put on the a layer of jacket
            stack.push(i);
        }

        return ans;
    }
}
```

Woah, we did it! Now let's analyze the time and space complexity of this optimized solution.

* **Time complexity:** We are looping through the array once using the `for` loop, which is **O(N)**. Each temperature value is pushed and popped from the stack at most once, so the inner `while` loop runs at most `N` times as well, which is also **O(N)**. Therefore, the overall time complexity is **O(2N)**, which simplifies to **O(N)**.
* **Space complexity:** We use a stack to store indices. In the worst case, it can store up to `N` values. Hence, the space complexity is **O(N)**.

> Note: We can also solve this problem without a stack, using the same principle, to achieve **O(1)** space complexity while maintaining **O(N)** time complexity. I'll encourage you to implement the solution!