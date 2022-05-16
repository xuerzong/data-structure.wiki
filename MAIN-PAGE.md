Welcome to the data-structure wiki!

## Queque

```ts
import { Queue } from '@xuerzong/data-structure';

const queue = new Queue();
 
queue.enqueue(1); // [1]
queue.head === 1; // true
queue.len() // 1

queue.enqueue(2); // [1, 2]
queue.head === 1; // true
queue.len() // 2

queue.dequeue(); // [2]
queue.head === 2; // true
queue.len() // 1
```
