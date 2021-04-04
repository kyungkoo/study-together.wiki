# 파이썬 알고리즘 인터뷰

## 2부 파이썬

### 테스트 코드
- [code](https://gist.github.com/kyungkoo/e29e446a917c7273deadd8b8ab0450e5)

### 인덴트
- 공백 4칸 이 국룰
- [PEP8](https://www.python.org/dev/peps/pep-0008/) 을 기반으로 한다

### 네이밍 컨벤션
- 변수명은 스네이크 케이스가 국룰
- 클래스명은 카멜 케이스로 하고 있음

### 타입 힌트
- PEP 484 문서에 추가
- python 3.5 에 추가됨
- `변수명: type` 으로 선언

```python
# 변수
a: str = "1"

# 함수
def fn(a: int) -> bool:
```

### 리스트 컴프리헨션
- 

### 제러레이터
- 루프의 반복 동작을 제어할 수 있는 루틴 형태
- `yield` 를 사용
- 제너레이터를 활용하는 대표 함수로 `range()` 가 있음

### enumerate
- 순서가 있는 자료형을 인덱스를 포함한 enumerate 객체로 반환

```python
a = [1,2,3,4,5]

# index 와 값을 한번에 확인하려면
for i, v in enumerate(a):
    print("index:", i)
    print("vlaue:", v)

```
