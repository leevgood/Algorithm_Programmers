# 구슬을 나누는 경우의 수 (Combination)

## 1. 프로그램 설명 (Overview)

서로 다른 `balls`개의 구슬 중 `share`개를 선택하는 경우의 수를 반환하는 문제입니다. 선택 순서를 고려하지 않으므로 **조합(Combination)**을 사용합니다.

- 문제 출처: 프로그래머스 코딩테스트 입문
- 사용 언어: C#, Python
- 제한사항: `1 ≤ share ≤ balls ≤ 30`

---

## 2. 핵심 개념 (Key Concepts)

### 조합 공식 (Combination Formula)

$$
\binom{n}{r}=\frac{n!}{r!(n-r)!}
$$

조합의 대칭성을 이용하면 반복 횟수를 줄일 수 있습니다.

$$
\binom{n}{r}=\binom{n}{n-r}
$$

팩토리얼 전체를 계산하지 않고 다음과 같이 약분할 수 있습니다.

$$
\binom{n}{r}=\prod_{i=1}^{r}\frac{n-i+1}{i}
$$

예를 들어 5개 중 3개를 고르는 경우는 5개 중 2개를 고르는 경우와 같습니다.

$$
\binom{5}{3}=\binom{5}{2}=\frac{5\times4}{1\times2}=10
$$

---

## 3. C# 풀이 (C# Solution)

### 방법 1. LINQ 활용 (Recommended)

```csharp
using System;
using System.Linq;

public class Solution
{
    public int solution(int balls, int share)
    {
        // 조합의 대칭성을 이용하여 반복 횟수 최소화
        int r = Math.Min(share, balls - share);

        // 1부터 r까지 순회하며 조합 계산
        long answer = Enumerable.Range(1, r)
            .Aggregate(1L, (acc, i) => acc * (balls - i + 1) / i);

        return (int)answer;
    }
}
```

### 주요 메서드 및 문법 (Key Syntax)

| 문법 | 설명 |
|---|---|
| `using System.Linq` | LINQ 확장 메서드 사용 |
| `Math.Min(a, b)` | 두 값 중 작은 값 반환 |
| `Enumerable.Range(1, r)` | 1부터 r까지 정수 시퀀스 생성. r이 0이면 빈 시퀀스 반환 |
| `Aggregate(seed, func)` | 초기값부터 각 요소를 누적 계산 |
| `1L` | long 자료형의 초기값 1 |
| `(acc, i) => ...` | 람다식(Lambda Expression). acc는 누적값, i는 현재 요소 |
| `(int)answer` | 명시적 형 변환(Explicit Casting) |

`Aggregate`는 Python의 `functools.reduce`와 유사합니다. 초기값 `1L`을 지정하므로 빈 시퀀스에서도 1을 반환합니다.

### 방법 2. for 반복문 활용

```csharp
using System;

public class Solution
{
    public int solution(int balls, int share)
    {
        int r = Math.Min(share, balls - share);
        long answer = 1;

        for (int i = 1; i <= r; i++)
        {
            // 곱셈 후 나눗셈 순서 유지
            answer = answer * (balls - i + 1) / i;
        }

        return (int)answer;
    }
}
```

### 방법 3. 기존 팩토리얼 코드 개선 (BigInteger + LINQ)

```csharp
using System;
using System.Linq;
using System.Numerics;

public class Solution
{
    private BigInteger Factorial(int n)
    {
        // 0!도 1을 반환
        return Enumerable.Range(1, n)
            .Aggregate(BigInteger.One, (acc, i) => acc * i);
    }

    public int solution(int balls, int share)
    {
        return (int)(Factorial(balls) /
            (Factorial(share) * Factorial(balls - share)));
    }
}
```

수학 공식을 그대로 표현한 방식입니다. 채점 환경에서 `System.Numerics.BigInteger`를 지원해야 하며, 불필요하게 큰 중간값을 계산하므로 방법 1을 우선 추천합니다.

---

## 4. Python 풀이 (Python Solution)

### 방법 1. math.comb 활용 (Recommended)

```python
from math import comb


def solution(balls, share):
    # 조합을 계산하는 표준 라이브러리 함수
    return comb(balls, share)
```

### 방법 2. functools.reduce 활용 (C# LINQ 대응)

```python
from functools import reduce


def solution(balls, share):
    r = min(share, balls - share)

    return reduce(
        lambda acc, i: acc * (balls - i + 1) // i,
        range(1, r + 1),
        1
    )
```

### 방법 3. for 반복문 활용

```python
def solution(balls, share):
    r = min(share, balls - share)
    answer = 1

    for i in range(1, r + 1):
        # 정수 나눗셈 사용
        answer = answer * (balls - i + 1) // i

    return answer
```

