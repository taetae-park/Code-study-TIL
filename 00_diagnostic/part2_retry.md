# 진단 Part 2 재도전 기록

풀이 장소: Claude 아티팩트 "파이썬 풀이장" (2026-12-22부터 노트북 대신 사용)

| 문제 | 확인한 개념 | 결과 | 확신도 | 힌트 | 시간 |
|---|---|---|---|---|---|
| 1. print와 None | print vs return, 실행 순서 | × (오류 이유는 방향 맞음) | 확실 | Level 2 | 약 4분 |
| 2. x, y = y, x | 튜플 언패킹 | 풀이 전 | | | |
| 3. 딕셔너리 안의 리스트 | 출력 모양 | 풀이 전 | | | |
| 4. 동점자, for문 한 번으로 | 최댓값 갱신 + 초기화 | 풀이 전 | | | |

---

## 1. print와 None (2026-12-22)

```python
def double_print(n):
    print(n * 2)

print(double_print(3) + 1)
```

**내 예측**
```
None
```

**실제 결과**
```
6
TypeError: unsupported operand type(s) for +: 'NoneType' and 'int'
```

**내 설명 (원문)**
> 함수 안에 return이 없어서 1을 더할 수 없다
> 그런데 왜 6이 찍히는지는 아직도 모르겠다

**피드백**
- return이 없는 함수는 `None`을 돌려주고, `None + 1`을 계산할 수 없어서 `TypeError`가 난다.
- `print`와 `return`은 서로 상관없는 일이다. 함수를 부르면 안쪽 줄이 실행되므로, return이 없어도 함수 안의 `print`는 찍힌다.
- 실행 순서
  1. 바깥 `print`는 괄호 안의 값이 정해질 때까지 기다린다.
  2. `double_print(3)` 호출 → 함수 안의 `print`가 `6`을 찍는다.
  3. return이 없으므로 `double_print(3)` 자리는 `None`이 된다.
  4. `None + 1`에서 `TypeError`. 바깥 `print`는 실행되지 못한다.

**확인 질문 (2026-12-22)**
```python
def hello():
    print("안녕")
    return 3

print(hello() + 1)
```
- 내 답: `"안녕"` 다음 줄에 `4`
- 결과: △. 실행 순서와 반환값 계산은 정확함. 출력 모양만 다름: 문자열을 바로 print하면 따옴표 없이 `안녕`으로 찍힌다.
