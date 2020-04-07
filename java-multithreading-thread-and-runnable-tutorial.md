As we know that Multithreading in Java is a very important topic. Multithreading means doing things simultaneously, in parallel. In Java, concurrency is done with threads. Threads are units of code that can be executed at the same time. They are sometimes called lightweight processes, although, in fact, a thread is executed within a process (and every process has, at least, one thread, the main thread).

# Defining and Starting a Thread
An application that creates an instance of Thread must provide the code that will run in that thread. Java provides two ways to create a thread programmatically.
* Implementing the Runnable interface.
* Extending the Thread class.

## Implementing the Runnable interface
The Runnable interface defines a single method, run(), meant to contain the code executed in the thread. The Runnable object is passed to the Thread constructor.

Let's create JavaThread class which implements Runnable interface:
```java
package com.java.multithreading.runnable;

public class JavaThread implements Runnable {

    @Override
    public void run() {

        System.out.println("Starting thread: " + Thread.currentThread().getName());
        // 2000 milliseconds = 2 seconds
        for (int i = 0; i < 10; i++) {
            System.out.println(" Java programming ..");
            try {
                Thread.sleep(200);
            } catch (InterruptedException e) {
                // TODO Auto-generated catch block
                e.printStackTrace();
            }
        }
        System.out.println("Completed thread: " + Thread.currentThread().getName());
    }
}
```
Let's create PythonThread class which implements Runnable interface:
```java
package com.java.multithreading.runnable;

public class PythonThread implements Runnable {

	@Override
	public void run() {
		System.out.println("Starting thread: " + Thread.currentThread().getName());
		// 2000 milliseconds = 2 seconds
		for (int i = 0; i < 10; i++) {
			System.out.println(" Python programming ..");
			try {
				Thread.sleep(200);
			} catch (InterruptedException e) {
				// TODO Auto-generated catch block
				e.printStackTrace();
			}
		}
		System.out.println("Completed thread: " + Thread.currentThread().getName());
	}

}

```
Let's create CThread class which implements Runnable interface:
```java
package com.java.multithreading.runnable;

public class CThread extends JavaThread implements Runnable {

    @Override
    public void run() {
        System.out.println("Starting thread: " + Thread.currentThread().getName());
        // 2000 milliseconds = 2 seconds
        for (int i = 0; i < 10; i++) {
            System.out.println(" C programming ..");
            try {
                Thread.sleep(200);
            } catch (InterruptedException e) {
                // TODO Auto-generated catch block
                e.printStackTrace();
            }
        }
        System.out.println("Completed thread: " + Thread.currentThread().getName());
    }
}
```
For creating a new thread, create an instance of the class that implements Runnable interface and then pass that instance to Thread(Runnable target) constructor.
```java
package com.java.multithreading.runnable;

public class ThreadDemo {
    public static void main(String[] args) throws InterruptedException {
        new Thread(new JavaThread(), "Java Thread").start();
        new Thread(new JavaThread(), "Python Thread").start();
        new Thread(new JavaThread(), "C Thread").start();
    }
}
```
Let's run the above program and below is output:
```
Starting thread: Java Thread
 Java programming ..
Starting thread: Python Thread
 Java programming ..
Starting thread: C Thread
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
 Java programming ..
Completed thread: C Thread
Completed thread: Python Thread
Completed thread: Java Thread
```
## Runnable Interface with Lambda Expressions
As we know the Runnable interface is a functional interface so we can use Lambda expression to implement the Runnable interface. The above example can be made even shorter by using Java 8’s lambda expression:

