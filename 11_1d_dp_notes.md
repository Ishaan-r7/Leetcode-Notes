# 1-D Dynamic Programming — Python Revision Notes

Core idea: DP is recursion where the same sub-question gets asked many times. Cache the answers (memo), then optionally turn the recursion into a loop (tabulation). Every problem goes **recursion → memo → tabulation**, always in the same direction.

```text
Ask "what is the answer from index i to the end?"     -> dfs(i)
List the choices at i                                  -> take 1 step / take 2 / rob / skip / cut 1 digit / cut 2
Combine the choices                                    -> add (count ways), min / max (best), or (possible?)
Same i reached by different paths                      -> overlapping subproblems -> memo
```

---

# 1. The Pattern (use it for every problem)

## 1.1 Forward direction
```text
dfs(i) = answer for the input from index i to the end
base   = i == n (nothing left)  -> the "empty" answer (0 for sum/max/min, 1 for counting ways)
call   = dfs(0)
memo   = dict keyed by i
tab    = dp[i] means EXACTLY dfs(i); loop i from n-1 DOWN to 0; answer dp[0]
```
If the recursion moves forward (i -> i+1, i+2), tabulation reads `dp[i+1]`, `dp[i+2]` and loops **downward**. Never mix directions.

## 1.2 Checklist
```text
1 State       one English sentence: what does dfs(i) mean?
2 Base        answer when nothing is left; any dead ends (a '0', overshooting the top)?
3 Recurrence  the choices at i, and how to combine them
4 Order       forward recursion -> tab loop n-1 .. 0
5 Answer      dfs(0) / dp[0]   (min(dp[0], dp[1]) if you may start at 0 or 1)
6 Space       only at the very end, optionally shrink dp to a few variables
```

## 1.3 Three versions, same skeleton (Climbing Stairs shape)
```python
# 1) recursion
def dfs(i):
    if i == n: return 1
    if i > n:  return 0
    return dfs(i + 1) + dfs(i + 2)

# 2) memo: add a dict, check at the top, store before returning
memo = {}
def dfs(i):
    if i == n: return 1
    if i > n:  return 0
    if i in memo: return memo[i]
    memo[i] = dfs(i + 1) + dfs(i + 2)
    return memo[i]

# 3) tabulation: dp[i] == dfs(i); base values first, then loop downward
dp = [0] * (n + 2)
dp[n] = 1
for i in range(n - 1, -1, -1):
    dp[i] = dp[i + 1] + dp[i + 2]
return dp[0]
```
Line mapping: base case = the initial `dp` values; the `return` expression = the `dp[i] = ...` line; the recursive calls = reads of `dp[i+1]`, `dp[i+2]`.

## 1.4 Table size = number of states
```text
states i = 0 .. n-1                          -> n
+ the "past the end" state (the base case)   -> n + 1
+ recurrence reads dp[i+2] with no guard     -> n + 2   (reading dp[n+1] must not crash)
```
```text
House Robber, Climbing, Min Cost : read dp[i+2] always       -> [0] * (n + 2)
Decode Ways : reads dp[i+2] only when i + 1 < n (so i+2 <= n)  -> [0] * (n + 1)
```

## 1.5 Reading a recursive line (what confused me)
`res = dfs(i + 1)` **pauses** the current call until the deeper call returns a number. The lines below it run on the way back up. So the `if` under it is not skipped; it runs after the first branch has finished.

Analogy: `dfs(i)` is a person standing at position `i` who must answer "how many ways from here to the end?" They cut off a first chunk, hand the leftover to a friend standing where the leftover starts, and add up the friends' answers.

## 1.6 Rules to remember
```text
A recursive function that returns a value needs `return dfs(0)` at the top level (forgetting it returns None).
`return i == n` works (True == 1, False == 0) but write the bases out: if i == n: return 1 / if i > n: return 0.
Overlapping subproblems -> memo turns O(2^n) into O(n).
Python recursion limit is ~1000: depth-n recursion at n ~ 1000 can raise RecursionError; tabulation has no such limit.
Complexity = (number of states) x (work per state).
```

## 1.7 Backward ("count") version, for reference only
`dp[i]` = answer for the first `i` items, uses `nums[i-1]`, answer is `dp[n]`. Fine, but it does not match the forward recursion, so we do not use it.

---

# 2. Climbing Stairs (LC 70)

State: `dfs(i)` = ways to reach step `n` standing on step `i`.
Base: `i == n` -> 1 (landed exactly). `i > n` -> 0 (overshot).
Recurrence: take 1 step or 2 steps, add.

