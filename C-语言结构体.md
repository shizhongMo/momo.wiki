# C 语言 结构体：定义类型 + 定义变量 的 3 种写法

## 写法 1：先定义结构体**类型**，后面单独定义变量（最推荐，工程常用）

运行

```
// 定义结构体类型：struct Student 【这是类型名，不是变量】
struct Student
{
    char name[20];
    int age;
    float score;
};

// 用上面定义好的类型，创建结构体变量 stu1、stu2
struct Student stu1;
struct Student stu2;
```

> 
> 理解：`struct Student` = 类型（类似 int）；`stu1` = 变量名

## 写法 2：定义结构体类型的同时，直接定义变量

运行

```
struct Student
{
    char name[20];
    int age;
} stu1, stu2; // 紧跟大括号后面写变量名

// 还可以继续新增同类型变量
struct Student stu3;
```

## 写法 3：匿名结构体（没有结构体标签，只能在这里定义变量，后面不能再新建变量，少用）

运行

```
struct
{
    char name[20];
    int age;
} stu1, stu2;
// ❌ 后面不能再写 struct xxx stu3; 没有类型名
```

## typedef 简化（嵌入式 / GD32、PLC 开发大量用！）

把 `struct Student` 起别名 `StudentType`，以后不用每次写`struct`

运行

```
typedef struct
{
    char name[20];
    int age;
} StudentType;  // StudentType 是新类型名

StudentType stu1; // 直接定义变量，简洁，工业代码最常见
```

## 访问结构体成员

运行

```
stu1.age = 20;
stu1.score = 95.5f;
```

如果是**结构体指针**，用 `->`

运行

```
StudentType *pStu = &stu1;
pStu->age = 22;
```

## 一句话区分

- **结构体标签 / 类型名**：`struct Student`，描述这一类数据长什么样
- **变量名**：`stu1`，是这个类型的实例，占用内存

你是要 GD32 单片机里面用的结构体吗？我可以顺便写结构体指针或者结构体数组例子。

复制

朗读追问

typedef struct tagNODE_S { } NODE_S; 这种呢？

# `typedef struct tagNODE_S{ } NODE_S;` 完整解析

运行

```
typedef struct tagNODE_S
{
    //成员写这里
} NODE_S;
```

## 拆解

1. **`tagNODE_S`**：结构体**标签名（tag）**，不是类型，属于`struct tagNODE_S`这个原生结构体标识。
2. **`NODE_S`**：`typedef`起的**别名（新类型名）**。

等价理解：

- 原生类型：`struct tagNODE_S`
- 简写别名：`NODE_S`

> 
> 定义变量两种写法，**效果完全一样**

运行

```
struct tagNODE_S node1;
NODE_S node2;       // 推荐，代码简洁，嵌入式常用
```

## 完整带成员示例

运行

```
typedef struct tagNODE_S
{
    int id;
    float val;
} NODE_S;

NODE_S node;          // 结构体变量
NODE_S *pNode;        // 结构体指针
```

## ✅ 这个写法经典用途：**链表（前向声明）**

这种 `tagXXX` 命名方式，最常见就是链表，结构体里面包含**自身类型的指针**：

运行

```
typedef struct tagNODE_S
{
    int data;
    struct tagNODE_S *pNext;  // 这里必须写 struct tagNODE_S*
} NODE_S;
```

> 
> ⚠️重点：在结构体大括号内部，`NODE_S`这个别名**还没有生效**！
> 内部写指针，**不能写 `NODE_S *pNext`**，必须用原始标签 `struct tagNODE_S *pNext`。
> 结构体大括号结束后，NODE_S 别名才可用。

## 和匿名 typedef 结构体对比

运行

```
// 匿名版本，没有tag，不能实现链表自引用
typedef struct
{
    int data;
    // NODE_S *pNext;  // 编译报错，没有标签，无法写自引用指针
} NODE_S;
```

## 命名惯例（工业代码、GD32 / 嵌入式通用）

- `tagNODE_S`：tag 前缀，代表**结构体标签**，只用于结构体内部自引用
- `NODE_S`：S 一般代表 Struct，作为对外使用的类型别名

### 一句话总结

`struct tagNODE_S` 是原生结构体；`NODE_S`是 typedef 别名。
**有 tag 的这种写法，最大价值：支持结构体里面放自己类型的指针（链表、树节点）。**
