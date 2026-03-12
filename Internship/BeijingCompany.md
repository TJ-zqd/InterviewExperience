# 北京某小厂面经（实习 NO.1）



## 笔试(40min) 稍微复杂点的 实现strcpy   和 string 构造 拷贝构造 析构 赋值函数

###实现strcpy

```cpp
char* my_strcpy(char* dest, const char* src)
{
    char* ret = dest;

    while (*src != '\0')
    {
        *dest = *src;
        dest++;
        src++;
    }

    *dest = '\0';

    return ret;
}
```

### 实现string拷贝 拷贝构造 析构

```cpp
#include <iostream>
#include <cstring>

class String
{
public:
    // 构造函数
    String(const char* str = nullptr)
    {
        if(str == nullptr)
        {
            data = new char[1];
            data[0] = '\0';
        }
        else
        {
            data = new char[strlen(str) + 1];
            strcpy(data, str);
        }
    }

    // 拷贝构造函数
    String(const String& other)
    {
        data = new char[strlen(other.data) + 1];
        strcpy(data, other.data);
    }

    // 析构函数
    ~String()
    {
        delete[] data;
    }

    // 赋值运算符
    String& operator=(const String& other)
    {
        if(this == &other)
            return *this;

        delete[] data;

        data = new char[strlen(other.data) + 1];
        strcpy(data, other.data);

        return *this;
    }

private:
    char* data;
};
```



## 1.c/c++ 区别

​	**C**是一种面向过程的编程语言，程序主要通过函数来组织，适合底层开发；而 **C++** 是在 C 的基础上扩展出来的语言，既兼容 C，又增加了面向对象和泛型编程特性，比如类、继承、多态、模板、异常处理以及 STL 等标准库，因此在代码复用性、抽象能力和软件工程方面更强。

## 2.快排(描述一下)

​	快速排序的核心思想是 **分治法**。
​	首先从数组中选择一个元素作为 **基准值（pivot）**，然后通过一次遍历把数组分成两部分：**左边都小于基准值，右边都大于基准值**。这样基准值就被放到了它最终排序后应该在的位置。
 接着对基准值左边的子数组和右边的子数组 **递归地重复这个过程**，直到子数组的长度为 1 或 0，整个数组就有序了。

找基准值然后小的放一边 大的放一边 不断重复 分治思想

```cpp
   int Paritition1(int A[], int low, int high) {
   int pivot = A[low];
   while (low < high) {
     while (low < high && A[high] >= pivot) {
       --high;
     }
     A[low] = A[high];
     while (low < high && A[low] <= pivot) {
       ++low;
     }
     A[high] = A[low];
   }
   A[low] = pivot;
   return low;
 }

 void QuickSort(int A[], int low, int high) //快排母函数
 {
   if (low < high) {
     int pivot = Paritition1(A, low, high);
     QuickSort(A, low, pivot - 1);
     QuickSort(A, pivot + 1, high);
   }
 }
```



## 3.冒泡排序(遍历次数一定固定吗)

不一定，要看 **是否做了优化**。

普通冒泡排序（遍历次数是固定的）

```cpp
void bubbleSort(int arr[], int n)
{
    for(int i = 0; i < n-1; i++)
    {
        for(int j = 0; j < n-1-i; j++)
        {
            if(arr[j] > arr[j+1])
            {
                int temp = arr[j];
                arr[j] = arr[j+1];
                arr[j+1] = temp;
            }
        }
    }
}
```

优化后的冒泡排序（遍历次数不一定）

如果某一轮没有发生交换，说明已经有序，可以提前结束。

```cpp
void bubbleSort(int arr[], int n)
{
    for(int i = 0; i < n-1; i++)
    {
        bool flag = false;

        for(int j = 0; j < n-1-i; j++)
        {
            if(arr[j] > arr[j+1])
            {
                int temp = arr[j];
                arr[j] = arr[j+1];
                arr[j+1] = temp;
                flag = true;
            }
        }

        if(!flag)
            break;
    }
}
```

## 4.进程间通信方式

## 一、常见的进程间通信方式

主要有 **6 种**：

 1️⃣ **管道（Pipe）**
 2️⃣ **命名管道（FIFO）**
 3️⃣ **消息队列（Message Queue）**
 4️⃣ **共享内存（Shared Memory）**
 5️⃣ **信号量（Semaphore）**
 6️⃣ **信号（Signal）**

## 5.多线程注意什么(资源竞争) 那么有三个线程 可以两个线程读一个线程写吗？？？

多线程编程需要注意 **资源竞争、线程安全、死锁、同步机制** 等问题。如果多个线程同时访问共享资源，就可能产生 **数据竞争（Race Condition）**，所以通常需要使用 **互斥锁、读写锁、信号量等同步机制**。

如果是 **三个线程，其中两个读、一个写**，理论上是可以的，但需要注意同步策略：

- **多个线程同时读是安全的**，因为读操作不会改变数据。
- **写操作必须是独占的**，因为写可能会修改数据。

## 6.说一说用过的qt控件？

在项目中我主要使用的是 Qt Widgets 相关控件，比如界面展示类、输入类和容器类控件。
 比较常用的有：

- **QWidget**：所有界面控件的基类，一般作为窗口或父控件使用。
- **QPushButton**：按钮控件，用于触发用户操作。
- **QLabel**：用于显示文本或图片。
- **QLineEdit**：单行文本输入框。
- **QTextEdit**：多行文本编辑控件。
- **QComboBox**：下拉选择框。
- **QTableWidget**：表格数据显示。
- **QListWidget**：列表数据显示。

随便列举几个

## 7.qt信号和槽的几种连接方式以及各个连接方式的区别？

| 连接方式                 | 是否立即执行 | 槽函数执行线程               |
| ------------------------ | ------------ | ---------------------------- |
| AutoConnection           | 自动判断     | 同线程直接调用，不同线程队列 |
| DirectConnection         | 立即执行     | 发送信号的线程               |
| QueuedConnection         | 进入事件队列 | 接收对象线程                 |
| BlockingQueuedConnection | 阻塞等待     | 接收对象线程                 |
| UniqueConnection         | 防止重复连接 | 取决于其他连接方式           |

## 8.说一说你项目中建了几张表？ 

​	因项目而异

## 9.为什么你的user_id 是主键以及一个优点是什么？

​	在数据库设计中我把 `user_id` 作为主键，是因为 **user_id 能唯一标识每一个用户**，不会重复，也不会为空。使用它作为主键可以保证表中每条记录的唯一性，并且方便通过 user_id 快速定位到某个用户的数据。

一个比较重要的优点是：

**	主键会自动建立索引**，这样在根据 `user_id` 查询用户信息时，查询效率会比较高。

## 10.说一说多态

​	在 **C++** 中，多态指的是**同一个接口在不同对象上表现出不同的行为**。它主要分为两种：一种是**编译时多态**，例如函数重载和模板，在编译阶段就确定调用的函数；另一种是**运行时多态**，通过继承和虚函数实现，使用基类指针或引用调用函数时，程序会在运行时根据对象的实际类型决定执行哪个函数。

## 11.有什么爱好吗？

​	平时喜欢看一看知乎的知识帖子 刷一刷文章 也喜欢健身

### 剩下就是和我聊一下如果去的话工作内容 以及能不能接受加班 。

### 反问这次面试表现如何 怎么去提升？以及多久能够反馈结果。

面试官：技术细节需要再扣扣
大约一个礼拜反馈面试结果