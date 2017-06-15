0. sound 추가
a. hold
- 블럭이 shift를 누르면 홀드할 수 있게 구현
![](https://github.com/hyun57/Tetris_Pygame/blob/master/materials/image/wiki/down.png?raw=true)
![](https://github.com/hyun57/Tetris_Pygame/tree/master/materials/image/wiki/hold.png)
<Br/>
b. next
- 다음 3번째 블럭까지 오른쪽 상단에 출력되도록 구현
<img src="https://github.com/hyun57/Tetris_Pygame/tree/master/materials/image/wiki/next.png" width="250">
<Br/>
<img src="https://github.com/hyun57/Tetris_Pygame/tree/master/materials/image/wiki/next1.png" width="250">
<Br/>
c. score-goal-level
- drop, hard_drop, delete line (depends on number of lines)
- 각각에 따른 score가 반영되고, goal 설정에 따라 score가 goal을 넘을시 레벨이 1개씩 오름
<img src="https://github.com/hyun57/Tetris_Pygame/tree/master/materials/image/wiki/score.png" width="250">
<Br/>

d. level-speed system
- level을 올릴때마다 게임의 loop 속도를 올리는 방법으로 난이도를 조절
<img src="https://github.com/hyun57/Tetris_Pygame/tree/master/materials/image/wiki/level.png" width="250">
<Br/>

e. pause
- esc를 누르면 게임이 멈추고 다시 esc를 누르기 전까지는 pause loop가 돌아감
<img src="https://github.com/hyun57/Tetris_Pygame/tree/master/materials/image/wiki/pause.png" width="250">
<Br/>

f. press down key
- down 방향키를 누르고 있으면 블럭이 빠르게 내려감
- 누르는 동안 게임 속도를 작은 값의 constance 으로 설정
<img src="https://github.com/hyun57/Tetris_Pygame/blob/master/materials/image/wiki/down.png" width="250">
<Br/>