```python
# recursion  O(2^n)
def climbStairs(self, n):
    def dfs(i):
        if i == n: return 1
        if i > n:  return 0
        return dfs(i + 1) + dfs(i + 2)
    return dfs(0)
```
```python
# memo  O(n)
def climbStairs(self, n):
    memo = {}
    def dfs(i):
        if i == n: return 1
        if i > n:  return 0
        if i in memo: return memo[i]
        memo[i] = dfs(i + 1) + dfs(i + 2)
        return memo[i]
    return dfs(0)
```
```python
# tabulation  O(n) time, O(n) space
def climbStairs(self, n):
    dp = [0] * (n + 2)          # dp[n] = base, dp[n+1] = overshoot (0)
    dp[n] = 1
    for i in range(n - 1, -1, -1):
        dp[i] = dp[i + 1] + dp[i + 2]
    return dp[0]
```
Dry run `n = 3`: `dfs(2) = dfs(3) + dfs(4) = 1 + 0 = 1`, `dfs(1) = dfs(2) + dfs(3) = 2`, `dfs(0) = dfs(1) + dfs(2) = 3`.
Recall: this is Fibonacci. Overshoot needs its own base case because nothing stops the second move.

---

# 3. Min Cost Climbing Stairs (LC 746)

State: `dfs(i)` = min cost to reach the top if I am standing on step `i` and have not paid for it yet.
Base: `i >= n` -> 0 (already past the last step).
Recurrence: pay `cost[i]`, then go 1 or 2 steps; take the cheaper.
Answer: you may start on step 0 **or** step 1 -> `min(dfs(0), dfs(1))`.

```python
# recursion  O(2^n)
def minCostClimbingStairs(self, cost):
    n = len(cost)
    def dfs(i):
        if i >= n: return 0
        return cost[i] + min(dfs(i + 1), dfs(i + 2))
    return min(dfs(0), dfs(1))
```
```python
# memo  O(n)
def minCostClimbingStairs(self, cost):
    n = len(cost)
    memo = {}
    def dfs(i):
        if i >= n: return 0
        if i in memo: return memo[i]
        memo[i] = cost[i] + min(dfs(i + 1), dfs(i + 2))
        return memo[i]
    return min(dfs(0), dfs(1))
```
```python
# tabulation  O(n)
def minCostClimbingStairs(self, cost):
    n = len(cost)
    dp = [0] * (n + 2)          # dp[n], dp[n+1] = 0 (past the end)
    for i in range(n - 1, -1, -1):
        dp[i] = cost[i] + min(dp[i + 1], dp[i + 2])
    return min(dp[0], dp[1])
```
Bug to avoid: a forward recursion with a backward tabulation (`dp[i] = cost[i] + min(dp[i-1], dp[i-2])`) mixes directions. Keep both forward.

---

# 4. House Robber (LC 198)

State: `dfs(i)` = max money from houses `i .. n-1`.
Base: `i >= n` -> 0.
Recurrence: skip house `i` -> `dfs(i+1)`; rob it -> `nums[i] + dfs(i+2)` (the next house is off limits). Take the max.

```python
# recursion  O(2^n)
def rob(self, nums):
    n = len(nums)
    def dfs(i):
        if i >= n: return 0
        return max(dfs(i + 1), nums[i] + dfs(i + 2))
    return dfs(0)
```
```python
# memo  O(n)
def rob(self, nums):
    n = len(nums)
    memo = {}
    def dfs(i):
        if i >= n: return 0
        if i in memo: return memo[i]
        memo[i] = max(dfs(i + 1), nums[i] + dfs(i + 2))
        return memo[i]
    return dfs(0)
```
```python
# tabulation  O(n)
def rob(self, nums):
    n = len(nums)
    dp = [0] * (n + 2)          # n + 2, not n + 1: dp[i+2] is read at i = n-1
    for i in range(n - 1, -1, -1):
        dp[i] = max(dp[i + 1], nums[i] + dp[i + 2])
    return dp[0]
```
Recall: "skip or take, and taking jumps 2". Table is `n + 2` because `dp[i + 2]` is read at the last house.

---

# 5. House Robber II (LC 213)

Houses are in a circle: house 0 and house n-1 are neighbors, so you can't rob both.
Trick: run the **linear** robber twice, once without the last house and once without the first, and take the max. No flag needed.

