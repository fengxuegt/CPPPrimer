---
title: chapter2a
date: 2026-07-12 22:48:59
tags:
- CPP Primer
- 
---

本篇是Cpp primer的第二章学习笔记blog；

<!--more-->

# 学习笔记

## 如何选取数据类型？

- 如果你确定值是非负的，那么就使用unsigned 类型；
- 整型的第一选择是int，如果你必须使用更大的整型，那么使用long long；
- 不要在算术表达式中使用char和bool，如果非要使用char来表示整数的话，那么就明确声明是signed  or  unsigned；
- 浮点数就直接使用double，float和double的消耗几乎相同，long Double几乎不用，因为消耗太大了；

## 类型转换

- 如果赋值时超过范围，等于对无符号整数进行取模；例如对unsigned char进行赋值时，-1会变成255；
- **但是还是建议避免未定义或者是依赖于编译器实现的行为**；

- unsigned类型和signed类型一起运算时，会自动全部转换为unsigned类型；会导致很多错误
- **因此建议不要混合使用unsigned和signed类型的数字**





