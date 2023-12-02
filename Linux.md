# `Linux`下如何查看内存使用情况?查看`CPU`占用率 提问次数: 1

1. ## `free -h` 显示系统内存的使用情况，包括空闲内存、已使用内存等
2. ## `top` 实时动态显示系统资源使用情况，包括内存使用情况

# 谈谈你常用的`Linux`命令 <mark style="color:red;">提问次数: 1次</mark>

# `Linux`下的内存拷贝 <mark style="color:red;">提问次数: 1次</mark>

# `Linux`的内存管理? <mark style="color:red;">提问次数: 1次</mark>

# `Linux`下的多线程 <mark style="color:red;">提问次数: 1次</mark>

# `Linux`下如何创建文件 <mark style="color:red;">提问次数: 1次</mark>

# 什么是僵尸进程?

简单的说就是进程已经退出,但是在进程表中的一些信息依旧保留着,直到父进程调用等待或者等待pid的方法获取这些信息后,僵尸进程才会被清理,它通常不会占用系统资源,但是如果积累了大量的僵尸进程的话,导致系统中的进程表满,可能会影响系统的正常运行,所以需要及时清理僵尸进程,

# 如何清理僵尸进程?

清理僵尸进程的方法主要有两种：

1.  ## 通过父进程主动回收子进程

    父进程可以定期调用 `wait` 或 `waitpid` 系统调用，或者在接收到 `SIGCHLD` 信号时调用这些函数，以等待子进程的退出并获取其终止状态。这样就可以及时清理僵尸进程。

    ```cpp
    #include <sys/wait.h>
    #include <stdio.h>
    #include <stdlib.h>
    #include <unistd.h>

    int main() {
        pid_t child_pid = fork();

        if (child_pid == -1) {
            // 处理 fork 失败的情况
            perror("fork");
            exit(EXIT_FAILURE);
        }

        if (child_pid == 0) {
            // 子进程的代码
            exit(EXIT_SUCCESS);
        } else {
            // 父进程的代码
            // 定期或在接收到 SIGCHLD 信号时调用 wait 或 waitpid
            sleep(10); // 等待一段时间模拟父进程的其他操作
            wait(NULL);
        }

        return 0;
    }
    ```

2.  ## 通过忽略 `SIGCHLD` 信号。

    父进程可以通过注册信号处理函数将 `SIGCHLD` 信号的处理动作设置为 `SIG_IGN`，表示忽略该信号。这样当子进程结束时，内核会立即清理子进程的资源。
    ```cpp
    #include <signal.h>
    #include <unistd.h>
    #include <stdio.h>
    #include <stdlib.h>

    void handle_sigchld(int signo) {
        // 什么都不做，即忽略 SIGCHLD 信号
    }

    int main() {
        // 注册信号处理函数，将 SIGCHLD 的处理动作设置为 SIG_IGN
        signal(SIGCHLD, handle_sigchld);

        pid_t child_pid = fork();

        if (child_pid == -1) {
            // 处理 fork 失败的情况
            perror("fork");
            exit(EXIT_FAILURE);
        }

        if (child_pid == 0) {
            // 子进程的代码
            exit(EXIT_SUCCESS);
        } else {
            // 父进程的代码
            sleep(10); // 等待一段时间模拟父进程的其他操作
        }

        return 0;
    }

    ```