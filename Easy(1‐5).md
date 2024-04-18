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
        if(s.length != t.length){
            return false
        }

        val charCount = mutableMapOf<Char, Int>()

        for (char in s) {
            charCount[char] = charCount.getOrDefault(char, 0) +1
        }
        
        for (char in t){
            charCount[char] = charCount.getOrDefault(char, 0) -1

            if (charCount[char]!! <0){
                return false
            }
        }

        return charCount.all { it.value == 0 }
    }
```