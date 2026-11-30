---
layout: single
title: "1. 파이썬 입출력, 클래스"
date: "2026-09-27 15:00:00 +0900"
course_date: '2026-09-27'
categories: [python]
tags: ["Python"]
toc: true
---

## 1. 오늘 배운 내용

- **수업 주제:** 파이썬의 입출력, 클래스
- **핵심 개념:** 함수, 입출력, 클래스
- **교재:** 점프 투 파이썬 (위키독스) 4장 ~ 5-1장

## 2. 핵심 개념 정리
### 1. 파이썬의 입출력
#### (1) 함수
- 함수
    ```python
    def add_and_mul(a,b):
        return a+b
        return a\*b

    result = add_and_mul(2, 3)
    ```

- 실행 결과
    ```powershell
    print(result)
    5
    ```
    - 두 번째 return문은 실행되지 않는다.
    - 함수는 return문을 만나는 순간, 반환값 반환한 다음 함수를 빠져나온다.

- `vartest_return.py`
    ```python
    a = 1
    def vartest(a):
        a = a + 1
        return a

    a = vartest(a)
    print(a)
    ```
​
- `vartest_global.py`

    ```python
    a = 1
    def vartest():
        global a # 함수 안에서 함수 밖의 a 변수를 직접 사용
        a = a + 1

    vartest()
    print(a)
    ```
    - 프로그래밍 시 global 명령어 사용하지 않는 게 좋음. 함수는 독립적으로 존재하는 게 좋다.
    - 외부변수에 종속적인 함수는 좋은 함수가 아니다.
    - 함수가 숫자나 문자열을 받을 때는 함수 안에서 변경해도 함수 밖의 원래 값에는 영향을 주지 않음
    - 그러나 리스트나 딕셔너리 같은 자료형은 함수에 전달하면 원본이 변경될 수 있다.

#### (2) 파일 읽고 쓰기

- 한글 파일 쓰기
    ```python
    with open('한글파일.txt', 'w', encoding="utf-8") as f:
        f.write('안녕하세요, 파이썬!')
    ```
- 한글 파일 읽기
    ```python
    with open('한글파일.txt', 'r', encoding="utf-8") as f:
        content = f.read()
        print(content)
    ```
- 한글이 포함된 파일을 다룰 땐 인코딩 명시하는 것이 좋다.


### 2. 클래스

- 객체에 first, second와 같은 초깃값 설정할 필요 있을 땐 setdata 호출하여 초깃값 설정하기보다 생성자를 구현하는 것이 안전한 방법이다.
- 생성자(constructor): 객체가 생성될 때 자동호출되는 메서드
- ​계산기: 생성자 구현함
    ```python
    class FourCal:
        def __init__(self, first, second):
            self.first = first
            self.second = second
        def setdata(self, first, second):
            self.first = first
            self.second = second
        def add(self):
            result = self.first + self.second
            return result
        def mul(self):
            result = self.first \* self.second
            return result
        def sub(self):
            result = self.first - self.second
            return result
        def div(self):
            result = self.first / self.second
            return result
    ```

    ```python
    a = FourCal() # TypeError
    a = FourCal(4, 2)
    ```

- 메서드 오버라이딩 (method overriding)
    ```python
    class SafeFourCal(FourCal):
        def div(self):
            if self.second == 0:
                return 0
            else:
                return self.first / self.second
    ```
    - 부모 클래스에 있는 메서드를 동일한 이름으로 다시 만드는 것
    - 메서드 오버라이딩 하면 부모 클래스의 메서드 대신 오버라이딩한 메서드가 호출된다.
