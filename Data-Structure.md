# Linked List 
Linear data structure, where new node can be added, removed dynamically. (slow traversal in comparison of array).

Every Node of Linked List has an element of any data type or container with the reference of next, previous or any random node.

## Generic Node
Node in C

`
struct ListNode
{
    int val;
    ListNode *next;
    ListNode *prev;
    ListNode *random;
};
`

Node in C++

`
struct ListNode
{
    int val;
    ListNode *next;
    ListNode *prev;
    ListNode *random;
    ListNode(int x) : val(x), next(NULL), prev(NULL), random(NULL) {}
};
`

Singly link list : Node with element and reference field to link to the next node.

Doubly link list : Node with element and reference field to link to the next and previous node.