```python
# memo version  O(n)
def rob(self, nums):
    def line(arr):                       # House Robber I on a list
        n = len(arr)
        memo = {}
        def dfs(i):
            if i >= n: return 0
            if i in memo: return memo[i]
            memo[i] = max(dfs(i + 1), arr[i] + dfs(i + 2))
            return memo[i]
        return dfs(0)
    return max(nums[0], line(nums[1:]), line(nums[:-1]))
```
```python
# tabulation  O(n)
def rob(self, nums):
    def line(arr):
        n = len(arr)
        dp = [0] * (n + 2)
        for i in range(n - 1, -1, -1):
            dp[i] = max(dp[i + 1], arr[i] + dp[i + 2])
        return dp[0]
    return max(nums[0], line(nums[1:]), line(nums[:-1]))
```
`max(nums[0], ...)` handles `len(nums) == 1` (both slices are empty and give 0). A new memo per call to `line` is required, since the two runs use different arrays.
Slicing copies the list (O(n) extra), which is fine here.

---

# 6. Decode Ways (LC 91)

`"226"` -> letters A=1 ... Z=26. Count the ways to split the digits into valid letters.

State: `dfs(i)` = number of ways to decode `s[i:]`.
Base: `i == n` -> 1 (a full decoding was built). `s[i] == '0'` -> 0 (no letter starts with 0).
Recurrence, two piles that never overlap, then add:
```text
res  = dfs(i + 1)                  pile A: first letter is ONE digit, ask how many ways the rest (from i+1) decodes
res += dfs(i + 2)  (if valid)      pile B: first letter is TWO digits (10..26), the rest starts at i+2
```
The argument of `dfs` is the first index you have not used yet, so one digit used -> `i+1`, two digits used -> `i+2`.

```python
# recursion  O(2^n)
def numDecodings(self, s):
    n = len(s)
    def dfs(i):
        if i == n: return 1
        if s[i] == '0': return 0
        res = dfs(i + 1)
        if i + 1 < n and (s[i] == '1' or (s[i] == '2' and s[i + 1] <= '6')):
            res += dfs(i + 2)
        return res
    return dfs(0)
```
```python
# memo  O(n)
def numDecodings(self, s):
    n = len(s)
    memo = {}
    def dfs(i):
        if i == n: return 1
        if s[i] == '0': return 0
        if i in memo: return memo[i]
        res = dfs(i + 1)
        if i + 1 < n and (s[i] == '1' or (s[i] == '2' and s[i + 1] <= '6')):
            res += dfs(i + 2)
        memo[i] = res
        return res
    return dfs(0)
```
```python
# tabulation  O(n)
def numDecodings(self, s):
    n = len(s)
    dp = [0] * (n + 1)          # n + 1: dp[i+2] is only read when i + 1 < n
    dp[n] = 1
    for i in range(n - 1, -1, -1):
        if s[i] == '0':
            dp[i] = 0
            continue
        dp[i] = dp[i + 1]
        if i + 1 < n and (s[i] == '1' or (s[i] == '2' and s[i + 1] <= '6')):
            dp[i] += dp[i + 2]
    return dp[0]
```

Dry run `s = "226"` (idx 0='2', 1='2', 2='6'):
```text
dfs(0) -> res = dfs(1) -> res = dfs(2) -> res = dfs(3) = 1
dfs(2): pair check skipped (last index)           returns 1      ("6")
dfs(1): res = 1; "26" valid -> += dfs(3) = 1      returns 2      (2|6, 26)
dfs(0): res = 2; "22" valid -> += dfs(2) = 1      returns 3      (2|2|6, 2|26, 22|6)
```

Why `dfs(i+2)` and not `res += 1`? Once you use two digits as a letter you don't know how many ways the leftover can be decoded. `"1226"` at i=0: pile B is `12|2|6` and `12|26`, which is 2, not 1. It only looked like +1 in `"226"` because the leftover was tiny. The only way to count the leftover is to ask the same function.

Bugs to avoid:
```text
Forgetting `return dfs(0)` -> returns None.
Checking s[i] <= '6' instead of s[i+1] <= '6': s[i] is already '2' there, so "27", "28", "29" are wrongly accepted.
Condition precedence: `A or B and C` == `A or (B and C)` (and binds tighter). That is what we want;
  `(A or B) and C` would reject "19". Add parentheses so it reads clearly.
Missing the `i + 1 < n` guard -> s[i+1] IndexError on the last digit.
Test the zeros: "10" -> 1 (only 10), "06" -> 0, "100" -> 0, "2101" -> 1.
```
Recall: base `i == n -> 1`, leading `0 -> 0`, always take one digit, take two digits only for 10..26.

