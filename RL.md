![image](https://user-images.githubusercontent.com/45343691/78736271-b6a47b00-7987-11ea-9d1b-785978e85d4d.png)

 Every node has a value calculated by the
evaluation function. For a given path, the value of the leaf
nodes passed back to its parent. An example for that the value
of any O's move will always choose the minimum value for the
computer, while the value for any X's move will always choose
the maximum value for the computer.

* evolutionary algorithm 과는 다르다
  * 유전자 알고리즘은 랜덤하게 초기화하고 잘되는 것들끼리 섞어서(교배) 또 다른 
    유전자를 만들어내는 방식이라서 역전파가 필요 없다.

* Evolutionary Algorithms: Tic Tac Toe
https://people.ece.cornell.edu/land/courses/ece5760/FinalProjects/f2009/nic4_sck76/nic4_sck76/index.html

![image](https://user-images.githubusercontent.com/45343691/78732408-8bb52980-797d-11ea-95a8-9a7f6b4ed2a9.png)

탐욕스러운 선택 이전의 상태를 s, 선택 이후의 상태를 s'

![image](https://user-images.githubusercontent.com/45343691/78734189-8ad2c680-7982-11ea-9bdf-3b6539fb341d.png)

![image](https://user-images.githubusercontent.com/45343691/78734121-58c16480-7982-11ea-96a5-009f2de072d2.png)

가중치 a(1-a)^(k-i)는 앞으로 남아 있는 선택의 개수인
k-i에 따라 결정된다. Ri(탐욕적 선택 이후의 상태 추정값)에 주어진 가중치는 앞으로 등장할 선택의 개수가 증가함에 따라 감소한다.

1. 주변 환경과 상호작용하며 학습하는 것을 강조한다. 
  * 가치함수를 이용하여 개별적인 상태들을 평가한다. 게임 도중에 발생한 정보를 활용할 수 있다.
2. 확실한 목표가 있다. 그리고 그 목표를 이루기 위한 올바른 행동은 학습자가 선택한 행동의 지연된 효과를 고려하는 계획 또는 예지가 필요하다. (backup)

* 정책이란?
  * 게임 참여자에게 게임의 모든 상황, 즉 게임 판 위의 모든 X와 O의 조합에서 어떠한 선택을 해야 할지 알려주는 규칙
  * 모든 정책마다 그 정책이 승리로 귀결될 확률은 상대방과 몇 차례 게임을 함으로써 얻을 수 있다
  * 정책을 평가하기 위해 정책을 고정한 채로 상대방과 많은 게임을 시도한다
  * 모든 정책의 수정은 많은 게임을 수행한 후에야 이루어지고 오로지 게임의 최종 결과만을 사용하게 된다
    * 게임 도중에 무슨 일이 일어나는지는 무시된다. 
    * 예를 들어, 게임 참여자가 승리하면 어떤 특정 움직임이 승리에 중요한 기여를 했는지는 상관 없이 게임 참여자가 게임 도중 취했던 모든 행동이 신뢰를 받는다. 심지어 발생하지 않았던 움직임에도 신뢰를 부여하게 된다.