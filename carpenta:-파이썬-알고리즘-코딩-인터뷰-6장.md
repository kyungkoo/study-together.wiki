# 6장. 문자열 조작
---

## Q1. 유효한 팰린드롬
- 팰린드롬(Palindrome): 앞뒤가 똑같은 단어나 문장.

### 문제
> 주어진 문자열이 팰린드롬인지 확인하라. 대소문자를 구분하지 않으며, 영문자와 숫자만을 대상으로 한다.

### 풀이1
```python
def solve(s):
    strs = [c.lower() for c in s if c.isalnum()] # 문자와 숫자만 걸러낸다.

    # 팰린들롬 여부 판별
    while len(strs) > 1:
        if strs.pop(0) != strs.pop():
            return False
    return True
```

### 풀이2
```python
def solve(s):
    # deque 를 이용해서 성능을 올린다 (list 의 pop 은 상대적으로 성능이 안좋다)
    strs = collections.deque()
    for c in s:
        if c.isalnum():
            strs.append(char.lower())

    while len(strs) > 1:
        if strs.popleft() != strs.pop():
            return False
    return True
```

### 풀이3
```python
def solve(s):
    s = s.lower()
    strs = re.sub('[^a-z0-9]', '', s)
    
    # slicing 을 이용해서 reverse string 을 만들어서 비교, slicing 은 내부적으로 c 로 구현되어 있어 좀더 빠르다.
    return strs == strs[::-1]  
```


### 풀이4
```cpp
# c 로 구현
bool solve(char *s) {
  int bias_left = 0;
  int bias_right = 1;

  int str_len = strlen(s)
  for (int i = 0; i < str_len; i++) {
    while (!isalnum(s[i + bias_left])) {
      bias_left;
      if (i + bias_left == str_len) return true;
    }
    while (!isalnum(s[str_len - i - bias_right])) {
      bias_right++;
    }
    if (i + bias_left >= str_len - i - bias_right) {
      break;
    }

    // 팰린드롬 비교
    if (tolower(s[i + bias_left]) != tolower(s[str_len - i - bias_right])) {
      return false;
    }
  }
  return true;
}
```

### 성능 비교
- python list: 304ms
- python deque: 64ms
- python slice: 36ms
- c: 4ms



## Q2. 문자열 뒤집기
### 문제
> 문자열을 뒤집는 함수를 작성하라. 입력값은 문자 배열이며, 리턴 없이 리스트 내부를 직접 조작하라.

### 풀이1. 투 포인터
```python
def solve(s: List[str]) -> None:
    left, right = 0, len(s) - 1
    while left < right:
        s[left], s[right] = s[right], s[left]
        left += 1
        right += 1
```

### 풀이2. 좀더 파이썬 스럽게
```python
def solve(s: List[str]) -> None:
    s.reverse()  # 기존 s 를 뒤집어서 저장해놓는다. s[:] = s[::-1] 을 활용해도 된다.
```


### 성능비교
- 투 포인터: 216ms
- 좀더 파이썬 스럽게: 208ms



## Q3. 로그파일 재정렬

### 문제
> 로그를 재정렬 하라. 기준은 다음과 같다.
> 1. 로그의 가장 앞부분은 식별자다.
> 2. 문자로 구성된 로그가 숫자 로그보다 앞에 온다.
> 3. 식별자는 순서에 영향을 끼치지 않지만, 문자가 동일할 경우 식별자 순으로 한다.
> 4. 숫자 로그는 입력 순서대로 한다.

### 풀이1. 람다 + 연산자
```python
def solve(s: List[str]) -> None:
    
```


## 아직 남았다..
- [ ] TODO: Q3
- [ ] TODO: Q4
- [ ] TODO: Q5
- [ ] TODO: Q6
- [ ] TODO: 유니코드와 UTF-8