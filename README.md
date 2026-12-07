# How MuZero Works

**규칙을 모르고 수를 읽는다.** MuZero는 AlphaZero의 탐색에서 규칙(시뮬레이터)까지 빼고, 탐색에 쓸 모델을 스스로 학습합니다. 그 모델은 화면이나 판을 다시 그리지 않고 보상·가치·정책 세 숫자만 맞히는데도, 바둑에서 AlphaZero를 살짝 넘었고 아타리 57개 게임에서 당시 최고 기록을 냈습니다. Schrittwieser 외 「Mastering Atari, Go, Chess and Shogi by Planning with a Learned Model」(Nature 588, 2020)을 따라가며 브라우저에서 직접 실험해 보는 인터랙티브 교육 자료입니다.

🔗 **[데모 바로가기](https://dev-jonghoonpark.github.io/how-muzero-works/)**

이 자료의 축은 **탐색에 필요한 것은 환경의 복제본이 아니라, 탐색이 실제로 읽는 세 숫자(보상 r, 가치 v, 정책 p)를 맞히는 모델**이라는 것입니다.

## 다루는 내용

1. **무엇을 뺐나** · AlphaGo → AlphaGo Zero → AlphaZero → MuZero에서 사람이 준 것 비교표
2. **무엇을 맞혀야 하나** · 관찰 복원 모델과 세 숫자 모델, 잡음 칸을 늘리며 맞힐 출력 수·손실 바닥 비교, 가치 등가 원리
3. **세 함수** · 표현 h, 동역학 g, 예측 f를 펼친 그림(상자를 누르면 설명)
4. **은닉 상태 위의 MCTS** · 보상 간선, 할인 역전파, min-max 정규화, pUCT(c₁ = 1.25, c₂ = 19652). 고정된 작은 모델로 시뮬레이션을 한 단계씩 넘기며 γ에 따라 계획이 바뀌는 것 보기
5. **학습** · K = 5 펼치기 손실, n단계 부트스트랩 가치 목표, 흡수 상태. 궤적에서 단계별 목표를 계산하는 계산기
6. **미니 MuZero** · 브라우저에서 규칙을 모르는 상태로 공받기를 처음부터 학습(h·g·f 신경망 + 은닉 상태 MCTS + K단계 펼치기), 탐색 대 정책만의 성공률, 한 판 보기, 모델 안에서 상상으로 두기, 탐색량 실험
7. **실제 규모** · 보드게임·아타리 설정표, 값 변환 h(x)와 601칸 two-hot 계산기
8. **결과** · 아타리 표 1, Reanalyze, 보드게임, 탐색량 실험(그림 3)
9. **그 뒤** · EfficientZero, Sampled·Stochastic·Gumbel MuZero, VP9 비트레이트 제어
10. 정리와 퀴즈 8문항

## 참고

- Schrittwieser et al. (2020), *Mastering Atari, Go, chess and shogi by planning with a learned model*, Nature 588 — [arXiv:1911.08265](https://arxiv.org/abs/1911.08265)
- Silver et al. (2018), *A general reinforcement learning algorithm that masters chess, shogi, and Go through self-play* — [arXiv:1712.01815](https://arxiv.org/abs/1712.01815)
- Grimm et al. (2020), *The Value Equivalence Principle for Model-Based Reinforcement Learning* — [arXiv:2011.03506](https://arxiv.org/abs/2011.03506)

앞선 편: [How AlphaGo Zero Works](https://github.com/dev-jonghoonpark/how-alphago-zero-works)

[how-ai-works](https://github.com/dev-jonghoonpark/how-ai-works) 시리즈의 일부입니다.
