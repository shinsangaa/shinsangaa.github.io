---
layout: single
title: "KeyError"
date: "2026-10-01 15:00:00 +0900"
categories: [error-notes]
tags: ["데이터분석"]
toc: true
---

# KeyError 발생 경우

`cctv.py`

- 오차가 가장 큰 상위 10개 구의 이름을 텍스트로 그래프에 표시

```python
for n in range(10) :
plt.text(df_sort['인구수'][n] * 1.02, df_sort['소계'][n] * 0.98, df_sort.index[n], fontsize=15)
```

- 터미널창
```powershell
plt.text(df_sort['인구수'][n] * 1.02, df_sort['소계'][n] * 0.98, df_sort.index[n], fontsize=15)
raise KeyError(key) from err
KeyError: 0
```


## KeyError 발생 이유
- `df_sort['인구수'][n]`: n번째 값이 아니라 "이름표가 n"인 값을 찾는다.

## 해결​ 방법
- `.iloc[n]` 추가

```python
for n in range(10) :
    plt.text(df_sort['인구수'].iloc[n] * 1.02, df_sort['소계'].iloc[n] * 0.98, df_sort.index[n], fontsize=15)
```
​
