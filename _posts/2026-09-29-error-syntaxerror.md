---
layout: single
title: "SyntaxError"
date: "2026-09-29 15:00:00 +0900"
categories: [error-notes]
tags: ["Python"]
toc: true
---

# SyntaxError 발생 경우

## 입력값을 int나 float로 바꾸지 않고 숫자와 연산한 경우

- input() 은 기본적으로 문자열로 받는다.

```python
in = input('입력 : ')
a = in + 10
print(a)
```

```python
in = int(input(‘입력 : ’)) # 입력값을 정수로 변경
```
​
