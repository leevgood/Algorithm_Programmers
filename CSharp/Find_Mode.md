# 최빈값 구하기 (Finding the Mode)

## 1. 문제 설명 (Problem Description)

정수 배열 `array`에서 가장 많이 등장하는 값인 **최빈값(Mode)**을 반환합니다. 최빈값이 여러 개라면 `-1`을 반환합니다.

### 제한사항

- `0 < array.Length < 100`
- `0 ≤ array[i] < 1000`
- 배열은 비어 있지 않습니다.

## 2. 핵심 알고리즘 (Algorithm)

1. 동일한 숫자끼리 그룹화하여 등장 횟수를 계산합니다.
2. 가장 큰 등장 횟수를 구합니다.
3. 최대 등장 횟수를 가진 숫자들을 찾습니다.
4. 해당 숫자가 하나이면 그 값을, 여러 개이면 `-1`을 반환합니다.

---

## 3. C# 풀이 (LINQ)

```csharp
using System.Linq;

public class Solution
{
    public int solution(int[] array)
    {
        // 숫자별로 그룹화하고 등장 횟수를 계산합니다.
        var counts = array.GroupBy(x => x)
                          .Select(g => new { Value = g.Key, Count = g.Count() })
                          .ToArray();

        // 가장 큰 등장 횟수를 구합니다.
        int maxCount = counts.Max(x => x.Count);

        // 최대 등장 횟수를 가진 숫자만 추출합니다.
        int[] modes = counts.Where(x => x.Count == maxCount)
                            .Select(x => x.Value)
                            .ToArray();

        // 최빈값이 하나일 때만 해당 값을 반환합니다.
        return modes.Length == 1 ? modes[0] : -1;
    }
}
```

### 주요 메서드 및 문법

| 메서드 / 문법 | 설명 |
| --- | --- |
| `GroupBy(x => x)` | 같은 값을 가진 원소들을 그룹화 |
| `g.Key` | 그룹을 대표하는 숫자 |
| `g.Count()` | 그룹 내 원소 개수 |
| `Select()` | 각 원소를 원하는 형태로 변환 |
| `new { Value, Count }` | 익명 형식(Anonymous Type)으로 값과 횟수를 표현하는 개념 |
| `Max()` | 가장 큰 등장 횟수 반환 |
| `Where()` | 조건을 만족하는 원소만 필터링 |
| `ToArray()` | 쿼리 결과를 배열로 구체화 |
| `조건 ? 참 : 거짓` | 삼항 연산자(Ternary Operator) |

> `ToArray()`를 사용해 그룹화 결과를 한 번 계산하고 재사용합니다. LINQ의 지연 실행(Deferred Execution)에 따른 불필요한 재계산을 피할 수 있습니다.

### C# 추가 풀이: 정렬 기반 LINQ

```csharp
using System.Linq;

public class Solution
{
    public int solution(int[] array)
    {
        var groups = array.GroupBy(x => x)
                          .Select(g => new { Value = g.Key, Count = g.Count() })
                          .OrderByDescending(g => g.Count)
                          .Take(2)
                          .ToArray();

        // 서로 다른 숫자가 하나뿐이거나 1위의 횟수가 더 크면 반환
        return groups.Length == 1 || groups[0].Count > groups[1].Count
            ? groups[0].Value : -1;
    }
}
```

상위 두 그룹만 비교하는 방식입니다. 일반적인 전체 정렬의 비용은 O(K log K)이지만 LINQ 구현에 따라 `Take(2)`와 결합된 최적화가 가능하므로 실제 비용은 런타임에 따라 달라질 수 있습니다.

---

## 4. Python 풀이 (Counter)

```python
from collections import Counter


def solution(array):
    # 숫자별 등장 횟수를 계산합니다.
    counts = Counter(array)

    # 가장 큰 등장 횟수를 구합니다.
    max_count = max(counts.values())

    # 최대 등장 횟수를 가진 숫자만 추출합니다.
    modes = [num for num, count in counts.items()
             if count == max_count]

    # 최빈값이 하나일 때만 해당 값을 반환합니다.
    return modes[0] if len(modes) == 1 else -1
```

### 주요 메서드 및 문법

