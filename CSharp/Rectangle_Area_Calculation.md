# 직사각형 넓이 구하기 (Rectangle Area)

## 1. 문제 설명 (Overview)

좌표축과 평행한 직사각형의 네 꼭짓점이 주어질 때 직사각형의 넓이를 반환한다.

- 꼭짓점은 4개이며 각각 X, Y 좌표를 가진다.
- 각 좌표는 -256보다 크고 256보다 작다.
- 올바른 직사각형만 입력되며 꼭짓점의 순서는 보장되지 않는다.

---

## 2. 핵심 알고리즘 (Algorithm)

**최댓값(Max)**과 **최솟값(Min)**을 이용한다.

- 가로 = maxX - minX
- 세로 = maxY - minY
- 넓이 = 가로 × 세로

---

## 3. C# 풀이 — LINQ

```csharp
using System;
using System.Linq;

public class Solution
{
    public int solution(int[,] dots)
    {
        // 각 행의 인덱스 생성
        var indices = Enumerable.Range(0, dots.GetLength(0));

        // X좌표와 Y좌표의 최댓값, 최솟값 차이 계산
        int width = indices.Max(i => dots[i, 0])
                  - indices.Min(i => dots[i, 0]);
        int height = indices.Max(i => dots[i, 1])
                   - indices.Min(i => dots[i, 1]);

        return width * height;
    }
}
```

### 주요 메서드 및 문법

| 문법 | 설명 |
|---|---|
| `using System.Linq;` | LINQ 확장 메서드 사용 |
| `int[,]` | 정수형 2차원 배열 |
| `GetLength(0)` | 행 개수 반환 |
| `Enumerable.Range(0, 4)` | 0, 1, 2, 3을 순서대로 생성 |
| `Max(i => dots[i, 0])` | 각 행의 X좌표 중 최댓값 반환 |
| `Min(i => dots[i, 1])` | 각 행의 Y좌표 중 최솟값 반환 |
| `i => dots[i, 0]` | 인덱스를 X좌표로 변환하는 람다식(Lambda Expression) |

`int[,]`는 일반적인 `IEnumerable<int>`를 직접 구현하지 않으므로 행 인덱스를 생성하여 LINQ를 적용한다. `Range`의 두 번째 인수는 마지막 인덱스가 아니라 원소의 개수이다.

---

## 4. Python 풀이

```python
def solution(dots):
    # 각 꼭짓점의 X좌표와 Y좌표 분리
    x, y = zip(*dots)

    # 가로와 세로 길이 계산
    width = max(x) - min(x)
    height = max(y) - min(y)

    return width * height
```

### 주요 메서드 및 문법

| 문법 | 설명 |
|---|---|
| `*dots` | 리스트의 원소를 개별 인수로 전달하는 언패킹(Unpacking) |
| `zip()` | 여러 반복 가능한 객체의 같은 위치 원소를 묶음 |
| `x, y = ...` | 결과를 두 변수에 분리하여 할당 |
| `max()` | 최댓값 반환 |
| `min()` | 최솟값 반환 |

### zip 언패킹 동작

```python
dots = [[-1, -1], [1, 1], [1, -1], [-1, 1]]
x, y = zip(*dots)

print(x)  # (-1, 1, 1, -1)
print(y)  # (-1, 1, -1, 1)
```

---

## 5. 입출력 예시 (Input & Output)

| dots | result |
|---|---:|
| `[[1, 1], [2, 1], [2, 2], [1, 2]]` | 1 |
| `[[-1, -1], [1, 1], [1, -1], [-1, 1]]` | 4 |
| `[[1, 1], [1, 2], [2, 1], [2, 2]]` | 1 |
| `[[0, 0], [5, 0], [5, 3], [0, 3]]` | 15 |

---

## 6. 코드 동작 과정 (Execution Process)

두 번째 예제를 기준으로 계산한다.

| 구분 | X좌표 | Y좌표 |
|---|---|---|
| 전체 좌표 | -1, 1, 1, -1 | -1, 1, -1, 1 |
| 최댓값 | 1 | 1 |
| 최솟값 | -1 | -1 |
| 길이 | 2 | 2 |

```text
가로 = 1 - (-1) = 2
세로 = 1 - (-1) = 2
넓이 = 2 × 2 = 4
```

---

## 7. 기존 코드의 문제점 (Troubleshooting)

```csharp
return Math.Abs((dots[0, 0] - dots[1, 0]) *
                (dots[0, 1] - dots[3, 1]));
```

특정 인덱스의 좌표 차이에 의존하므로 입력 순서에 따라 오답이 발생한다.

반례: `[[1, 1], [1, 2], [2, 1], [2, 2]]`

- 기존 코드: `Math.Abs((1 - 1) * (1 - 2))` = 0
- 실제 넓이: 1

**Math.Abs()**는 절댓값을 반환할 뿐 잘못 선택한 좌표를 보정하지 못한다.

---

## 8. 복잡도 및 비교 (Complexity)

N은 꼭짓점의 개수이며, 일반화하여 비교한다.

| 항목 | C# LINQ | Python zip |
|---|---|---|
| 시간 복잡도 | O(N) | O(N) |
| 추가 공간 복잡도 | O(1) | O(N) |
| 구현 방식 | Range, Max, Min | zip, max, min |
| 입력 순서 의존성 | 없음 | 없음 |

C#은 네 번의 순회가 발생하지만 좌표 배열을 추가 생성하지 않는다. Python은 좌표 튜플을 생성한다. 이 문제에서는 N=4로 고정되므로 두 풀이 모두 시간과 공간 복잡도를 O(1)로 볼 수 있다.

---

## 9. 핵심 학습 내용 (Key Takeaways)

- C#: 2차원 배열, LINQ, 람다식, Enumerable.Range
- Python: zip, 언패킹, max, min
- 공통: 입력 순서에 의존하지 않는 알고리즘 설계
- 좌표축과 평행하지 않은 직사각형에는 이 공식을 그대로 적용할 수 없다.
