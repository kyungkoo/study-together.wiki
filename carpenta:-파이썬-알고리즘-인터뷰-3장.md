# 파이썬


## 파이썬 문법
### Refs
- PEP(Python Enhancement Proposals): 새로운 기능을 제안하고 개선하는 프로세스 (http://www.python.org/dev/peps)

### 인덴트
- 구글 가이드라인에서는 4칸 들여쓰기 제안
- PEP 8 이후 부터는 위 기준을 준수


### 네이밍 컨벤션

- PEP 8, Snake Case 
```python
# Camal Case
camelCase: int = 1
# Snake Case
snake_case: int = 1
```

### Type Hint
- PEP 484
```python
a: str = "1"
b: int = 1

def fn(a: int) -> bool:
    pass

# 아래 예시처럼 MyPy 를 사용하면 Type 체크를 해준다
$ pip install mypy
$ mypy solution.py
```

### 리스트 컴프리헨션 
- 기존 리스트를 기반으로 새로운 리스트를 만든다.
```python
# 함수형 기능 및 람다식 사용 가능.
>>> list(map(lambda x: x + 10, [1,2,3]))
# python 고유의 list comprehension, 람다식보다 가독성이 좋다.
>>> [n * 2 for n in range(1, 10+1) if n % 2 == 1]
# original dict 를 복사해서 a dict 를 만드는 코드
>>> a = {k: v for k, v in original.items()}
```

## 제네레이터 
- 함수 결과로 iterator 제공
```python
# 자연수값을 순차적으로 생산하는 함수 작성
def get_natural_number():
    n = 0
    while True:
        n += 1
        yield n

type(get_natural_number())  # <type 'generator'>

g = get_natural_number()
for _ in range(0, 100):
    print(next(g))
# 1 ~ 100 까지 숫자가 출력된다
```

### range
```python
# range 는 내부적으로 generator 를 활용하는 class 이다.
type(range(0, 10))  # <class 'range'> (python3.x 기준)
# generator 는 데이터를 미리 eval 하지 않아, 메모리 점유율이 작아서 효율적이다.
a = [n for n in range(100000)]
b = range(100000)
len(a) == len(b)  # True
sys.getsizeof(a)  # 869764
sys.getsizeof(b)  # 48
```

### 이뉴머레이터 
- 순서가 있는 자료형(list, set, tuple)을 index 포함한 순서가 있는 자료형인 enumerator 로 전환
```python
>>> a = [1,2,3]
>>> enumerator(a)
<enumerator object at 0x...>
>>> list(enumerator(a))
[(0,1), (1,2), (2,3)] 

for i, v in enumerator(a):
    print(i, v)
```

### // 나눗셈 연산자 
- PEP 238
```
>>> 5 / 3 
1.666666666667
>>> type(5 / 3)
<class 'float'>
>>> 5 // 3
1
>>> type(5 // 3)
<class 'int'>
>>> int(5 / 3)
1
# 나머지
>>> 5 % 3
2
# 몫과 나머지
>>> divmod(5, 3)
(1, 2)
```

### print
- python2.x 에서는 statement python3.x 에는 function 으로 변경되었다.
```python
# 여러요소 한번에 출력
print('a', 'b')
# a b

# sep 사용
print('a', 'b', sep=',')
# a,b

# 줄바꿈 강제로 없애기
print('aa', end=' ')
print('bb')
# aa bb

# join 으로 묶어서 처리
a = ['A', 'B']
print(' '.join(a))
# A B

# format (3.6+ 이상 기준)
print('{0}: {1}'.format(idx+1, fruit))
print('{}: {}'.format(idx+1, fruit))
print(f'{idx+1: {fruit}')
```


### pass
- intent 오류를 피하고 코드 구현을 나중에 하기위해 공백을 만들어 둘때 사용
```python
def MyClass(object):
    def method_a(self):
        # something todo
        pass
    def method_b(self):
        print("Method B")
c = MyClass()
```

### locals
- 로컬 심볼 테이블을 가져오는 메소드
```python
import pprint
pprint.pprint(locals())
```

## 코딩 스타일

### Refs
- <클린 코드> (로버트 C. 마틴)
- <프로그래밍 수련법> (브라이언 W. 커니핸, 롭 파이크)
- PEP 8 (https://www.python.org/dev/peps/pep-0008)
- 구글 파이썬 스타일 가이드 (http://google.github.io/styleguide/pyguide.html)

### 변수명과 주석
- 파이썬의 경우 주석을 포함하는것이 가독성이 높은 것으로 보인다.
- 되도록이면 영어로 달자.

### 리스트 컴프리헨션
- 여러 구문을 모두 한줄에 적으면 가독성이 떨어진다.

### 구글 파이썬 스타일 가이드
- 함수 기본값으로 가변객체를 사용하지 말것 (함수 내부에서 값을 수정하면 기본값이 수정된다)
- implicit 구문을 사용하자
- 최대 줄 길이는 80자

## 파이썬의 철학
- Zen of Python: 팀 피터스가 정의한 내용이며 아래와 같이 입력하여 확인할 수 있다.
```python
>>> import this
The Zen of Python, by Tim Peters

Beautiful is better than ugly.
Explicit is better than implicit.
Simple is better than complex.
Complex is better than complicated.
Flat is better than nested.
Sparse is better than dense.
Readability counts.
Special cases aren't special enough to break the rules.
Although practicality beats purity.
Errors should never pass silently.
Unless explicitly silenced.
In the face of ambiguity, refuse the temptation to guess.
There should be one-- and preferably only one --obvious way to do it.
Although that way may not be obvious at first unless you're Dutch.
Now is better than never.
Although never is often better than *right* now.
If the implementation is hard to explain, it's a bad idea.
If the implementation is easy to explain, it may be a good idea.
Namespaces are one honking great idea -- let's do more of those!
```
