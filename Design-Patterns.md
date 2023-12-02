# 单例模式的运用和实现 提问次数: 7次

单例模式的话是一种创建型设计模式,他分为三种:饿汉式,懒汉式,以及局部静态变量,然后饿汉式的话就是直接创建一个私有的全局对象,然后再创建一个静态成员函数,然后通过这个方法就可以获取当前类的一个唯一实例对象,懒汉式的话,则是在调用的时候才创建对象并返回对象的实例,而局部静态变量的话,则是创建一个局部静态变量的对象,然后进行返回,单例模式本质不是线程安全的,我们需要通过使用双重判断并加锁来达到线程安全的目的

1.  ### 饿汉式

    ```cpp
    #include <iostream>

    class SingletonHungry {
    private:
        static SingletonHungry instance;

        SingletonHungry() {
            std::cout << "SingletonHungry instance created." << std::endl;
        }

    public:
        static SingletonHungry& getInstance() {
            return instance;
        }

        // Other member functions...
    };

    SingletonHungry SingletonHungry::instance;  // Initialize the static member

    int main() {
        SingletonHungry& obj1 = SingletonHungry::getInstance();
        SingletonHungry& obj2 = SingletonHungry::getInstance();

        // obj1 and obj2 refer to the same instance
        return 0;
    }
    ```
2.  ### 懒汉式

    ```cpp
    #include <iostream>
    #include <mutex>

    class SingletonLazy {
    private:
        static SingletonLazy* instance;
        static std::mutex mtx;

        SingletonLazy() {
            std::cout << "SingletonLazy instance created." << std::endl;
        }

    public:
        static SingletonLazy& getInstance() {
            std::lock_guard<std::mutex> lock(mtx);
            if (instance == nullptr) {
                instance = new SingletonLazy();
            }
            return *instance;
        }

        // Other member functions...

        ~SingletonLazy() {
            delete instance;
        }
    };

    SingletonLazy* SingletonLazy::instance = nullptr;
    std::mutex SingletonLazy::mtx;

    int main() {
        SingletonLazy& obj1 = SingletonLazy::getInstance();
        SingletonLazy& obj2 = SingletonLazy::getInstance();

        // obj1 and obj2 refer to the same instance
        return 0;
    }
    ```

3.  ### 局部静态变量

    ```cpp
    #include <iostream>

    class SingletonLocalStatic {
    private:
        SingletonLocalStatic() {
            std::cout << "SingletonLocalStatic instance created." << std::endl;
        }

    public:
        static SingletonLocalStatic& getInstance() {
            static SingletonLocalStatic instance;  // Local static variable
            return instance;
        }

        // Other member functions...
    };

    int main() {
        SingletonLocalStatic& obj1 = SingletonLocalStatic::getInstance();
        SingletonLocalStatic& obj2 = SingletonLocalStatic::getInstance();

        // obj1 and obj2 refer to the same instance
        return 0;
    }
    ```
# 具体说说观察者模式? <mark style="color:red;">提问次数: 3次</mark>

我不常用,所以记不清了

# 谈谈你对工厂模式和单例模式的理解 <mark style="color:red;">提问次数: 1次</mark>

# 懒汉式和饿汉式的区别是什么?哪个更好?为什么? <mark style="color:red;">提问次数: 1次</mark>

# 单例模式和全局变量的区别?<mark style="color:red;">提问次数1次</mark>