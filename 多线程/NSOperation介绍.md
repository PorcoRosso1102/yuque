# NSOperation介绍

    在iOS中实现并发编程的方式主要有三种：GCD、NSOperation、Thread

    NSOperation` 本身是个抽象类，在使用前必须子类化(系统预定义了两个子类：`NSInvocationOperation` 和 `NSBlockOperation`)。那问题来了，在子类化过程中，需要重写父类的哪些方法？

    ![](http://zxfcumtcs.github.io/img/NSOperationDefault.png)

    在 NSOperation 中还有一个重要概念：operation 的状态，并且当状态变化时需要通过 KVO 的方式通知外：

    ![](http://zxfcumtcs.github.io/img/NSOperationKeypath.png)

<mark>    重写start方法需要正确设置isExcuting并抛出KVO</mark>

## 同步NSOperation与异步NSOperation的区别：

    回到前面那个问题：子类化 NSOperation 时需要重写哪些方法？  
这取决于子类化后的 operation 是 Synchronous 还是 Asynchronous(NSOperation 默认是Synchronous)。

### 同步NSOperation

    对于 Synchronous Operation，在调用其 `start` 方法的线程上同步执行该 operation 的任务，`start` 方法返回时 operation 执行完成。因此，对于 Synchronous Operation 一般只需重写 `main` 方法即可(`start`方法的默认实现已实现相关 KVO 功能)。

### 异步NSOperation

然而对于 Asynchronous Operation，调用其 `start` 方法后，在 `start` 返回时 operation 的任务可能还没完成(为了实现异步，一般需要在其他线程执行 operation 的具体任务)。因此 `start` 方法默认实现不能满足异步需要(默认实现会在`start`返回前将 `isExecuting` 置为 NO、`isFinished` 置为 YES，并产生 KVO 通知)。此时至少需要重写以下方法：

- start：  
  我们知道 NSOperation 本身不具备并发(或者说异步执行)能力，因此需要 `start` 方法来实现，可以通过创建子线程或其他异步方式完成。同时需要在任务开始前将 `isExecuting` 置为YES 并抛出 KVO 通知。  
  ***『重写的 `start` 方法一定不能调用 `[super start]`』***
- asynchronous  
  返回 YES，一般不需要抛出 KVO 通知
- executing  
  返回 operation 的执行状态，在其值发生变化时需要在 `isExecuting` 上抛出 KVO 通知
- finished  
  返回 operation 的完成状态，同样值变化时需要在 `isFinished` 上抛出 KVO 通知    

著名的网络框架 AFNetworking 中关于 NSOperation 的使用：

    ![](http://zxfcumtcs.github.io/img/AFURLConnectionOperation-start.png)

从上面 `start` 方法的实现可以看到：

1. 用 lock(递归锁) 保证了thread-safe；
2. 检查了 operation 是否已被 cancel；
3. 检查了 operation 是否已 ready；
4. 通过子线程实现并发；
5. 在state setter 中实现了 KVO。  
   
   
   ![](http://zxfcumtcs.github.io/img/AFURLConnectionOperation-statesetter.png)





# GCD和NSOperation对比

    ![](http://zxfcumtcs.github.io/img/GCDvsNSOperationQueue.png)