### 주요 메서드 및 문법 (Key Syntax)

| Python | C# 대응 문법 | 설명 |
|---|---|---|
| `math.comb(n, r)` | 직접 구현 | 조합 계산 (Python 3.8 이상) |
| `min(a, b)` | `Math.Min(a, b)` | 최솟값 반환 |
| `range(1, r + 1)` | `Enumerable.Range(1, r)` | 1부터 r까지 순회 |
| `reduce(func, iterable, 1)` | `Aggregate(1L, func)` | 초기값부터 누적 계산 |
| `lambda acc, i: ...` | `(acc, i) => ...` | 익명 함수 |
| `//` | 정수형 `/` | 이 문제의 양수 연산에서 정수 나눗셈 |
| `int` | `BigInteger`와 유사한 범위 특성 | Python 정수는 메모리가 허용하는 범위까지 확장 가능 |

---

## 5. 코드 동작 과정 (Execution Process)

입력: `balls = 5`, `share = 3`

먼저 `r = min(3, 5 - 3) = 2`로 설정합니다.

| 반복 | i | 이전 누적값 | 계산 | 결과 |
|---|---:|---:|---|---:|
| 초기값 | - | - | 1 | 1 |
| 1 | 1 | 1 | 1 × 5 ÷ 1 | 5 |
| 2 | 2 | 5 | 5 × 4 ÷ 2 | 10 |

각 단계의 누적값은 `C(balls, i)`이므로 항상 정수입니다. 따라서 곱셈을 먼저 수행하면 정수 나눗셈으로 인해 소수 부분이 잘리는 문제가 발생하지 않습니다.

---

## 6. 기존 코드의 문제점 (Integer Overflow)

기존 코드의 `int c`, `int p`, `int n`으로 팩토리얼을 계산하는 수학적 접근은 올바르지만, 자료형의 범위를 초과할 수 있습니다.

| 자료형 | 최댓값 (근사) | 저장 가능한 최대 팩토리얼 |
|---|---:|---:|
| C# int | 2.147 × 10⁹ | 12! |
| C# long | 9.223 × 10¹⁸ | 20! |
| C# decimal | 7.923 × 10²⁸ | 27! |
| C# BigInteger | 메모리 한도 | 30! 이상 |
| Python int | 메모리 한도 | 30! 이상 |

30!은 약 2.65 × 10³²이므로 `long`으로 변경하는 것만으로는 기존 팩토리얼 방식의 오버플로우를 해결할 수 없습니다.

반면 이 문제의 최대 조합 결과는 `C(30, 15) = 155,117,520`으로 `int`에 저장할 수 있습니다. 약분 방식에서도 나눗셈 직전의 중간 곱셈은 최대 2,326,762,800으로 `int` 범위를 넘으므로 누적값은 `long`으로 선언해야 합니다.

---

## 7. 입출력 예시 (Input & Output)

| balls | share | result |
|---:|---:|---:|
| 3 | 2 | 3 |
| 5 | 3 | 10 |
| 10 | 5 | 252 |
| 1 | 1 | 1 |
| 30 | 1 | 30 |
| 30 | 15 | 155117520 |
| 30 | 30 | 1 |

---

## 8. 알고리즘 비교 (Complexity)

`n = balls`, `r = min(share, balls - share)`로 정의합니다.

| 풀이 | 반복 연산 기준 | 특징 |
|---|---|---|
| C# LINQ Aggregate | O(r) | 간결한 누적 연산 |
| C# for | O(r) | 반복 과정 파악 및 디버깅 용이 |
| C# BigInteger 팩토리얼 | O(n) | 공식 그대로 구현, 큰 중간값 발생 |
| Python math.comb | 내부 구현에 따름 | 표준 라이브러리 사용 |
| Python reduce / for | O(r) | C# 알고리즘과 동일한 계산 원리 |

약분 방식은 누적값과 반복 변수만 유지합니다. 위 복잡도는 산술 연산 횟수 기준이며, 임의 정밀도 정수의 실제 연산 비용은 정수 크기에 따라 달라집니다.

---

## 9. 참고 사항 및 결론 (Conclusion)

- C#에서는 LINQ의 `Aggregate`를 활용하여 누적 계산을 구현할 수 있습니다.
- Python에서는 `math.comb`를 사용하는 것이 가장 간결합니다.
- 표준 라이브러리를 사용할 수 없는 경우 약분 방식으로 직접 구현할 수 있습니다.
- 최종 결과뿐 아니라 중간 계산 과정의 오버플로우도 고려해야 합니다.
- 모든 구슬을 선택하는 경우에는 조합의 대칭성에 따라 반복 횟수가 0이 되고 결과는 1입니다.

