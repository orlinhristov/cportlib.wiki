##Warning! This tutorial is in process of development! It is incomplete and may contain errors!

* [[Installation and Project configuration.|Quick-Tutorial#installation-and-project-configuration]]

* [[Scheduling a Task for Asynchronous Execution.|Quick-Tutorial#scheduling-a-task-for-asynchronous-execution]]

* [[Canceling scheduled tasks.|Quick-Tutorial#canceling-scheduled-tasks]]

* [[Guaranteeing the order of execution.|Quick-Tutorial#guaranteeing-the-order-of-execution]]

* [[Waiting for task_channel to complete all enqueued tasks|Quick-Tutorial#waiting-for-task_channel-to-complete-all-enqueued-tasks]]

* [[Providing user-defined worker context.|Quick-Tutorial#providing-user-defined-worker-context]]

###Installation and Project configuration

Download the desired version of the cportlib library and unpack it on your system. Current version is distributed as header only library and requires macro CPORT_HEADER_ONLY_LIB to be declared in the projects, that will use it. If you are using 'clang' or 'gcc' compilers, then you have to add '-pthread' flag and to define 'c++11' language standard in the projects, that will use it. For example:

    
    :~$ g++ "examples/async_call_example.cpp" -I "cportlib" -D "CPORT_HEADER_ONLY_LIB" -std=c++11 -pthread -Wall -o async_call_example
    

###Scheduling a Task for Asynchronous Execution

Before we start I will explain the meaning of a _handler_, used in this tutorial. A _handler_ is any callable object which could be invoked in the same manner as the function is. For example _handlers_ are user-defined function objects, std::function objects, call wrappers created by std::bind, lambda functions, pointers to  functions, etc.

To execute an asynchronous operation (task) we first need to crate an object of class _completion_port_. The _completion_port_ is responsible to invoke completion handlers (callbacks), once the corresponding task execution has finished. The completion handler is optional. In case it wasn't provided by the user, then an internal one is assigned. Invocation of ready completion handlers is initiated by calling any of the _wait(), wait_one(), run(), run_one(), pull()_ or _pull_one()_ methods. All these methods are thread-safe and could be called from more than one thread. Thus more than one ready completion handlers could be called simultaneously.

The second step is to create an object of class _task_scheduler_, initialized with the instance of the _completion_port_. Once the _task_scheduler_ object is created, we can call _async()_ method to schedule a task as it's shown in the next example:

    #include <cport/completion_port.hpp>
    #include <cport/task_scheduler.hpp>
    #include <iostream>

    int main()
    {
        using namespace cport;

        completion_port p;

        task_scheduler ts(p);

        // schedule a task for asynchronous execution
        ts.async([] (generic_error&) { std::cout << "Hello, World!" << std::endl; });

        // wait for the task to complete
        p.wait();

        return 0;
    }

The task handler accepts reference to a _generic_error_ object. This object is defined internally and passed to the handler when the last one is invoked. After the execution completes the same object is passed to the completion handler. Implementation of the task handler can use it to store the result of the execution.

The example below demonstrates how to schedule a task for asynchronous execution, providing callback handler:

    #include <cport/completion_port.hpp>
    #include <cport/task_scheduler.hpp>
    #include <iostream>
    
    int main()
    {
        using namespace cport;
    
        completion_port p;

        task_scheduler ts(p);

        // schedule a task for asynchronous execution
        ts.async(
            // task handler
            [] (generic_error& ge) {
                ge = generic_error(1, "Oops"); 
            },
            // completion handler
            [] (const generic_error& ge) {
                if (ge)
                    std::cout << "Operation failed. << std::endl;
                else
                    std::cout << "Operation succeeded." << std::endl;
            }
        );
    
        // wait for the completion handler to be called
        p.wait();
    
        return 0;
    }

Note that the exception-safety is not guaranteed by the library, if an exception has been thrown outside the task or completion handlers. It's users responsibility to provide "nothrow" handlers.

###Canceling Scheduled Tasks

The _async()_ method declared in class _task_scheduler_ returns unique identifier, wrapped in a _task_t_ object. To cancel a task call _cancel()_ method, passing that identifier:

    #include <cport/completion_port.hpp>
    #include <cport/task_scheduler.hpp>
    #include <iostream>
    #include <chrono>

    int main()
    {
        using namespace cport;

        completion_port p;

        // initialize the task_scheduler object with one worker thread to
        // guarantee that the scheduled tasks will be executed in sequential order.  
        task_scheduler ts(p, 1);

        // schedule a task that will delay processing of the next one for a while.
        ts.async([](generic_error&) { 
            std::this_thread::sleep_for(std::chrono::seconds(1));
        });

        // schedule a task for asynchronous execution
        task_t t = ts.async(
            // task handler
            [](generic_error&) { std::cout << "Hello, World!" << std::endl; }
            ,    
            // completion handler
            [](const generic_error& e) {
                if (e.code() == operation_aborted) {
                    std::cout << "Task execution aborted." << std::endl;
                }
                else {
                    std::cout << "Task execution complete." << std::endl;
                }
            }
        );

        // cancel the task
        ts.cancel(t);

        // wait for the completion handler to be called
        p.wait();

        return 0;
    }

Note that the task can be canceled only if the handler isn't invoked yet. There are two ways to find out if the operation was canceled. The first one is to check the result of the _cancel()_ method. The other is to check the _generic_error_ code passed to the completion handler in case such was provided. In this case the error code will have _operation_aborted_ value.

###Guaranteeing the Order of Execution

When created, the _task_scheduler_ object will start as many worker threads as configured. Multiple workers provide concurrent environment which breaks the order of task execution. There are two methods that will guarantee  the FIFO principe. The first one is to initialize the _task_scheduler_ object with one worker thread:

    using namespace cport;
    completion_port p;
    task_scheduler ts(p, 1);

To guarantee the order of invocation, of the corresponding completion handlers, only one thread must call any of the _wait()_, _wait_one()_, _run()_, _run_one()_, _pull()_ or _pull_one()_ methods, provided by class _completion_port_.

The second method is to use the _task_channel_ class. This class is a wrapper of _task_scheduler_. It provides an interface for task enqueuing, which guarantees that the last enqueued task will not be processed until the completion handler of the previous one is invoked:

    using namespace cport;
    completion_port p;
    task_scheduler ts(p);
    task_channel::shared_ptr tc(task_channel::make_shared(ts));

The order is guaranteed regardless of the number, of workers started by the _task_scheduler_ object and regardless of the number, of threads that will call any of the _wait()_, _wait_one()_, _run()_, _run_one()_, _pull()_ or _pull_one()_ methods. This method could be useful when you want to share same _task_scheduler_ between multiple _task_channel_ objects.

###Waiting for task_channel to Complete All Enqueued Tasks

The _task_channel_ class doesn't provide a built-in mechanism to wait for the enqueued tasks to complete. This could be a problem if the _task_scheduler_ object was shared between multiple channels. The function below implements a way to do that:

    void wait(cport::task_channel::shared_ptr tc)
    {
        cport::util::event e;
    
        tc->enqueue_back(
            // dummy task handler
            [](cport::generic_error) {}
            ,
            // when the completion handler is invoked, release the thread blocked on wait()
            [&](const cport::generic_error&) { e.notify_all(); }
        );
    
        // block the calling thread until the completion handler is invoked
        e.wait();
    }

###Providing User-Defined Worker Context

When the _task_scheduler_ class is instantiated it creates a pool of threads (workers) that execute task handlers. In some cases it's necessary to perform some initialization in each thread, so that the task will be executed in a specific context, required by the application. To provide such a mechanism the _task_scheduler_ class has a constructor which accepts a user-defined worker context. The other versions of the constructor initialize the object using default context, which has the following signature:

    inline void default_context(task_scheduler::worker_func_prototype fn)
    {
        fn();
    }

The function object passed to the context is the worker's entry point and must be called only once! The next example uses user-defined context wrapped in a function object:

	#include <cport/completion_port.hpp>
	#include <cport/task_scheduler.hpp>
	#include <iostream>
	#include <mutex>
	#include <thread>

	class custom_worker_context
	{
	public:
		explicit custom_worker_context(std::mutex& mtx)
			: mtx_(mtx)
		{
		}

		void operator()(task_scheduler::worker_func_prototype fn)
		{
			at_start();
			fn();
			at_exit();
		}
	private:
		void at_start()
		{
			std::unique_lock<std::mutex> lock(mtx_);
			std::cout << "Initializing worker thread (" 
				<< std::this_thread::get_id() << ")" << std::endl;
		}

		void at_exit()
		{
			std::unique_lock<std::mutex> lock(mtx_);
			std::cout << "Releasing worker thread (" 
				<< std::this_thread::get_id() << ")" << std::endl;
		}

		std::mutex& mtx_;
	};

	int main()
	{
		std::mutex mtx;
		
		custom_worker_context ctxt(mtx);

		completion_port p;
		
		// Initialize task_scheduler passing user-defined worker thread context
		task_scheduler ts(p, std::ref(ctxt));

		// schedule a task for asynhronous execution
		ts.async(
			// task handler
			[](generic_error&) { 
				std::unique_lock<std::mutex> lock(mtx);
				std::cout << "Handler called in thread (" 
						<< std::this_thread::get_id() << ")" << std::endl;
			},
			// completion handler
			[](const generic_error&) { 
				std::cout << "Operation complete." << std::endl;
			}
		);

		// wait for the completion handler to be called
		p.wait();

		return 0;
	}

 
Note that the same context object will be called for each worker, started by the scheduler.