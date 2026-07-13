---
title: chapter2Solution
date: 2026-07-12 22:52:35
tags:
---

本篇是Cpp primer第二章的课后习题blog；

<!--more-->

# 课后习题

## 类型转换

```c++
Exercise 2.3: What output will the following code produce?
unsigned u = 10, u2 = 42;
std::cout << u2 - u << std::endl;
std::cout << u - u2 << std::endl;
int i = 10, i2 = 42;
std::cout << i2 - i << std::endl;
std::cout << i - i2 << std::endl;
std::cout << i - u << std::endl;
std::cout << u - i << std::endl;
std::cout << std::numeric_limits<unsigned int>::max() << std::endl;

```

```
32
4294967264
32
-32
0
0
4294967295
```

- 重点是看第二个值，我计算的时候是使用int的最大值减去了32，但是这样是不对的，因为是要对$2^{32}$取模，不是对最大值取模；   就像是之前的-1赋值给unsigned char时也是对256取模，所以是256 - 1 = 255；256是${2^8}$;
-  还要记忆一下C++中如何打印出某个类型数据的最大值和最小值；