---

# 7. Palindromic Substrings (LC 647) and Longest Palindromic Substring (LC 5)

Two questions on the same idea. A palindrome mirrors around its center, so grow outward from every center. There are `2n - 1` centers: `n` odd (`i, i`) and `n - 1` even (`i, i + 1`).

```python
# count every palindromic substring  O(n^2) time, O(1) extra space
def countSubstrings(self, s):
    res = 0
    def expand(l, r):
        count = 0
        while l >= 0 and r < len(s) and s[l] == s[r]:
            count += 1              # every successful step is one new palindrome
            l -= 1
            r += 1
        return count
    for i in range(len(s)):
        res += expand(i, i) + expand(i, i + 1)
    return res
```
```python
# longest palindromic substring  O(n^2) time, O(1) extra space
def longestPalindrome(self, s):
    res = ""
    def expand(l, r):
        while l >= 0 and r < len(s) and s[l] == s[r]:
            l -= 1
            r += 1
        return s[l + 1:r]           # the loop overshoots by one on each side
    for i in range(len(s)):
        res = max(res, expand(i, i), expand(i, i + 1), key=len)
    return res
```

Dry run `s = "babad"`, center `i = 2`, `expand(2, 2)`:
```text
l=2, r=2   b == b  -> step   l=1, r=3
l=1, r=3   a == a  -> step   l=0, r=4
l=0, r=4   b != d  -> STOP
return s[l+1:r] = s[1:4] = "aba"
```
Why `s[l+1:r]` and not `s[l:r]`: the loop only stops after it has already stepped one position too far. `l` points one to the left of the palindrome, so `l + 1` is its real start. `r` is already one past the end, and a slice excludes its end, so `r` is exactly right. If it stopped on `l < 0`, `s[l:r]` would start at `-1` (the last character) and return garbage.

`"cbbd"`: only the even call `expand(1, 2)` finds `"bb"`. That is why both calls are needed.
Ties in `max(..., key=len)` keep the earlier value, which is `res` itself.

Complexity:
```text
Expand around center: 2n-1 centers x up to n steps each = O(n^2) time, O(1) extra space.
Brute force (every i, j, check by slice + reverse): n(n+1)/2 substrings x O(length) check ~ n(n+1)(n+2)/6 = O(n^3).
Nested loops multiply (n x n), they do not add. The hidden cost of slice + reverse + compare is O(length).
A sliding window does not apply: "is a palindrome" is not monotonic when the window grows or shrinks.
Manacher's algorithm does it in O(n) but is not expected in interviews.
```

Optional shared tool (2-D DP, only if asked for a DP table): `isPal(i, j) = s[i] == s[j] and isPal(i+1, j-1)`, base `i >= j -> True`, memo on `(i, j)`.

Palindrome Partitioning (LC 131) is a different pattern: backtracking over cut positions, `for j in range(i, n): if s[i:j+1] is a palindrome: dfs(j + 1, path + [piece])`, O(n * 2^n). See the backtracking notes.

---

# 8. One-Line Pattern Recall

```text
Any DP problem                     -> state sentence, base, recurrence, order, answer, then rec -> memo -> tab
Direction                          -> forward: dfs(i) is "from i to the end", tab loop goes n-1 .. 0, answer dp[0]
Table size                         -> states + 1 for "past the end", + 2 if dp[i+2] is read with no guard
Count ways (Climbing, Decode)      -> add the choices; base i == n -> 1
Best value (Robber, Min Cost)      -> max / min of the choices; base i >= n -> 0
Skip or take (House Robber)        -> max(dfs(i+1), nums[i] + dfs(i+2))
Circular array (Robber II)         -> linear robber on nums[1:] and nums[:-1], take the max (plus nums[0] for n == 1)
Overshoot possible (Climbing)      -> separate base case i > n -> 0
Start on 0 or 1 (Min Cost)         -> answer is min(dp[0], dp[1])
Decode Ways                        -> '0' -> 0; one digit always; two digits only for 10..26; dfs(i+1) + dfs(i+2)
Why dfs(i+2) and not +1            -> the leftover's count is unknown, so ask the function
Palindromic substrings             -> expand around 2n-1 centers; count += 1 per step; longest returns s[l+1:r]
Palindrome partitioning            -> backtracking over cuts, not DP
Recursive call returns a value     -> remember `return dfs(0)`
Line after `res = dfs(i+1)`        -> runs on the way back up, after the deeper call returns
Complexity                         -> states x work per state; O(2^n) -> O(n) with memo
```
