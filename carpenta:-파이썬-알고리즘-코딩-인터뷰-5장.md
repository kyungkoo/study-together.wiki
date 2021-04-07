# 5장. 리스트, 딕셔너리


## 리스트
- 데이터를 순서대로 저장, mutable, 내부적으로 동적 배열로 구현

### 리스트의 주요 연산과 시간 복잡도
- len(a)          : O(1)
- a[i]            : O(1)
- a[i:j]          : O(k)
- elem in a       : O(n)
- a.count(elem)   : O(n)
- a.index(elem)   : O(n)
- a.append(elem)  : O(n)
- a.pop()         : O(1)
- a.pop(0)        : O(n)
- del a[i]        : O(n)
- a.sort()        : O(n log n)
- min(a), max(a)  : O(n)
- a.reverse()     : O(n)


### 리스트 활용 방법
- 선언
```python
>>> a = list()
>>> a = []
```

- slicing
```python
>>> a = [1,2,3,5,4, 'hello', True]
>>> a[1:3]
[2,3]
>>> a[:3]
[1,2,3]
>>> a[4:]
[4, 'hello', True]
>>> a[1:4:2]
[2, 5]
```

- Index Error
```python
try:
    print(a[9])
except IndexError:
    print('out of bound')
```


### 리스트의 특징
- 리스트는 객체로 되어 있고, 모든 자료형을 포인터로 연결한다.




## 딕셔너리
- key/value 구조, 내부적으로 hash table 로 구현되어 있음.
- python3.7+ 에서는 순서유지 됨, python3.6 이하버전에서는 collections.OrderedDict() 로 순서 유지되는 dict 사용 가능.

### 주요 연산과 시간 복잡도
- len(a)          : O(1)
- a[key]          : O(1)
- a[key] = value  : O(1)
- key in a        : O(1)

### 딕셔너리 활용
- 선언
```python
d = dict()
d = {}
```

- KeyError
```python
try:
    print(d['key-x'])
except KeyError:
    print('not exists')
```

- foreach
```python
for k, v in d.items():
    print(k, v)
```

- 삭제
```python
del d['key1']
```


### 딕셔너리 모듈
- defaultdict : 없는 키값에 대한 연산을 시도할때 기본값을 자동으로 대입해준다.
```python
>>> d = collections.defaultdict(int)
>>> d['A'] = 5
>>> d['B'] = 4
>>> d
defaultdict(<class 'int'>, {'A': 5, 'B': 4})
>>> d['C'] += 1
>>> d
defaultdict(<class 'int'>, {'A': 5, 'B': 4, 'C': 1})
```

- Counter : 아이템 갯수를 계산해서 dict 로 반환
```python
>>> a = [1,2,3,4,5,5,5,6,6]
>>> b = collections.Counter(a)
>>> b
Counter({5: 3, 6: 2, 1: 1, 2: 1, 3: 1, 4: 1})
>>> b.most_common(2)
[(5, 3), (6, 2)]
```


- OrderedDict : 선언 순서대로 데이터를 저장
```python
>>> d = collections.OrderedDict({'b': 4, 'a': 3, 'c': 1})
>>> d
OrderedDict([('b', 4), ('a', 3), ('c', 1)])
```

