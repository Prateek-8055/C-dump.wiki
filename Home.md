Welcome to the C-dump wiki!
//This was my first program using linked lists where i inserted some elements in the lists//
#include <stdio.h>
#include <stdlib.h>
 
struct node{
    int data;
    struct node *next;
};

struct node *head=NULL;

void printList()
{
    struct node *ptr=head;
    
    while(ptr)
    {
        printf("%d -> ",ptr->data);
        ptr=ptr->next;
    }
    printf("null\n");
}

//insert at beginning
void insert(int data)
{
    struct node *new_node=(struct node*)malloc(sizeof(struct node));
    new_node->data=data;
    new_node->next=head;
    head=new_node;
}

int main()
{
    insert(10);
    insert(5);
    insert(15);
    insert(20);
    
    printList();
    return 0;
}
