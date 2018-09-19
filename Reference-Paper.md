Paper (Dynamic Sampling): A Dynamic Sampling Strategy based on Confidence Level of Virtual Metrology Predictions

계측은 반도체 제조에 많은 비용과 시간이 소요되는 작업입니다. 이러한 이유 때문에 지난 몇 년 동안 다이나믹 샘플링 전략과 가상 계측 접근법이 확산되었습니다. Dynamic Sampling 전략과 Virtual Metrology 기술은 수용 가능한 수준의 생산 품질을 유지하면서 수행되는 측정의 양을 최소화하는 것을 목표로 합니다. 이 연구에서는 첨단 프로세스 제어 아키텍처에서 가상 계측 모듈의 가용성을 고려한 문헌에서 최근 제안 된 동적 샘플링 기법을 연구합니다. 조사 된 전략을 지원하는 아이디어는 가상 계측 예측에서 신뢰 수준의 가용성에 기반합니다. 이 계획을 구현함에 있어서, 이것은 랜덤 포레스트 (Random Forests)라고 불리는 감독 학습 (supervised learning) 작업에 널리 사용되는 머신 러닝 (Machine Learning) 접근법을 활용하여 이루어집니다. 전술 한 계획은 플라즈마 에칭과 관련된 실제 산업 데이터 세트에서 테스트되며 고전 계측 전략과 비교됩니다.

매우 일반적인 DS 전략은 로트 당 단일 웨이퍼 (1 로트 당 1)를 측정하는 것입니다. Lot 당 1 전략의 한계는 어떤 웨이퍼를 측정할지 선택하는 것은 제작 과정에서 사용 가능한 정보를 고려하지 않고 항상 선험적으로 수행된다는 것입니다. 예를 들어 장비의 센서 판독 값은 일반적으로 고려되지 않습니다.

이 작업에서는 VM 예측 및 해당 신뢰 수준의 가용성을 기반으로하는 DS 체계를 연구합니다. 제안 된 전략을 뒷받침하는 아이디어는 다음과 같습니다. VM 예측이 현재의 웨이퍼에 대해 충분히 신뢰할 만하면 추가 샘플링이 필요하지 않습니다. 그렇지 않으면 예측에 대한 충분한 신뢰가 없으면 물리적 측정이 프로세스를 모니터링하기 위해 수행됩니다 VM 모델을 갱신합니다. 이 Confidence Level-DS (CLDS) 기법은 최근에 [10]에 의해 제안되었는데, 인공 신경 회로망 (ANN)이 VM 예측에 사용되었다. 이 작업에서 우리는 VM 추정을 위해 ANN 대신에 Random Forest (RF) [11]를 사용하여 CLDS를 구현합니다. RF는 감독 된 작업을위한 다른 최신 알고리즘을 능가하는 것으로 나타 났으며 누락 된 값을 처리 할 수 있다는 장점이 있습니다 [13].

SECTION III. Dynamic Sampling

[10]에서 제안 된 동적 샘플링 기법은 VM 예측의 신뢰도를 이용하여 실제 계측을 수행해야하는 웨이퍼를 최적화 할 수 있다는 아이디어를 기반으로 합니다.

Figure3. Different sampling strategies with VM models in place.
(a)	illustrates a case in which the VM model is not updated after the training
(b), (c) and (d) represent DS approaches, where the VM is updated every time a new measure is available.
In (d) the CLDS approach is illustrated, where physical measures and VM updates are performed based on the reliability of the Random Forest (RF) predictions.

The advantages of the RF-Reliability based DS strategy can be summarized as follows:
1) decreased time to detect a trend in the data;
2) increased VM estimation accuracy;
3) reduced physical measurements required to guarantee the same supervision quality of the process.
