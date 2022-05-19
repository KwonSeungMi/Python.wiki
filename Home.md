### 2022.05.19 크레인 인형뽑기

```Python
np.swapaxes(boards, 0, 1)
```
```Python
boards = list(map(list, zip(*board)))
```
두 가지 행/열 바꾸는 코드를 열심히 찾아가며 적용 시켰는데,

```Python
for move in moves:
    for j in range(len(board)):
        board[j][i-1] 
```
그냥 이렇게 해도 됨 ㅠㅠㅠ 왜케 for문이랑 index를 잘 못쓸까...

   