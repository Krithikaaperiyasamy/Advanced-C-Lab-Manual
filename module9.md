EXP NO:11 C PROGRAM TO DISPLAY STACK ELEMENTS USING AN ARRAY.

Aim:
To write a C program to display stack elements using an array.
Algorithm:
1.	Include Necessary Header Files
2.	Declare Global Variables
3.	Define the Display Function
4.	Main Function (or Other Relevant Code)
5.	Initialize the stack and top as needed.
6.	Perform stack operations (push, pop, etc.).
7.	Use the display function to visualize the stack's contents
 
Program:

```
#include <stdio.h>
#define SIZE 5

int stack[SIZE], top = -1;

void display()
{
    int i;

    if (top == -1)
    {
        printf("Stack is empty");
    }
    else
    {
        printf("Stack elements are:\n");

        for (i = top; i >= 0; i--)
            printf("%d\n", stack[i]);
    }
}

int main()
{
    int choice, value;

    while (1)
    {
        printf("\n1.Push\n2.Pop\n3.Display\n4.Exit\n");
        printf("Enter choice: ");
        scanf("%d", &choice);

        switch (choice)
        {
            case 1:
                if (top == SIZE - 1)
                    printf("Stack Overflow\n");
                else
                {
                    printf("Enter value: ");
                    scanf("%d", &value);
                    stack[++top] = value;
                }
                break;

            case 2:
                if (top == -1)
                    printf("Stack Underflow\n");
                else
                    printf("Deleted element: %d\n", stack[top--]);
                break;

            case 3:
                display();
                break;

            case 4:
                return 0;

            default:
                printf("Invalid choice\n");
        }
    }
}
```
Output:

<img width="658" height="710" alt="image" src="https://github.com/user-attachments/assets/de8acce4-5376-43ce-9ef3-59bc21fb4006" />




Result:
Thus, the program to display stack elements using an array is verified successfully.
 

EXP NO:12  PROGRAM TO PUSH THE GIVEN ELEMENT IN TO A STACK USING ARRAY.
Aim:
To create a C program to push the given element in to a stack using array.
Algorithm:
1.	Declare global variables for the stack size, top index, and the stack itself.
2.	Define the push function to add a floating-point number to the stack.
3.	Initialize the stack size, top index, and the stack itself.
4.	Call the push function as needed.
 
Program:

```
#include <stdio.h>
#define SIZE 5

float stack[SIZE];
int top = -1;

void push(float value)
{
    if (top == SIZE - 1)
    {
        printf("Stack Overflow\n");
    }
    else
    {
        stack[++top] = value;
        printf("Element pushed successfully\n");
    }
}

int main()
{
    float value;

    printf("Enter element to push: ");
    scanf("%f", &value);

    push(value);

    return 0;
}
```
Output:

<img width="465" height="95" alt="image" src="https://github.com/user-attachments/assets/55da0fbf-3a23-4ae7-98b6-bbba0eb5a6c4" />




Result:
Thus, the program to push the given element in to a stack using array is verified successfully


 
EXP NO:13 C PROGRAM TO DISPLAY QUEUE ELEMENTS USING ARRAY.
Aim:
To write a C program to display queue elements using array

Algorithm:
1.	Declare global variables for the queue, rear, front, and iteration.
2.	Define the display function to print the elements of the queue.
3.	Initialize the queue, rear, and front as needed.
4.	Call the display function and perform other queue operations as needed.
 
Program:

```
#include <stdio.h>
#define SIZE 5

int queue[SIZE], front = -1, rear = -1;

void display()
{
    int i;

    if (front == -1)
    {
        printf("Queue is empty");
    }
    else
    {
        printf("Queue elements are:\n");

        for (i = front; i <= rear; i++)
            printf("%d\n", queue[i]);
    }
}

int main()
{
    int i;

    printf("Enter 5 queue elements:\n");

    for (i = 0; i < SIZE; i++)
    {
        scanf("%d", &queue[i]);
        if (i == 0)
            front = 0;
        rear++;
    }

    display();

    return 0;
}
```

Output:

<img width="407" height="257" alt="image" src="https://github.com/user-attachments/assets/a32987c8-90e6-499b-aada-ea809cfe543b" />



Result:
Thus, the program to display queue elements using array is verified successfully.


 
EXP NO:14 C PROGRAM TO INSERT ELEMENTS IN QUEUE USING ARRAY.
Aim:
To write a C program to insert elements in queue using array.

Algorithm:
1.	Declare global variables for the size, rear, front, and the queue itself.
2.	Define the enqueue function to add a float to the queue.
3.	Initialize the rear, front, and size of the queue as needed.
4.	Call the enqueue function as needed.

Program:

```
#include <stdio.h>
#define SIZE 5

float queue[SIZE];
int front = -1, rear = -1;

void enqueue(float value)
{
    if (rear == SIZE - 1)
    {
        printf("Queue is full\n");
    }
    else
    {
        if (front == -1)
            front = 0;

        queue[++rear] = value;
        printf("Element inserted successfully\n");
    }
}

int main()
{
    float value;

    printf("Enter element to insert: ");
    scanf("%f", &value);

    enqueue(value);

    return 0;
}
```

Output:

<img width="376" height="76" alt="image" src="https://github.com/user-attachments/assets/de1a89fc-9f26-4360-b9d4-9c48735b1d69" />


Result:
Thus, the program to insert elements in queue using array is verified successfully.



 
EXP NO:15 C FUNCTION TO DELETE ELEMENTS IN QUEUE USING ARRAY



Aim:

To create a function in C that deletes an element from a queue implemented using an array.

Algorithm:

1.	Check if the Queue is Empty
o	If the front pointer is -1, it means the queue is empty, and there are no elements to delete. Print a message indicating that the queue is empty.
2.	Delete the Front Element
o	If the queue is not empty, the element at the front index is deleted.
o	Increment the front pointer by 1 to remove the element and point to the next element in the queue.
3.	Check if the Queue Becomes Empty After Deletion:
o	After deletion, check if the front pointer has passed the rear pointer (front > rear). If this is true, reset both front and rear to -1, indicating that the queue is now empty.
4.	End the Function.



Program:

```
#include <stdio.h>
#define SIZE 5

int queue[SIZE], front = -1, rear = -1;

void dequeue()
{
    if (front == -1)
    {
        printf("Queue is empty");
    }
    else
    {
        printf("Deleted element: %d\n", queue[front]);
        front++;

        if (front > rear)
        {
            front = rear = -1;
        }
    }
}

int main()
{
    int i;

    printf("Enter 5 elements:\n");

    for (i = 0; i < SIZE; i++)
    {
        scanf("%d", &queue[i]);

        if (i == 0)
            front = 0;

        rear++;
    }

    dequeue();

    return 0;
}
```

Output:

<img width="365" height="135" alt="image" src="https://github.com/user-attachments/assets/d3419111-e22b-49d6-b01b-5574a1b89bd6" />



Result:
Thus, the function that deletes an element from a queue implemented using an array is verified successfully.
