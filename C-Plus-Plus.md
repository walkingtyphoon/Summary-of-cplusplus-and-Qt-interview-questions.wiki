# `C++11`新特性中的智能指针 提问次数: 10

答:智能指针其本质通过模板类以及重载了`*`和`->`操作符来实现的,其本质是一种`RAII`技术,所谓的`RAII`的意思就是资源获取就是初始化,通过在类的构造函数中初始化数据,打开网络或者文件资源等,将其资源的释放和关闭放在析构函数中,当创建对象和释放对象的时候就会常见和释放资源.智能指针就是`RAII`技术的以及典型应用,智能指针主要分为三种:

1. ## 共享智能指针(shared\_ptr)

   通过和多个智能指针共享开辟出来的同一块内存,不需要开发者管理内存的释放,常用的`API`有`get()`获取原始指针,`use_count()`获取指向这片内存区域的的指针个数,但是如果指向这片区域的指针是弱共享智能指针的话,计数器不会加一,其他的则会加一,不包括唯一智能指针.`reset()`是用来重置指针的指向的.

2. ## 唯一智能指针(unique\_ptr)

   独占一片内存空间,不能使用赋值和拷贝,可以使用常用API包括重置,获取原始指针.

3. ## 弱共享智能指针(weak\_ptr)

   主要用于解决共享智能指针之间的循环引用问题,指向共享指针的那片内存时不会导致计数器加一

# `new`和`malloc`的区别? 提问次数: 9

1. ## 首先两者都是用来在堆上开辟内存空间进行分配的一种实现方式

2. ## `new`是一个关键字,而`malloc`则是一个第三方类库中的函数

3. ## `new`的话会调用类的构造函数,当`delete`的时候也会调用其对应的`析构函数`,而malloc的话则不会,只会开辟内存空间,以及释放内存空间

4. ## `new`开辟内存空间失败后会抛出 `std::bad_alloc` 异常，可以通过 `try-catch` 块来捕获异常并处理,而`malloc` 在分配内存失败时会返回空指针（`NULL`），我们可以通过检查返回值来判断是否分配成功

5. ## `new`是`c++`中提供的,而 `malloc` 是`c`标准库中的函数，位于`<cstdlib>` 头文件中,但是两者都可以在`c++`中使用

6. ## `new`可以被重载,允许自定义的内存管理策略.而`malloc`是第三方的不支持重载

# `c++`中的多线程的理解 提问次数: 5

答:常用的类有`Thread`类比如可以使用在构造函数中传入一个函数指针来执行线程任务,不过通常使用`lambda`表达式,其它参数可以写参数,然后使用`join()`阻塞主进程等待子进程结束,也可以使用`detach()`将两个线程分离,不过主线程结束时子线程可能还没执行,所以可能需要一些演示操作.关于多线程的话我们可以使用锁机制来保证线程同步,比如`互斥锁`,`唯一锁`以及`条件变量`,`原子操作`.关于线程间的通信的话主要是互斥锁,条件变量,以及共享内存来实现的也可以通过`thread::get_id()`获取线程的`ID`,也可以通过`this_thread::sleep_for()`来进行线程睡眠,其中的参数为`chrono::`常用的方法有`seconds(int)`以及`millseconds(int)`来达到线程睡眠的目的

# 线程同步的方式有哪些? 提问次数: 5

1. ## 互斥锁

   用于防止多个线程同时访问共享资源，保证数据的一致性。主要就是`mutex`,`lock_guard`,以及`unique_lock`

   ```cpp
   #include <iostream>
   #include <thread>
   #include <mutex>
   
   std::mutex mtx;
   int sharedData = 0;
   
   void updateSharedData() {
       std::lock_guard<std::mutex> lock(mtx);
       sharedData++;
   }
   
   void printSharedData() {
       std::lock_guard<std::mutex> lock(mtx);
       std::cout << "Shared Data: " << sharedData << std::endl;
   }
   
   int main() {
       std::thread thread1(updateSharedData);
       std::thread thread2(printSharedData);
   
       thread1.join();
       thread2.join();
   
       return 0;
   }
   ```

