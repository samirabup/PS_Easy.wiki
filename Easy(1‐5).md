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
```