| 메서드 / 문법 | 설명 |
| --- | --- |
| `Counter(array)` | 각 숫자의 등장 횟수를 계산하는 표준 라이브러리 클래스 |
| `values()` | 딕셔너리의 값(등장 횟수) 반환 |
| `items()` | (키, 값) 쌍을 반환 |
| `max()` | 최댓값 반환 |
| `[num for ... if ...]` | 리스트 컴프리헨션(List Comprehension) |
| `len()` | 원소 개수 반환 |
| `a if 조건 else b` | 조건 표현식(Conditional Expression) |

### Python 추가 풀이: most_common()

```python
from collections import Counter


def solution(array):
    top = Counter(array).most_common(2)

    # 서로 다른 숫자가 하나뿐이거나 1위 횟수가 더 크면 반환
    if len(top) == 1 or top[0][1] > top[1][1]:
        return top[0][0]
    return -1
```

`most_common(2)`는 등장 횟수가 많은 두 항목을 `(숫자, 등장 횟수)` 튜플로 반환합니다. 동률 여부를 반드시 비교해야 합니다.

---

## 5. 코드 동작 과정 (Execution Flow)

입력: `[1, 2, 3, 3, 3, 4]`

| 숫자 | 등장 횟수 |
| --- | ---: |
| 1 | 1 |
| 2 | 1 |
| 3 | 3 |
| 4 | 1 |

- 최대 등장 횟수: `3`
- 최빈값 후보: `[3]`
- 후보 개수: `1`
- 최종 반환값: `3`

동률 예시 `[1, 1, 2, 2]`에서는 최대 등장 횟수가 `2`, 후보가 `[1, 2]`이므로 `-1`을 반환합니다.

---

## 6. C#과 Python 문법 비교

| 기능 | C# | Python |
| --- | --- | --- |
| 빈도 계산 | `GroupBy()` + `Count()` | `Counter()` |
| 최댓값 | `Max()` | `max()` |
| 조건 필터링 | `Where()` | 컴프리헨션의 `if` |
| 값 변환 | `Select()` | 컴프리헨션의 결과 표현식 |
| 개수 확인 | `Length` | `len()` |
| 조건 반환 | `condition ? a : b` | `a if condition else b` |

---

## 7. 입출력 예시 및 테스트 케이스

| 입력 | 기대 출력 | 설명 |
| --- | ---: | --- |
| `[1, 2, 3, 3, 3, 4]` | 3 | 유일한 최빈값 |
| `[1, 1, 2, 2]` | -1 | 최빈값 동률 |
| `[1]` | 1 | 원소 하나 |
| `[0]` | 0 | 0도 유효한 최빈값 |
| `[0, 0, 1]` | 0 | 0이 가장 많이 등장 |
| `[1, 2, 3]` | -1 | 모든 값이 동률 |
| `[999, 999, 999]` | 999 | 모든 원소 동일 |
| `[1, 1, 2, 2, 3, 3, 3]` | 3 | 하위 빈도의 동률은 무관 |

---

## 8. 시간 및 공간 복잡도 (Complexity)

N: 배열 길이, K: 서로 다른 숫자의 개수 (`K ≤ N`).

| 풀이 | 평균 시간 복잡도 | 추가 공간 복잡도 |
| --- | --- | --- |
| C# GroupBy + Max | O(N + K) = O(N) | O(N) |
| Python Counter + max | O(N + K) = O(N) | O(K) |

C#의 `GroupBy()`는 각 그룹에 원본 원소를 보관하므로 추가 공간이 O(N)입니다. Python `Counter`는 숫자별 빈도를 저장하므로 O(K)입니다. 두 기본 풀이는 해시 기반 그룹화/빈도 계산의 평균적인 비용을 기준으로 분석했습니다.

## 9. 참고 사항 (Notes)

- `First()` 또는 `most_common(1)`만 사용하면 동률을 확인할 수 없습니다.
- 최빈값이 `0`일 수도 있으므로 0을 실패 표시로 사용하지 않습니다.
- 정렬 없이 최대 빈도와 동률 여부를 확인하는 기본 풀이를 권장합니다.
- 제한사항상 빈 배열은 입력되지 않으므로 별도 빈 배열 처리는 생략했습니다.
- Python 두 풀이를 위 테스트 케이스로 검증했습니다. C#은 실행 검증하지 않았습니다.
