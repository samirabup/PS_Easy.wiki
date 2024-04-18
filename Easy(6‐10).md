# 21. Merge Two Sorted Lists
[21. Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/)

```kotlin
/**
 * 21:  Merge two linked list which are ordered
 */


fun mergeTwoLists(list1: ListNode?, list2: ListNode?): ListNode? {
    val dummy = ListNode(0)
    var current: ListNode? = dummy
    var l1 = list1
    var l2 = list2

    // Iterate over both lists and select nodes in sorted order
    while (l1 != null && l2 != null) {
        if (l1.`val` < l2.`val`) {
            current?.next = l1
            l1 = l1.next
        } else {
            current?.next = l2
            l2 = l2.next
        }
        current = current?.next
    }

    if (l1 != null) current?.next = l1
    if (l2 != null) current?.next = l2

    // Attach remaining nodes, if any
    current?.next = l1 ?: l2

    return dummy.next
    }

/**
 * Print Linked List V1
 */
fun printLinkedListV1(node: ListNode?){
    var current = node
    while (current != null){
        print("${current.`val`}->")
        current = current.next
    }
    println("null")
}

```

# All Five Solution's Test Case

```kotlin
fun main(){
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