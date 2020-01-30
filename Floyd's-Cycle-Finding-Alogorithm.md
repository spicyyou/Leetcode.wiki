# Floyd's Cycle-Finding Alogorithm
* 포인터 알고리즘으로 다른 스피드로 이동시키는 것을 말한다.
* 토끼가 먼저 출발하면 토끼는 거북이와 다시 만난다. 그렇다면 이는 순환 구조를 가졌다고도 설명한다. 이때 토끼는 거북의 속도보다 2배 빠르다고 가정한다.
* 주로 cycle을 detection할 때 사용
* O(1)의 space complexity

```c
//LeetCode 287
//단방향 링크드리스트의 사이클을 판별하는 함수이다.
//다른방법으로는 hash table이 있다. 하지만 공간복잡도가 O(n)이다.
bool hasCycle(ListNode *head) {
        if(head==NULL ||head->next==NULL){
            return false;
        }
        ListNode* fast=head->next;
        ListNode* slow=head;
        while(slow!=fast){
            if(fast==NULL||fast->next==NULL){
                return false;
            }
            slow=slow->next;
            fast=fast->next->next;
        }
        return true;
    }
```