2. ## 条件变量

   就是`Condition Variable`用于在线程之间传递关于共享资源状态的信息，以便实现线程同步。

   ```cpp
   #include <iostream>
   #include <thread>
   #include <mutex>
   #include <condition_variable>
   
   std::mutex mtx;
   std::condition_variable cv;
   int sharedData = 0;
   bool dataReady = false;
   
   void updateSharedData() {
       std::lock_guard<std::mutex> lock(mtx);
       sharedData++;
       dataReady = true;
       cv.notify_one();
   }
   
   void printSharedData() {
       std::unique_lock<std::mutex> lock(mtx);
       cv.wait(lock, [] { return dataReady; });
       std::cout << "Shared Data: " << sharedData << std::endl;
       dataReady = false;
   }
   
   int main() {
       std::thread t1(updateSharedData);
       std::thread t2(printSharedData);
   
       t1.join();
       t2.join();
   
       return 0;
   }
   
   ```

3. ## 原子操作

   就是`atomic`提供无锁的原子操作，可以确保对共享变量的安全访问。

   ```cpp
   #include <iostream>
   #include <thread>
   #include <atomic>
   
   std::atomic<int> sharedData(0);
   
   void updateSharedData() {
       sharedData++;
   }
   
   void printSharedData() {
       std::cout << "Shared Data: " << sharedData.load() << std::endl;
   }
   
   int main() {
       std::thread t1(updateSharedData);
       std::thread t2(printSharedData);
   
       t1.join();
       t2.join();
   
       return 0;
   }
   ```

# 为什么会发生内存泄漏? 提问次数: 4

1. ## 开辟的内存空间没有释放

2. ## 访问了未定义的空间

3. ## 对象之间循环引用

4. ## 以及程序出现了异常,导致内存泄漏

# 移动语义了解吗?有使用过吗?举例说明 提问次数4

# 指针和引用的区别 提问次数: 4

1. ## 指针本身是一个变量名,而引用则是一个别名机制,它在内存中不占用内存空间

2. ## 指针初始化以后可以被修改,但是引用初始化以后就不可以修改

3. ## 指针使用的领域比较广泛,比如全局,局部变量,以及函数的形式参数上,而引用通常是使用在函数的形式参数上

4. ## 而且指针可以为空,但是引用不可以为空

5. ## 指针的话可以指向数组的首地址,甚至是函数,而引用的话在声明是必须初始化,所以不能像指针那样灵活可以指向数组和函数

6. ## 关于操作方式的话.指针可以使用`&`获取变量或者对象的地址,使用`*`进行解引用获取其中的值,而引用则不需要可以直接操作

# 如何实现线程间的通信? 提问次数: 3

1. ## 使用互斥锁

   使用互斥锁的话就需要先创建一个`std::mutex`,然后使用`std::lock_guard`来给他加上互斥锁,在需要加锁的位置,当超出作用域就会自动释放

2. ## 条件变量

   条件变量的话就实现创建一个`std::mutex`,然后使用创建一个互斥锁或者唯一锁,然后创建一个条件变量的对象,将它添加到等待的方法中,然后再写上需要执行的函数也可以使用`lambda`表达式来替换,然后等待释放锁,以及被唤醒

3. ## 信号量

   没怎么用过,记不清楚了

# `c++`的内存结构是什么样的? 提问次数: 4次

c++的内存结构的话主要分为五个区:

1. ## 栈

   栈是用来存储局部变量以及函数的调用信息的,它的创建和释放的速度比较快,一般不需要程序员手动管理

2. ## 堆

   堆是用来存储我们程序员自己创建出来的对象,以及开辟出来的内存空间的,通常需要我们手动管理也就是开辟和释放,如果不释放的话会造成内存泄漏,堆的大小一般受限制与操作系统以及编译器

3. ## 全局/静态存储区

   这里一般用来存储全局/静态的变量以及函数,在程序的运行期间是始终存在的,直到程序的结束才释放

4. ## 常量存储区

   常量存储区的话是用于存储常量数据,比如字符串常量,该区域的数据在程序运行期间是不能修改的

5. ## 代码区

   这里存储的是程序的执行代码,一般都是只读的不允许写入

# 智能指针的实质是什么? 底层是如何实现的 提问次数: 3

# 移动构造和移动拷贝的理解 提问次数: 3

移动构造的话,就是将传递进来的对象赋值给当前的这个新对象,而移动拷贝的话则是重写了等于号操作符,将右值拷贝给左值

# 谈谈你对`lambda`表达式的理解,以及注意事项 提问次数3

# `静态常量`存放在`C++`哪个区? 提问次数: 2

存放在静态存储区,也叫做全局存储区,里边存储静态,以及全局函数和变量

# 谈谈你对普通成员和静态的区别?提问次数2

# 动态链接库的理解 提问次数: 1

