# Knapsack Problem (냅색 알고리즘)

참고 출처

- [코드없는 프로그래밍 - 코딩테스트, 중급, knapsack problem](https://www.youtube.com/watch?v=rhda6lR5kyQ)
- [Wikipedia - Knapsack problem](https://en.wikipedia.org/wiki/Knapsack_problem)

<hr>

### 문제 설명

각 물건의 무게와 가치가 주어지고, 가방에 담을 수 있는 최대 무게가 주어진다.

이때 가방에 담은 물건들의 가치의 합이 최대가 되도록 하는 물건의 조합을 찾는다.

<p align="center">
  <img src="images/knapsack01.png" width="500px"/>
</p>


예를 들어, 위 그림과 같이 각 물건의 무게와 가격, 가방이 담을 수 있는 최대 무게가 주어진 경우,

가방에 담은 물건들의 가격의 합이 최대가 되는 조합은 `(물건 1, 물건 2, 물건 3)`이다.

배낭 문제는 크게 Fractional Knapsack Problem과 0-1 Knapsack Problem으로 나눌 수 있다.

<br>

### Fractional Knapsack Problem

> 물건을 나눌 수 있는 경우의 배낭 문제

- 물건의 일부를 담을 수 있으며, 이 경우에도 무게 대비 가치는 유지된다. 

- 매번 무게 대비 가치가 가장 높은 물건을 담는 **그리디 알고리즘**을 통해 간단히 해결할 수 있다.

문제 설명에서 든 예시를 살펴보자. 

위 예시에서, 물건 1부터 물건 4까지의 kg당 가격은 각각 `[2, 0.6, 1, 0.5]`다.

그렇다면 kg당 가격이 높은 물건부터 `물건 1 => 물건 3 => 물건 2` 순서대로 가방에 담으면 된다.

<br>

이를 구현한 코드는 아래와 같다.

```python
def get_max_value(N, infos, limit):
    """
    가방에 담을 수 있는 물건들의 가치의 합의 최대값을 구한다.
    Args:
        N: 물건의 개수
        infos: 각 물건의 정보를 (무게, 가치)의 형태로 저장한 배열
        limit: 가방에 담을 수 있는 최대 무게
    """
    # infos를 무게 대비 가치를 기준으로 내림차순 정렬한다.
    infos.sort(key=lambda x: x[1] / x[0], reverse=True)
    
    # 무게 대비 가치가 높은 것부터 그리디한 방식으로 가방에 담는다.
    cnt_value, cnt_weight = 0, 0
    
    for i in range(N):
        w, v = infos[i]
        # 현재 물건까지만 담을 수 있는 경우
        if cnt_weight + w <= limit:
            # 가방의 남은 무게만큼 현재 물건을 채운다.
            cnt_value += (v / w) * (limit - cnt_weight)
            return cnt_value
        
        cnt_value += v
        cnt_weight += w
    
    return cnt_value
```

<br>

### 0-1 Knapsack Problem

> 물건들 나눌 수 없는 경우의 배낭 문제

- 비트가 0 또는 1인 것처럼, 물건은 들어가거나 들어가지 않을 수 있을 뿐, 일부만 들어갈 수는 없다.

- 탐욕적 선택 속성(greedy choice property)이 없으므로 그리디 알고리즘으는 풀 수 없다.

- **동적 프로그래밍**을 통해 효율적으로 해결할 수 있다.

다시 한번 문제 설명에서의 예시를 보자.

배낭 문제는 결국 n개의 물건 중 r개를 선택하는 조합 문제다. 

n개 중 r개를 고르는 문제는 아래의 2가지 부분 문제로 나눌 수 있다.

1. 임의의 물건 X를 고르는 경우 (n - 1개 중 r - 1개 선택)

2. 임의의 물건 X를 고르지 않는 경우 (n - 1개 중 r개 선택)

예시에서는 1) 물건 4를 선택하고 남은 4kg 내에서 다른 물건들을 고르는 경우와 2) 물건 4를 선택하지 않고 남은 10kg 내에서 다른 물건들을 고르는 경우로 나눌 수 있다. 이를 점화식으로 표현하면 아래와 같다.

```python
# weights[i] : i번 물건의 무게
# values[i] : i번 물건의 가치
# F(n, m) : 1번 ~ n번 물건 내에서 mkg까지 담을 수 있는 가방에 넣을 수 있는 물건 가치의 최대 합

F(n, m) = max(
    F(n - 1, m - weights[n]) + values[n],  # 1. n번 물건을 고르는 경우
    F(n - 1, m)                            # 2. n번 물건을 고르지 않는 경우
)
```

위와 같은 점화식을 구했으므로, tabluation 방식을 통해 2차원 테이블을 채워나가면 된다.

<p align="center">
  [초기 세팅]
  <img src="images/knapsack02.png"/>
</p>

<p align="center">
  [1번까지 선택]
  <img src="images/knapsack03.png"/>
</p>

<p align="center">
  [2번까지 선택]
  <img src="images/knapsack04.png"/>
</p>

<p align="center">
  [3번까지 선택]
  <img src="images/knapsack05.png"/>
</p>

<p align="center">
  [4번까지 선택]
  <img src="images/knapsack06.png"/>
</p>


위와 같이 1번 물건만 넣을 수 있는 경우부터 넣을 수 있는 물건을 하나씩 증가시키면서 점화식에 따라 값을 채워나가면, 마지막에 2차원 배열의 마지막 열 마지막 행의 값이 곧 찾고자 하는 값이 된다.

<br>

