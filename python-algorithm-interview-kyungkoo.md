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

### print 함수

```python
# 기본적으로 여러 값을 출력하면 값 사이는 공백으로 구분된다
print('A', 'B') # print('A','B') 도 마찬가지
>>> A1 A2

# 다른 값으로 구분하고자 할때에는 sep 옵션을 사용하자
print('A', 'B', sep='&')
>>> A&B

# print 함수는 항상 줄바꿈을 수행한다. 이를 변경하고자 할 때에는 end 옵션을 사용한다
print('A', 'B', end='')
print('C','D')
>>> A BC D

# 리스트를 출력할때는 join 함수를 사용해서 출력하는것도 방법이다
ex = ['나는', '공부를', '한다']
print(' '.join(ex))
>>> 나는 공부를 한다

# formatting 하는 방법은 여러가지가 있으며 아래는 그 중 하나
first_name = 'kyungkoo'
last_name = 'kang'

print('{0}-{1}'.format(last_name, first_name))
>>>kang-kyungkoo

# 3.6 이후 버전에서는 아래와 같이 f-string 방식을 지원하며, 속도가 좀 더 빠르다고 함
print(f'{last_name}_{first_name}')
>>>kang_kyungkoo
```

## [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)
- 실용적인 관점에서 좋은 파이썬 코드를 작성하는데 도움을 줌
