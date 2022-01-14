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

***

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

### Singly link list : 
Node with element and reference field to link to the next node.
* Add node at the head:
* Add node at an index:
* Add node at the end:
* Delete node from the front :
* Delete node from the index :
* Delete node from the end :

`class MyLinkedList {
private:
    int val;
    int len;
    MyLinkedList *head = NULL;
    MyLinkedList *next;    
public:
    MyLinkedList() {
      len = 0;
      next = NULL;
    }
    
    MyLinkedList(int num){
      val = num;
      next = NULL;      
    }
    
    int get(int index) {
        if(index < 0  || index > len-1)
        {
            return -1;
        }
        int count = 0 ;
        MyLinkedList *cursor = head;
        while(cursor)
        {
            if(count == index)
            {
                return cursor->val;
            }
            count++;
            cursor = cursor->next;
        }
        return -1;
    }
    
    void addAtHead(int val) {
      MyLinkedList *node = new MyLinkedList(val);

      node->next = head;
      head = node;
      len++;   
    }
    
    void addAtTail(int val) {
      if(len == 0)
      {
        addAtHead(val);
      }
      else{
        MyLinkedList *node = new MyLinkedList(val);

        MyLinkedList *cursor = head;
        while(cursor->next)
        {
          cursor = cursor->next;
        }
        node->next = cursor->next;
        cursor->next = node;
        len++;
      }
    
    }
    
    void addAtIndex(int index, int val) {
      if(index < 0 || index > len)
      {
        return;
      }
      else if (index == 0)
      {
            addAtHead(val);
      }
      else if (index == len)
      {
            addAtTail(val);
      }
      else{
            MyLinkedList *cursor = head;
            int count = 0 ;
            while(cursor)
            {
                if(count == index - 1)
                {
                    break;
                }
                count++;
                cursor = cursor->next;
            }
            MyLinkedList *node = new MyLinkedList(val);
            node->next = cursor->next;
            cursor->next = node;
            len++;
      }
      
    }
    
    void deleteAtIndex(int index) {
      if(index < 0 || index > len - 1){
        return ;
      }
      else if(index == 0)
      {
        MyLinkedList *temp;
        temp = head;
        head = head->next;
        delete temp;
        len--;
      }
      else if(index == len-1){
          MyLinkedList *prev = head;
          MyLinkedList *cursor = head;
          while ( cursor->next )
          {
              prev = cursor;
              cursor = cursor->next;    
          }
          MyLinkedList * tmp = cursor;
          prev->next = NULL;
          delete tmp;
          len--;
      }
      else{
        MyLinkedList *cursor = head;
        int count  = 0;
      
        while(cursor)
        {
          if(count == index - 1)
          {
            break;
          }
          cursor = cursor->next;
          count++;
        }
        MyLinkedList *temp = cursor->next;
        cursor->next = cursor->next->next;
        delete temp;
        len--;
      }        
    }};
`
### Two-Pointer in Linked List
Two pointer technique is very useful in certain algorithm where we need to check cycle in list.

![](file:///Users/chauhan/Desktop/Screenshot%202022-01-14%20at%2012.58.54%20PM.png)