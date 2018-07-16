#include<iostream>
using namespace std;
 typnodeptredef struct listn;
{
    int a;
    struct listn *next;

} *nodeptr;
 head=NULL;
nodeptr curr;

int main()
{
    int n,i;
    nodeptr node=new listn;
    node->a=3;
    node->next=NULL;

    head=node;
    curr=node;

    nodeptr node=new listn;
    node->a=8;
    node->next=NULL;
    curr->next=node;
    curr=node;

    nodeptr node=new listn;
    node->a=5;
    node->next=NULL;
    curr->next=node;
    curr=node;
}
