---
layout: single
title: "ImportError"
date: "2026-10-01 15:00:00 +0900"
categories: [error-notes]
tags: ["데이터분석"]
toc: true
---

# ImportError 발생 경우

## 라이브러리 미설치 시 발생

`cctv.py`

- 엑셀파일 읽기
- 3번째 줄 부터 데이터를 읽기(header=2)
- 필요한 특정 열 (B, D, G, J, N)만 가져오는 코드이다.

```python
pop_Seoul = pd.read_excel('20261001/cctv_data/01. population_in_Seoul.xls',
header = 2,
usecols = 'B, D, G, J, N')
```

- 코드 실행 시 ImportError 발생

```powershell
ImportError: `Import xlrd` failed. Install xlrd >= 2.0.1 for xls Excel support Use pip or conda to install the xlrd package.
```
​
## 해결 방법
- xlrd 외부 라이브러리 설치가 필요하다.

## 터미널창에 입력

```powershell
pip install xlrd
```
