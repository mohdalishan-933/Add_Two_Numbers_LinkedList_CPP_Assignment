# Add_Two_Numbers_LinkedList_CPP_Assignment
This repository contains my internship assignment for C++ domain. All programs are written using standard C++ concepts.
#include<iostream>
using namespace std;

struct Node {
    int data;
    Node* next;
    
    Node(int x){
        data = x;
        next = NULL;
    }
};


Node* reverse(Node* head){
    Node* prev = NULL;
    Node* curr = head;
    Node* nxt = NULL;
    
    while(curr){
        nxt = curr->next;
        curr->next = prev;
        prev = curr;
        curr = nxt;
    }
    return prev;
}


Node* addLists(Node* head1, Node* head2){
    
    
    head1 = reverse(head1);
    head2 = reverse(head2);
    
    int carry = 0;
    Node* res = NULL;
    Node* tail = NULL;
    
    
    while(head1 || head2 || carry){
        
        int sum = carry;
        
        if(head1){
            sum += head1->data;
            head1 = head1->next;
        }
        
        if(head2){
            sum += head2->data;
            head2 = head2->next;
        }
        
        carry = sum / 10;
        int digit = sum % 10;
        
        Node* newNode = new Node(digit);
        
        if(!res){
            res = newNode;
            tail = newNode;
        }
        else{
            tail->next = newNode;
            tail = newNode;
        }
    }
    

    res = reverse(res);
    
  
    while(res && res->data == 0){
        res = res->next;
    }
    
    
    if(res == NULL)
        return new Node(0);
        
    return res;
}


void printList(Node* head){
    while(head){
        cout << head->data;
        if(head->next) cout << " -> ";
        head = head->next;
    }
}

int main(){
    
    
    Node* head1 = new Node(1);
    head1->next = new Node(2);
    head1->next->next = new Node(3);
    
   
    Node* head2 = new Node(9);
    head2->next = new Node(9);
    head2->next->next = new Node(9);
    
    Node* ans = addLists(head1, head2);
    
    cout<<"Result: ";
    printList(ans);
}
