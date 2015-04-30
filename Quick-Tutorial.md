### How to Schedule a Task for Asynchronous Execution

Before we start I will explain the meaning of a _handler_ used in this tutorial. A _handler_ is any callable object which could be invoked in the same manner as the function is. For example _handlers_ are user-defined function objects, std::function objects, call wrappers created by std::bind, lambda functions, pointers to a function, etc.

To execute an asynchronous operation (task) we first need to instantiate a _completion_port_.  The _completion_port_ is responsible to invoke completion handlers (callbacks), once the corresponding task execution has finished. The completion handler is optional and in case it wasn’t provided, then an internal one is assigned. Invocation of ready completion handlers is initiated by calling of any of the _wait(), wait_one(), run(), run_one(), pull()_ or _pull_one()_ methods, members of this class. All these methods are thread-safe and could be called from more than one thread. Thus more than one ready completion handlers could be called simultaneously.

The second step is to create an object of class _task_scheduler_, initialized with an instance of class _completion_port_.  Then we can call _async()_ method to schedule a task as shown in the next example:

    #include <cport/completion_port.hpp>
    #include <cport/task_scheduler.hpp>
    #include <iostream>

    int main()
    {
        using namespace cport;

        completion_port p;

        task_scheduler ts(p);

        // schedule a task for asynhronous execution
        ts.async([] (generic_error&) { std::cout << "Hello, World!" << std::endl; });

        // wait for the task to complete
        p.wait();

        return 0;
    }

Task handlers accepts reference to a _generic_error_ object. This object is defined by the framework and passed to the handler when it is invoked. After the execution completes the same object will be passed to the completion handler. Implementation of the task handler can use it to store the result of the execution.