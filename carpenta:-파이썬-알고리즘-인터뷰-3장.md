# 파이썬

## Ref
- PEP(Python Enhancement Proposals): 새로운 기능을 제안하고 개선하는 프로세스 (http://www.python.org/dev/peps)

## 인덴트
- 구글 가이드라인에서는 4칸 들여쓰기 제안
- PEP 8 이후 부터는 위 기준을 준수

## 네이밍 컨벤션
- PEP 8, Snake Case 
```python
# Camal Case
camelCase: int = 1
# Snake Case
snake_case: int = 1
```
- PEP 484, Type Hint
```python
a: str = "1"
b: int = 1

def fn(a: int) -> bool:
    pass

# 아래 예시처럼 MyPy 를 사용하면 Type 체크를 해준다
$ pip install mypy
$ mypy solution.py
```
- 리스트 컴프리헨션 : 기존 리스트를 기반으로 새로운 리스트를 만든다.
```python
# 함수형 기능 및 람다식 사용 가능.
>>> list(map(lambda x: x + 10, [1,2,3]))
# python 고유의 list comprehension, 람다식보다 가독성이 좋다.
>>> [n * 2 for n in range(1, 10+1) if n % 2 == 1]
# original dict 를 복사해서 a dict 를 만드는 코드
>>> a = {k: v for k, v in original.items()}
```
