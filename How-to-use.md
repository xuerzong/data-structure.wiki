Welcome to the data-structure wiki!

## Queque

```ts
import { Queue } from '@xuerzong/data-structure';

const queue = new Queue();
 
queue.enqueue(1); // [1]
queue.head;       // 1
queue.len();      // 1

queue.enqueue(2); // [1, 2]
queue.head;       // 1
queue.len();      // 2

queue.dequeue();  // [2]
queue.head;       // 2
queue.len();      // 1
```

## Stack

```ts
import { Stack } from '@xuerzong/data-structure';

const stack = new Stack();

stack.push(1); // [1]
stack.top;     // 1
stack.len();   // 1

stack.push(2); // [1, 2]
stack.top;     // 2
stack.len();   // 2  

stack.pop();   // [1]
stack.top;     // 1
stack.len();   // 1  
```
