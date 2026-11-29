# 컨트롤 제트 (Control Z) — Python & C#

## 1. 문제 설명 (Problem Description)

공백으로 구분된 숫자와 `Z`로 구성된 문자열 `s`가 주어진다. 숫자는 순서대로 더하고, `Z`가 나오면 직전에 더한 숫자를 취소한다. 최종 합계를 반환한다.

- 문자열 길이: 1~200
- 숫자 범위: -999~999
- `Z`로 시작하거나 `Z`가 연속해서 등장하지 않는다.
- 원본 문자열에는 앞뒤 공백이나 연속 공백이 없다.

## 2. 입출력 예시 (Examples)

| 입력 `s` | 반환값 |
|---|---:|
| `"1 2 Z 3"` | 4 |
| `"10 20 30 40"` | 100 |
| `"10 Z 20 Z 1"` | 1 |
| `"10 Z 20 Z"` | 0 |
| `"-1 -2 -3 Z"` | -3 |

---

## 3. Python 풀이 (Regular Expression)

```python
import re

def solution(s):
    # Z와 바로 앞의 정수를 함께 제거
    s = re.sub(r"-?\d+ Z", "", s)

    # 공백으로 분리하고 정수로 변환하여 합산
    return sum(int(x) for x in s.split())
```

### 한 줄 풀이

```python
import re

def solution(s):
    return sum(map(int, re.sub(r"-?\d+ Z", "", s).split()))
```

### 주요 문법

| 문법 | 설명 |
|---|---|
| `re.sub(pattern, replacement, string)` | 정규표현식에 일치하는 문자열을 치환하여 반환 |
| `r"..."` | 원시 문자열(Raw String) |
| `split()` | 연속 공백과 앞뒤 공백을 처리하며 빈 항목 제외 |
| `map(int, ...)` | 각 항목을 정수로 변환 |
| `sum(...)` | 모든 항목의 합계; 빈 입력은 0 |

---

## 4. C# 풀이 (LINQ) — 추천

정규표현식 없이 다음 항목이 `Z`인 숫자를 제외하는 방법이다. 문제에서 `Z`가 연속하지 않고 첫 항목이 `Z`가 아니므로 유효하다.

```csharp
using System;
using System.Linq;

public class Solution {
    public int solution(string s) {
        string[] tokens = s.Split(' ');

        return tokens
            // Z 자체와 바로 뒤에 Z가 있는 숫자를 제외
            .Where((x, i) => x != "Z" &&
                (i == tokens.Length - 1 || tokens[i + 1] != "Z"))
            // 남은 문자열을 정수로 변환하여 합산
            .Sum(x => int.Parse(x));
    }
}
```

| LINQ 문법 | 설명 |
|---|---|
| `Where((x, i) => ...)` | 원소 x와 인덱스 i를 이용하여 필터링 |
| `x != "Z"` | Z 자체 제외 |
| `i == tokens.Length - 1` | 마지막 항목인지 확인 |
| `||` | 단락 평가(Short-circuit): 마지막 항목이면 다음 인덱스에 접근하지 않음 |
| `Sum(x => int.Parse(x))` | 남은 항목을 정수로 변환하여 합산 |

### C# 정규표현식 + LINQ 대안

```csharp
using System;
using System.Linq;
using System.Text.RegularExpressions;

public class Solution {
    public int solution(string s) {
        return Regex.Replace(s, @"-?\d+ Z", "")
            .Split(' ', StringSplitOptions.RemoveEmptyEntries)
            .Sum(x => int.Parse(x));
    }
}
```

`Sum(x => int.Parse(x))`는 메서드 그룹을 사용하여 `Sum(int.Parse)`로도 표현할 수 있다.

---

## 5. 정규표현식 분석 (Regular Expression)

패턴: `-?\d+ Z`

| 요소 | 의미 |
|---|---|
| `-?` | 마이너스 기호가 0개 또는 1개 |
| `\d+` | 숫자가 1개 이상 |
| ` Z` | 공백과 문자 Z |

`"1 2 Z 3"` → `"1  3"` → `["1", "3"]` → `4`

## 6. 오류 분석 (Troubleshooting)

- `?+\d+ Z`: 반복 기호 앞에 대상이 없어 잘못된 정규표현식이다.
- `-?\d+`: Z를 남기고 모든 숫자를 제거한다. Z가 남으면 정수 변환에서 Python은 `ValueError`, C#은 `FormatException`이 발생한다.
- Python의 `re.sub()`는 원본을 변경하지 않으므로 반환값을 저장해야 한다.
- Python의 `split("")`는 `ValueError: empty separator`를 발생시킨다.
- Python의 `re.split()`에는 패턴과 대상 문자열이 필요하다.
- Python의 `split(" ")` 및 C#의 기본 `Split(' ')`은 연속 공백에서 빈 항목을 생성할 수 있다. 치환 후에는 각각 `split()`과 `StringSplitOptions.RemoveEmptyEntries`를 사용한다.
- 프로그래머스의 **허용되지 않는 시스템 호출입니다** 메시지는 정확한 채점 환경을 확인하지 못했으므로 원인을 단정할 수 없다. 정규표현식이 없는 LINQ 풀이를 우선 제출해 볼 수 있다.

---

## 7. 스택 풀이 (Stack) — Python

```python
def solution(s):
    stack = []
    for x in s.split():
        if x == "Z":
            stack.pop()
        else:
            stack.append(int(x))
    return sum(stack)
```

스택은 후입선출(LIFO) 구조로 마지막에 추가한 숫자를 취소하기 적합하다.

## 8. Python과 C# 비교

| 기능 | Python | C# |
|---|---|---|
| 정규표현식 치환 | `re.sub()` | `Regex.Replace()` |
| 정규표현식 문자열 | `r"..."` | `@"..."` |
| 문자열 분리 | `split()` | `Split()` |
| 빈 항목 제외 | 인자 없는 `split()` | `StringSplitOptions.RemoveEmptyEntries` |
| 필터링 | 제너레이터 / `filter()` | `Where()` |
| 정수 변환 | `int()` | `int.Parse()` |
| 합계 | `sum()` | `Sum()` |

## 9. 복잡도 및 결론

문자열 길이를 n으로 정의하면 위 풀이들은 주어진 입력 조건에서 시간 O(n), 공간 O(n)이다. C# LINQ 방식은 토큰 배열을 사용하며 별도의 필터링 결과 배열을 생성하지 않는다. Python은 간결한 정규표현식 풀이와 스택 풀이를, C#은 인덱스 기반 LINQ 풀이를 복습하는 것을 추천한다.

참고: C# 코드는 실제 프로그래머스 채점 환경에서 실행 검증하지 않았다.