# 线程中的同步和异步 提问次数: 1

1. 同步指的是在执行某个操作时，调用者需要等待这个操作完成，然后再继续执行下一步。同步操作是按顺序执行的，阻塞调用者直到操作完成。优点的话就是相对简单，易于理解和调试。缺点的话就是可能会导致程序的响应性降低，特别是在执行耗时操作时。
2. 异步指的是在执行某个操作时，调用者不需要等待操作完成，而是可以继续执行其他操作。异步操作通常使用回调函数或者事件来处理完成后的逻辑。优点的话是提高程序的响应性，允许同时执行多个任务。缺点的话是编码和调试相对复杂，因为需要处理异步操作的回调和事件。

# 你对`const`的理解 提问次数: 1

`const`的话是`c++`中的一个关键字,可以用来修饰变量,和常量以及函数,表示其值在程序的运行过程中不能修改,修饰成员函数的话，表示该成员函数不会修改类的成员变量。总的来说，const 在 C++ 中用于声明常量、修饰变量、指针和成员函数，是一种强大的约束和保护机制，有助于编写更安全、可靠的代码。

# 谈谈多线程中的同步与互斥? 提问次数: 1

# 两个线程拿两个锁有哪些注意事项?对于可能出现的死锁问题,你有什么解决方案? 提问次数: 1

# `lambda`表达式替换函数指针和函数对象时应该如何替换 提问次数: 1

# `c`和`c++`如何开辟内存? 提问次数: 1

# `new`的底层是如何实现的? 提问次数: 1

# 如何创建一个进程,并获取它的`id?` 提问次数1

# 讲一讲动态内存分配? 提问次数1

# 类型转换的分类? 提问次数1

# 堆中变量和栈中变量的区别? 提问次数: 1

# 能不能手动在栈上申请空间? 提问次数: 1

# 动态链接，有没有自己写过动态链接库. 提问次数: 1

# 全局变量和局部变量的区别?提问次数1

# 数组指针和指针数组的区别是什么?提问次数1

# 谈谈你对`this`指针的理解提问次数1

# `struct`和`union`的区别?提问次数1

# 静态类型转换和动态类型转换的区别是什么?`提问次数0`

1. ## 时间不同

   静态类型转换是在编译时期,而动态类型转换是在运行时期

2. ## 是否存在安全检查不同

   静态类型转换不存在安全类型检测,而动态类型转换则存在类型安全检查

3. ## 是否支持多态不同

   静态类型转换不适用于多态,而动态类型检查适用于多态

4. ## 支持的类型不同

   静态类型转换适合于基本数据类型,以及用户的自定义类型等;而动态类型转换主要用于多态类型之间的转换，需要在类之间存在虚函数。

总体来说，静态转换更适用于开发者有明确掌控并确保安全性的情况，而动态转换更适用于处理多态类型的情况，能够在运行时检查类型信息。

# 下面的程序有什么问题,输出结果是多少?为什么,应该如何改进呢?提问次数2

```c++
#include <iostream>
#include <vector>
#include <thread>

using std::vector;
using std::thread;

void modifyData(const std::vector<int>& data, int id) {
    for (int i = 0; i < 1000; ++i) {
        // 1
        data.push_back(id * 1000 + i);
    }
}

int main() {
	std::vector<int> data;
    std::thread t1(modifyData, data, 1);
    std::thread t2(modifyData, data, 2);

    t1.join();
    t2.join();

    std::cout << "Data size: " << data.size() << std::endl;

    return 0;
}
```

## 问题:

1. ### 使用`const`元素无法上传

2. ### 线程传递函数引用的时候需要使用`std::ref()`;

## 改进方式

## 需要在1处加锁,使用`std::lock_guard()`锁上`std::mutex`,然后在主函数中创建锁

## 改进后的代码

```c++
#include <iostream>
#include <vector>
#include <thread>

using std::vector;
using std::thread;
using std::mutex;
using std::lock_guard;


void modifyData(std::vector<int> &data, int id, mutex &mtx) {
    for (int i = 0; i < 1000; ++i) {
        lock_guard<mutex> lock(mtx);
        data.push_back(id * 1000 + i);
    }
}

int main() {
    vector<int> data;
    mutex mtx;
    thread t1(modifyData, std::ref(data), 1, std::ref(mtx));
    thread t2(modifyData, std::ref(data), 2, std::ref(mtx));

    t1.join();
    t2.join();

    std::cout << "Data size: " << data.size() << std::endl;

    return 0;
}
```

