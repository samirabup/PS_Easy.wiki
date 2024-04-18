 # 242: Valid Anagram

[242. Valid Anagram](https://leetcode.com/problems/valid-anagram/)

```kotlin
/**
 * 242: Valid Anagram
 * Given two string s and t, return true if s is valid anagram of t otherwise false.
 * s = anagram
 * t = nagaram
 * Output=true
 */
fun isAnagram(s: String, t: String): Boolean {
    val charCount = mutableMapOf<Char, Int>()

    // Count occurrences of characters in both strings
    for (char in s) {
        charCount[char] = charCount.getOrDefault(char, 0) +1
    }
    for (char in t){
        charCount[char] = charCount.getOrDefault(char, 0) -1

        if (charCount[char]!! <0){
            return false
        }
    }

    // Check if all character counts are zero
    return charCount.all { it.value == 0 }
}

/**
*AnotherSolution
*/
fun isAnagram(s: String, t: String): Boolean {

    // Check if lengths of strings are different
    if (s.length != t.length) {
        return false
    }
   // Create an array to count character occurrences
    val charCount = IntArray(26) // Assuming only lowercase English letters
    for (char in s) {
        charCount[char - 'a']++
    }
    for (char in t) {
        charCount[char - 'a']--
        // If a character count becomes negative, it means t contains a character not present in s
        if (charCount[char - 'a'] < 0) {
            return false
        }
    }

    // Check if all character counts are zero
    return charCount.all { it == 0 }
}

/**
*AnotherSolution
*/
fun isAnagram(s: String, t: String): Boolean {
    // If lengths are not equal, they can't be anagrams
    if (s.length != t.length) return false

    val charArrayS = s.lowercase().toCharArray().sortedArray()
    val charArrayT = t.lowercase().toCharArray().sortedArray()

    return charArrayS.contentEquals(charArrayT)
}
```
# 1.Two Sum
[1. Two Sum](https://leetcode.com/problems/two-sum/)

```kotlin
/**
 * 1. Two Sum - Input array is not sorted
 */
fun twoSum(nums: IntArray, target: Int): IntArray {
    val map = HashMap<Int, Int>()

    for (i in nums.indices) {
        val complement = target - nums[i]
        if (map.containsKey(complement)) {
            return intArrayOf(map[complement]!!, i)
        }
        map[nums[i]] = i
    }

    throw IllegalArgumentException("No two sum solution")
}
```


# 167.Two Sum II

[167. Two Sum II - Input Array Is Sorted](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)
```kotlin

/**
 * 167:TwoSum-2-input array is sorted
 * Given int ascending ordered array and a target.
 * We have to find the two number's index which are the sum.
 * Assuming only one answer is available.Index count from 1.
 * array = [2,7,11,15]
 * target =9
 * Output = (1,2)
*/

fun twoSum2( numbers : IntArray, target : Int) : IntArray {
    var left = 0
    var right = numbers.size - 1

    while (left<right){
        var sum = numbers[left]+numbers[right]
        when{
            sum == target -> return intArrayOf(left+1, right+1)
            sum < target -> left++
            sum > target -> right--
        }
    }
    throw IllegalArgumentException("NO TWO SUM SOLUTION")
}
```

# 53.Maximum Subarray

[53. Maximum Subarray](https://leetcode.com/problems/maximum-subarray/)

```kotlin


/**
 * 53:Maximum Subarray
 * Given an int array nums, find the contiguous subarray,
 * (containing at least one number) which has the largest sum and return it's sum.
 * nums = [-2,1,-3,4,-1,2,1,-5,4]
 * output = 6
 * Explanation:[4,-1,2,1] has the maximum sum 6
 */
fun maxSubArray(nums: IntArray): Int {
    var maxSum = nums[0]
    var currentSum = nums[0]

    for(i in 1 until nums.size){
        currentSum = maxOf(nums[i], currentSum+nums[i])
        maxSum = maxOf(maxSum, currentSum)
    }
    return maxSum
}
```
# 198:House Robber

[198. House Robber](https://leetcode.com/problems/house-robber/)

```kotlin
/**
 * 198:House Robber
 * given an array representing the amount of money in each house along a street.
 * You can't rob two adjacent houses due to security alarms.
 * The task is to determine the maximum amount of money you can rob without alerting the police.
 *  nums = intArrayOf(2, 7, 9, 3, 1)
 *  output = 12
 *  can rob at (2,9,1)
 */
fun rob(nums: IntArray): Int {
    var prevMax = 0
    var currMax = 0

    for(num in nums){
        val temp = currMax
        currMax = maxOf(prevMax + num , currMax)
        prevMax = temp
    }

    return currMax
}
```

# Implementation of these 5 solution:

```kotlin
fun main() {
    //Valid Anagram
    val s = "anagram"
    val t = "nagaram"
    println("Are \"$s\" and \"$t\" valid anagrams? ${isAnagram(s, t)}") // Output: true

    //two sum
    val nums = intArrayOf(2, 7, 11, 15)
    val target = 9
    val result = twoSum(nums, target)
    println("Indices of the two numbers that add up to $target: ${result.joinToString()}")


    //198:House Robber
    //val nums = intArrayOf(2, 7,1,7)
    println("Maximum amount of money that can be robbed: ${rob1(nums)}")


    //21:  Merge two linked list which are ordered
    var l1 = ListNode(1)
    l1.next = ListNode(3)
    l1.next!!.next = ListNode(4)

    var l2 = ListNode(1)
    l2.next = ListNode(2)
    l2.next!!.next = ListNode(4)

    printLinkedListV1(mergeTwoLists(listNode1 = l1, listNode2= l2))
}
```