```java
package com.java.multithreading.runnable;

public class ThreadDemo {
    public static void main(String[] args) throws InterruptedException {

        new Thread(() - > {
            System.out.println("Starting thread: " + Thread.currentThread().getName());
            // 2000 milliseconds = 2 seconds
            for (int i = 0; i < 10; i++) {
                System.out.println(" Java programming ..");
                try {
                    Thread.sleep(200);
                } catch (InterruptedException e) {
                    // TODO Auto-generated catch block
                    e.printStackTrace();
                }
            }
            System.out.println("Completed thread: " + Thread.currentThread().getName());
        }, "Java thread").start();

        new Thread(() - > {
            System.out.println("Starting thread: " + Thread.currentThread().getName());
            // 2000 milliseconds = 2 seconds
            for (int i = 0; i < 10; i++) {
                System.out.println(" Python programming ..");
                try {
                    Thread.sleep(200);
                } catch (InterruptedException e) {
                    // TODO Auto-generated catch block
                    e.printStackTrace();
                }
            }
            System.out.println("Completed thread: " + Thread.currentThread().getName());
        }, "Python thread").start();

        new Thread(() - > {
            System.out.println("Starting thread: " + Thread.currentThread().getName());
            // 2000 milliseconds = 2 seconds
            for (int i = 0; i < 10; i++) {
                System.out.println(" C programming ..");
                try {
                    Thread.sleep(200);
                } catch (InterruptedException e) {
                    // TODO Auto-generated catch block
                    e.printStackTrace();
                }
            }
            System.out.println("Completed thread: " + Thread.currentThread().getName());
        }, "C thread").start();
    }
}
```
Output:
```
Starting thread: Java thread
 Java programming ..
Starting thread: Python thread
 Python programming ..
Starting thread: C thread
 C programming ..
 Java programming ..
 C programming ..
 Python programming ..
 Java programming ..
 C programming ..
 Python programming ..
 Java programming ..
 C programming ..
 Python programming ..
 Java programming ..
 Python programming ..
 C programming ..
 Java programming ..
 Python programming ..
 C programming ..
 Java programming ..
 Python programming ..
 C programming ..
 Java programming ..
 Python programming ..
 C programming ..
 Java programming ..
 Python programming ..
 C programming ..
 Java programming ..
 Python programming ..
 C programming ..
Completed thread: Java thread
Completed thread: Python thread
Completed thread: C thread
```
## 2. Extending the Thread class

You can create a new thread simply by extending your class from java.lang.Thread and overriding it’s run() method.
The run() method contains the code that is executed inside the new thread. Once a thread is created, you can start it by calling the start() method.
Let's demonstrate how to create and start a Thread by extending java.lang.Thread class. We will create multiple threads and see the result.

Let's create JavaThread class which extends Thread class:
```java
package com.java.multithreading.thread;

public class JavaThread extends Thread {

    @Override
    public void run() {

        System.out.println("Starting thread: " + Thread.currentThread().getName());
        // 2000 milliseconds = 2 seconds
        for (int i = 0; i < 10; i++) {
            System.out.println(" Java programming ..");
            try {
                Thread.sleep(200);
            } catch (InterruptedException e) {
                // TODO Auto-generated catch block
                e.printStackTrace();
            }
        }
        System.out.println("Completed thread: " + Thread.currentThread().getName());
    }

}
```
Let's create PythonThread class which extends Thread class:
```java
package com.java.multithreading.thread;

public class PythonThread extends Thread {

    @Override
    public void run() {
        System.out.println("Starting thread: " + Thread.currentThread().getName());
        // 2000 milliseconds = 2 seconds
        for (int i = 0; i < 10; i++) {
            System.out.println(" Python programming ..");
            try {
                Thread.sleep(200);
            } catch (InterruptedException e) {
                // TODO Auto-generated catch block
                e.printStackTrace();
            }
        }
        System.out.println("Completed thread: " + Thread.currentThread().getName());
    }
}
```

Let's create CThread class which extends Thread class:
```java
package com.java.multithreading.thread;

public class CThread extends Thread {

    @Override
    public void run() {
        System.out.println("Starting thread: " + Thread.currentThread().getName());
        // 2000 milliseconds = 2 seconds
        for (int i = 0; i < 10; i++) {
            System.out.println(" C programming ..");
            try {
                Thread.sleep(200);
            } catch (InterruptedException e) {
                // TODO Auto-generated catch block
                e.printStackTrace();
            }
        }
        System.out.println("Completed thread: " + Thread.currentThread().getName());
    }
}
```
Let's create multiple threads and start them using start() method:
```java
package com.java.multithreading.thread;

public class ThreadDemo {
    public static void main(String[] args) throws InterruptedException {

        System.out.println(" Main thread name => " + Thread.currentThread().getName());

        Thread thread = new JavaThread();
        thread.setName("Java Thread");
        thread.start();

        Thread pyThread = new PythonThread();
        pyThread.setName("Python Thread");
        pyThread.start();

        Thread cThread = new CThread();
        cThread.setName(" C Thread");
        cThread.start();
    }
}
```
Output:
```
 Main thread name => main
Starting thread: Java Thread
 Java programming ..
Starting thread: Python Thread
 Python programming ..
Starting thread:  C Thread
 C programming ..
 Python programming ..
 Java programming ..
 C programming ..
 Java programming ..
 Python programming ..
 C programming ..
 Python programming ..
 Java programming ..
 C programming ..
 Java programming ..
 Python programming ..
 C programming ..
 Java programming ..
 Python programming ..
 C programming ..
 Java programming ..
 Python programming ..
 C programming ..
 Java programming ..
 Python programming ..
 C programming ..
 Python programming ..
 Java programming ..
 C programming ..
 Python programming ..
 Java programming ..
 C programming ..
Completed thread: Python Thread
Completed thread: Java Thread
Completed thread:  C Thread
```