Welcome to the PS_Easy wiki!
```kotlin

/**
 * 496. Next Greater Element I
 */
fun nextGreaterElement(nums1: IntArray, nums2: IntArray): IntArray {
    val nextGreaterMap = mutableMapOf<Int, Int>()
    val stack = mutableListOf<Int>()

    // Populate map with next greater elements for nums2
    for (num in nums2) {
        while (stack.isNotEmpty() && num > stack.last()) {
            nextGreaterMap[stack.removeAt(stack.lastIndex)] = num
        }
        stack.add(num)
    }

    // Remaining elements in stack have no greater element
    for (num in stack) {
        nextGreaterMap[num] = -1
    }

    // Populate result array with next greater elements for nums1
    val result = IntArray(nums1.size) { nextGreaterMap[nums1[it]]!! }

    return result
}
```