0-1 배낭 문제인 [백준 12865번 평범한 배낭 문제](https://www.acmicpc.net/problem/12865)의 예시 코드는 아래와 같다.

```python
N, K = map(int, input().split())
weights = [0]
values = [0]

for _ in range(N):
    W, V = map(int, input().split())
    weights.append(W)
    values.append(V)

"""
board[r][c]: r번 물건까지 선택 가능한 경우, 무게 합을 ckg 이하로 고른 경우의 가치의 최대합
board[r][c] = max(board[r - 1][c], board[r - 1][c - weights[r]] + values[r])
"""
board = [[0] * (K + 1) for _ in range(N + 1)]

for r in range(1, N + 1):
    for c in range(1, K + 1):
        # r번 물건을 선택할 수 없는 경우 (IndexError 방지)
        if c < weights[r]:
            board[r][c] = board[r - 1][c]
        # r번 물건을 선택할 수 있는 경우
        else:
            board[r][c] = max(board[r - 1][c], board[r - 1][c - weights[r]] + values[r])

print(board[N][K])
```

<br>

<hr>

# Parametric Search

참고 출처

https://www.youtube.com/watch?v=F6lKjRDlOpk

https://www.crocus.co.kr/1000

https://sarah950716.tistory.com/16

<hr>

### 최적화 문제

> 특정 조건을 만족하는 변수의 최대값 혹은 최소값을 찾는 문제 

- 실제로 최적화 문제의 개념은 이보다 훨씬 복잡하다.

- 하지만 파라메트릭 서치를 이해하기 위해서는 위의 정의 이해해도 충분할 것이다.

- ex. 모두에게 같은 개수의 구슬을 나누어줄 때, 가능한 구슬의 개수의 최대값은?

<br>

### 결정 문제

> 계산 문제 중 그 결과를 'Yes' 혹은 'No'로 답할 수 있는 문제

- ex. 101은 소수인가?

- ex. 그래프의 노드 A에서 노드 B로 가는 경로가 존재하는가?

<br>

### 파라메트릭 서치

> 최적화 문제를 결정 문제로 바꾸어 푸는 기법

##### 파라메트릭 서치를 적용할 수 있는 문제

- 1 또는 0을 값으로 가지는 함수 `f(i)`가 있고,

- `f(i) = 0`이면 i보다 작은 모든 j에서 `f(j) = 0`일 때

- `f(i) = 1`인 i의 최소값 / `f(i) = 0`인 i의 최대값을 구한다.

##### 최적화 문제 => 결정 문제

- `f(i) = 1이 되는 i의 최소값을 구하여라` => `f(i) = 1인가?`

위의 수학적 설명은 잘 와닿지 않지만, 사실 이해하면 어렵지 않은 내용이다. 예시를 통해 이해해보자. 친구의 생일 선물을 사려는 A는 자신이 살 수 있는 가장 비싼 선물을 사고자 한다. 이를 위해, 우선 쇼핑몰에서 파는 물건들을 가격순으로 정렬한다.

![](imaegs/parametric01.png)

그리고 **이분 탐색 알고리즘**을 활용하여 살 수 있는 가장 비싼 선물의 가격을 탐색한다. 

양쪽 끝을 각각 left, right로 둔 뒤, 매번 left와 right의 가운데를 mid로 두고, mid에 있는 물건의 가격을 지불 가능한 가격과 비교한다. 

아래는 A가 낼 수 있는 가격이 1600원일 때, A가 살 수 있는 가장 비싼 선물을 찾는 과정이다.

![](images/parametric02.png)

위 이미지를 보면 이분 탐색과 약간 다른 점이 있다. 

- 만약 가격이 1600원인 물건을 찾는 이분 탐색이었다면, 첫 줄에서 `1100 < 1600`이므로 left는 1100의 다음 인덱스로 두고 탐색을 이어갔을 것이다. 1100원짜리 물건은 찾는 물건일 수 없기 때문이다.

- 반면 위에서는 left를 mid 자리에 두고 탐색을 이어갔다. 이는 1100원짜리 물건이 여전히 찾고자 하는 물건, 즉 살 수 있는 가장 비싼 물건일 수 있기 때문이다. 그리고 이는 곧 이분 탐색과 파라메트릭 서치의 차이를 보여준다. 이분 탐색이 특정 값 자체를 찾는 것이라면, 파라메트릭 서치는 특정 조건을 만족하는 최적의 (최소 or 최대의) 값을 찾는 것이다. 

- 이렇게 이분 탐색과 파라메트릭 서치에서 조건문을 다르게 처리하는 부분은 실수하기 쉬운 부분이므로 주의해서 보는 것이 좋다.

<br>

### 예시 문제 - 나무 자르기 (백준 2805번)

[문제 출처](https://www.acmicpc.net/problem/2805)

적어도 M미터의 나무를 집에 가져가기 위해서 절단기에 설정할 수 있는 높이의 최댓값을 구한다.

해결 방법 : left, right을 각각 0, 1000000000 (나무의 최대 높이)로 설정한 뒤, 파라메트릭 서치를 통해 나무의 길이가 M미터 이상이 되는 절단기 설정 높이의 최대값을 구한다.

```python
from sys import stdin


def get_tree_length(cut_height):
    """
    절단기의 높이를 cut_height로 설정했을 때 얻을 수 있는 나무의 총 길이를 구한다.
    """
    global trees
    
    return sum([(tree - cut_height) for tree in trees if tree > cut_height])


def get_max_height(target):
    """
    target미터 이상의 나무를 가져가기 위해 절단기에 설정 가능한 높이의 최댓값을 구한다.
    """
    global trees
    start, end = 0, 1000000000

    while start <= end:
        mid = (start + end) // 2

        if get_tree_length(mid) >= target:
            start = mid + 1
        else:
            end = mid - 1

    return end


N, M = map(int, stdin.readline().split())
trees = [int(x) for x in stdin.readline().split()]

print(get_max_height(M))
```

<br>

<hr>

