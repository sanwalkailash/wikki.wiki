Concurrency is important in situations where we have to wait for IO.
There are two way of IO waiting.
1. blocking [synchronous] : easy to write, multi-threading, memory and context switching overhead, good for High CPU processing task for solving complex calculations.
2. non-blocking [asynchronous] : single threaded, high concurrency, low memory consumption, great for UI and IO bound operations rather than CPU bound.

Mordern JS engine support non-blocking IO / event loop approach.

There are few things which are blocking
1. alert / prompt / confirm functions.
2. synchronous XMLHttpRequest
3. readFileSync and other related synchronous file function in NodeJs.


callbacks : just passes a function that will be called when task / event is finished. 
example 
readFile('hello.txt',(content)=>{
console.log(content)
})

Pros 👍 
great performance.
can do any asynchronous task with callbacks.

Cons 🗡 
code readability suffers and system becomes hard to maintain.
complex chaining
implementing concurrency / parallelism is harder and complex.
difficult for error handling.
Callback hell

Promises 🚶 
Abstraction over callbacks. solves existing problems with callbacks.
1. Easy chaining in sequential / parallel tasks.
2. Error handling for each promise.
3. readable code implementation.
4. easy flow control.
5. single catch for complete chain. so we can handle it at single place.

fetchdata('/users/abc@gmail.com')
.then((user)=>{
  return fetchdata('/users/${user.id}/friends')
})
.then((friends)=>{ // sequential control. 
    let promises = friends.map((friend)=>{
      return fetchdata('/users/${friend.id}')
    })
return promise.all(promises); // promise.all waits for all promises to resolve. parallel implementation control
})
.then((friends)=>{
console.info("all friends of abc@gmail.com are [",)
})

but in promise we wtill use callbacks are then arguments.


 





 