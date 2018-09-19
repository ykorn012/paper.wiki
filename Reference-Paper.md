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

Good Paper (Dynamic Sampling) [10]: An intelligent virtual metrology system with adaptive update for semiconductor manufacturing
(Cited by A Dynamic Sampling Strategy based on Confidence Level of Virtual Metrology Predictions)

가상 계측은 메트롤로지 장비 대신 예측 모델을 사용하여 메트롤로지 값을 추정하므로 웨이퍼 대 웨이퍼 품질 관리를 위한 효율적인 수단을 제공합니다. 제조 공정에서 여러 요인의 영향에 따라 웨이퍼 특성이 시간에 따라 변하기 때문에 최근의 실제 계측 결과를 고려하여 예측 모델을 적절히 업데이트 해야 합니다. 더 빈번한 업데이트로 인해 가상 메트롤로지의 정확성이 향상되고 실제 계측에서는 더 많은 비용이 발생하므로 트레이드 오프 관계가 생깁니다. 본 논문에서는 저렴한 비용으로 우수한 계측 성능을 달성 할 수 있는 지능형 가상 계측 시스템을 제안합니다. 인공 신경 네트워크의 앙상블을 예측 모델로 사용하여 예측, 신뢰성 추정 및 모델 업데이트가 제안된 가상 계측 시스템에 성공적으로 통합되었습니다. 이 시스템에서, 실제 계측은 현재 예측 모델이 신뢰성 있는 예측을 수행 할 수 없는 웨이퍼에 대해서만 수행된다. 실제 계측이 수행되면 예측 모델이 즉시 업데이트되어 결과를 통합합니다. 결과적으로 실제 계측 비율은 해당 상황에 따라 자동으로 조정됩니다. 실제 데이터 세트에 대한 실험적 검증을 통해 이 방법의 효율성을 입증합니다.
최근 몇 년 동안 급속한 기술 발전으로 인해 반도체 제조 공정은 점차 복잡해지고 정교해지고 있습니다. 프로세스를 효과적으로 제어하기 위해 각 웨이퍼에 대한 공정의 중간 단계에서 더 많은 수의 품질 인자 측정이 수행되어 사이클 시간과 생산 비용을 크게 증가시킵니다 [1, 2]. 따라서, 모든 웨이퍼를 검사하는 것은 실제로 바람직하지 않은 반면에, 각각의 로트로부터 샘플링 된 몇몇 웨이퍼 만이 측정을 받게 된다. 주요 관심사는 선택된 웨이퍼가 현재의 로트에 남아있는 웨이퍼를 종합적으로 나타내지 않을 수 있다는 것이다 [3]. 검사에서 제외된 웨이퍼는 철저히 모니터링 할 수 없기 때문에 일부 결함이 있는 웨이퍼가 공정의 다음 단계로 진행될 가능성이 있습니다 [4]. 실용적인 제약 조건 내에서 웨이퍼 대 웨이퍼 공정 제어를 용이하게 하기 위해 가상 계측이 유망한 솔루션으로 널리 채택되었습니다.

가상 계측은 물리적 측정 동작을 수행하는 대신 예측 모델을 사용하여 공정 데이터 및 이전 계측에 기반한 웨이퍼의 계측 값 추정과 관련됩니다. [5]
웨이퍼의 현재 상태는 공정의 이전 단계에서 다양한 요인들에 의해 크게 영향을 받기 때문에 [6]예측 모델은 이전 웨이퍼의 공정 데이터와 계측 데이터 간의 관계를 연구함으로써 계측 값을 예측한다.
잘 발달 된 가상 계측 시스템은 APC에 기여합니다. 가상 계측 시스템은 실제 측정에 필요한 사이클 시간 및 생산 비용을 줄여줍니다 [2, 7].
모든 웨이퍼에 대한 계측 값을 얻음으로써 웨이퍼 간 품질을 보장하는 효율적인 방법을 제공합니다 [7]. 또한 제조 품질과 관련한 분석 및 의사 결정에 사용될 수 있는 데이터 기반 지식의 축적을 도울 수있다 [2, 3].

가상 계측 시스템에 대한 기본 가정은 시스템의 예측 모델이 충분히 정확하고 모델에서 훈련 된 데이터 특성을 향후에도 유지할 수 있다는 것입니다. 그러나 예방 유지 보수, 부하 변경, 전이 및 환경 규제와 같은 유지 보수 이벤트 및 반도체 제조 프로세스의 내 / 외란으로 인해 데이터 특성이 시간에 따라 변하므로 예측 모델은 신뢰할 수 없게 됩니다. [ 9], [10]. 특히, 데이터 특성의 예상치 못한 변화는 가상 계측 시스템의 실제 배치에 심각한 장애물이다. 이는 예측 모델이 부정확 해지기 때문에 가상 계측 시스템의 효력을 유지하기 위해 예측 모델에 대해 적절한 업데이트 프로세스가 필요합니다.

이를 통합하는 일반적인 방법은 주기를 결정하는 것이 중요한 문제 인 일부 웨이퍼 [11], [12]에 대한 실제 계측 데이터를 사용하여 주기적으로 예측 모델을 업데이트하는 것입니다. 예방 유지 보수와 같이 프로세스와 관련된 알려진 이벤트에 따라 기간을 간단히 결정할 수 있습니다. 그러나 데이터 특성의 변화는 알려진 사건과 정확히 일치하지 않습니다. 즉, 모든 이벤트가 데이터에 영향을 주는 것은 아니며, 데이터 특성의 변경은 예기치 않게 발생할 수 있습니다 [13]. 데이터 특성은 이벤트 발생에 관계없이 시간에 따라 점진적으로 변경되는 경우가 많습니다. 추가 문제는 모델을 충분히 업데이트하기 위해 실제로 측정해야 하는 웨이퍼 수를 결정하는 것입니다. 많은 양의 실제 계측 데이터를 포함하는 잦은 업데이트로 인해 데이터 특성의 변화를 정확하게 반영하는 예측 모델이 생성되지만 비용이 추가로 발생합니다. 반대로, 모델이 드물게 갱신된다면 예측 모델의 정확성은 희생 될 수 있다 [14]. 이러한 절충을 완화하기 위해, 가상 계측 시스템이 데이터 특성의 웨이퍼 대 웨이퍼 변화를 모니터링하고 변화가 감지 될 때 즉시 예측 모델을 업데이트하는 것이 바람직할 것이다.

이 점을 고려하여 본 논문에서는 적응형 업데이트를 기반으로 한 지능형 가상 계측 시스템을 제안합니다. 우리는 가상 메트롤로지의 실제 배치를 위한 실제 계측 비용을 줄이면서 우수한 계측 성능을 얻는 것을 목표로 합니다. 제안된 시스템은 시스템의 현재 예측 모델에 맞지 않는 웨이퍼에 대한 실제 계측을 수행하고 실제 계측 결과를 통합하기 위해 즉시 모델을 업데이트합니다. 제안 된 가상 계측 시스템은 신뢰성 평가와 예측 모델 업데이트의 두 가지 주요 모듈로 구성됩니다. 첫 번째 모듈은 현재 예측 모델의 가상 메트롤로지 결과가 주어진 웨이퍼에 얼마나 신뢰할 수 있는지 추정하고 모델을 업데이트 해야 하는지 여부를 결정합니다. 현재 예측 모델이 업데이트 되어야 한다고 결정되면, 제 2 모듈이 활성화되어 모델을 웨이퍼의 실제 측정치를 점진적으로 업데이트한다. 인공 신경망 (ANN)의 앙상블은 예측 모델로 사용되는 반면 앙상블 내의 개별 ANN의 예측 분산은 첫 번째 모듈에서 신뢰도를 추정하는 데 사용됩니다. 이러한 방식으로, 웨이퍼에 대한 실제 계측은 예측 모델을 업데이트 할 필요가 있을 때만 선택적으로 수행되어 가상 계측 시스템의 효율을 향상시킨다. 우리는 반도체 제조 회사에서 수집 한 실제 데이터 집합에 대한 실험을 통해 제안 된 시스템의 효과를 입증합니다.

3. Proposed virtual metrology system
3.1. System overview

업데이트 기능은 이러한 저 신뢰성 웨이퍼에 대한 실제 계측 데이터를 예측 모델에 채택합니다. 이 기능을 통해 실제 계측이 수행 될 때 예측 모델이 즉시 업데이트됩니다. 이를 통해 가상 계측 시스템은 데이터 특성의 변화를 적응 적으로 통합하여 높은 계측 성능을 보장 할 수 있습니다. 가상 계측 시스템의 전체 워크 플로가 그림 1에 나와 있습니다.

Algorithm 1 Metrology for wafers at time t
Algorithm 1 presents the pseudocode for how the metrology values are produced for wafers in the lot at time t.

Paper [5]: A virtual metrology system for semiconductor manufacturing
요즘 반도체 생산은 수백 가지의 개별 프로세스로 구성된 매우 복잡해졌습니다. 결함이 있는 웨이퍼가 초기 단계에서 생성되었지만 마지막 순간에 발견되면 불필요한 자원 소비가 불가피합니다. 각 프로세스가 완료되면 각 웨이퍼의 품질을 측정하여 자원을 절약 할 수 있지만 연속 공정의 각 쌍 사이에 추가 측정 프로세스를 삽입하면 총 생산 시간이 크게 늘어나기 때문에 비현실적이고 비실용적입니다. Metrology는 오늘날 제품 품질 모니터링 도구로 사용되는 것과 같이 샘플링 된 웨이퍼의 일부만 처리합니다. 한편, VM (Virtual Metrology)은 생산 장비 데이터 및 선행 계측 결과를 기반으로 모든 웨이퍼의 계측 측정을 예측할 수 있게 합니다. 따라서 잘 설정된 VM 시스템은 제품 품질을 향상시키고 생산 비용과 주기 시간을 단축하는 데 도움이 될 수 있습니다. 본 논문에서는 다양한 데이터 마이닝 기술을 기반으로 한 반도체 제조 공정의 식각 공정을 위한 VM 시스템을 개발한다. 실험 결과에 따르면 VM 시스템은 계측 측정을 정확하게 예측할 수 있을 뿐만 아니라 오류가 있는 웨이퍼를 합리적으로 확신 할 수 있습니다.

반도체 제조에서, 계측은 웨이퍼가 레시피에 따라 적절히 처리되었는지를 확인하기 위해 특정 공정 후에 수행된다. 반도체 제조 공정이 더욱 복잡해지고 허용되는 임계 치수 (CD)의 범위가 좁아짐에 따라 공정 중 공구 세팅을 약간 변경하면 최종 생산량이 크게 손실 될 수 있습니다. 따라서 도량형은 Run-to-Run (R2R) 제어와 함께 높은 제품 품질을 달성하는 열쇠가 됩니다. R2R 제어는 공구 설정을 조정하기 위해 계측 결과에 따라 현재 웨이퍼의 정보를 다음 공정 단계 (순방향 루프) 또는 이전 공정 단계 (후진 루프)에 제공합니다. 적절한 R2R 제어는 웨이퍼의 최종 수율을 증가 시키며, 이는 결과적으로 높은 제품 품질을 초래한다. 계측이 반도체 제조에서 매우 중요하게되었지만, 현재 계측 시스템에는 두 가지 단점이 있습니다. 첫째, 웨이퍼에 많은 부가가치 없이 총 공정의 사이클 시간을 증가시킨다 (Chang et al., 2006, Su 외, 2007, Yung-Cheng and Cheng, 2005). 둘째, 계측은 단지 몇 개의 샘플링 된 웨이퍼에 의존하기 때문에 모든 웨이퍼의 품질을 보장 할 수 없다 (Chen et al., 2006, Lin et al., 2006).

그림 1 [중요] 은 실제 계측 및 VM의 프로세스를 보여줍니다. 도량형 값은 특정 프로세스 후 샘플링 된 몇 개의 웨이퍼에 대한 계측 장비로 측정됩니다. 계측 결과는 공구 사양을 조정하기 위해 공정 엔지니어에게 제공됩니다. 이 예에서는 실제 계측에서 6 개의 웨이퍼 측정 중 2 개만 사용할 수 있습니다. 반대로 VM은 데이터 마이닝 모델을 사용하여 프로세스 센서 데이터와 이전 계측 측정 값을 기반으로 모든 웨이퍼의 계측 값을 예측합니다. 6 개의 웨이퍼를 모두 실제 계측없이 사용할 수 있습니다.

잘 확립 된 VM 시스템은 몇 가지 이점을 가지고 있습니다. 첫째, VM은 실제 계측에 필요한 비용과 시간을 줄일 수 있습니다 (Chen et al., 2005, Yung-Cheng and Cheng, 2005). 둘째, VM은 프로세스 엔지니어의 관점에서 투명하며 (Besnard & Toprac, 2006), 제조 과정에서 인간 편견을 제거 할 수 있습니다. 셋째, VM은 모든 웨이퍼의 계측 값을 예측하고 엔지니어가 적시에 적절하게 적절한 결정을 내릴 수 있도록 도와줌으로써 최종 생산량을 향상시킵니다 (Chang et al., 2006, Yung-Cheng and Cheng, 2005). 넷째, VM은 실시간 예측 계측 데이터를 기반으로 예측 유지 보수를 가능하게합니다 (Yung-Cheng & Cheng, 2005). 마지막으로, VM은 예정된 모니터링 사이의 성능 드리프트를 감지 할 수 있습니다 (Lin et al., 2006).

VM은 반도체 제조에 많은 이점을 가지고 있지만 해결해야 할 몇 가지 문제가 있습니다. 첫째, 장비 센서 및 실제 계측 측정에서 너무 많은 후보 입력 변수가 있습니다. 설상가상으로 웨이퍼의 수는 대개 매우 적습니다. 그 이유는 계측 프로세스에서 몇 개의 샘플링 된 웨이퍼 만 측정되기 때문입니다. 따라서 VM 시스템을 구축하는 것은 입력 변수가 너무 많을뿐만 아니라 사용 가능한 웨이퍼가 부족하기 때문에 어려움을 겪습니다. 높은 입력 차원이 예측 모델의 성능을 저하시킬 수 있으므로 VM 시스템을 구축 할 때 관련 입력 변수의 최적 하위 집합을 구성하는 방법을 고려해야합니다. 둘째, 결함이 적은 웨이퍼가 극히 적습니다. 이 경우, 결함이있는 웨이퍼와 정상 웨이퍼를 올바르게 학습하기가 어렵 기 때문에 이진 분류 기반 결함 검출기가 정확하게 작동하지 않습니다.
본 논문에서는 다양한 데이터 마이닝 기법을 사용하여 정확한 VM 모델을 구축했습니다. 변수 선택 및 변수 추출과 같은 차원 축소 기술은 많은 수의 입력 변수를 처리하는 데 사용되었지만 최첨단 예측 알고리즘은 VM 모델의 정확성을 높이기 위해 사용되었습니다. 장애가있는 웨이퍼 검출기로서의 VM 모델의 능력 또한 다루어졌다.

3. Virtual metrology system
우리는 그림 2에 나타난 절차에 따라 VM 시스템을 개발했다. 각 단계는 다음 하위 절에서 자세히 설명 할 것이다.
Fig. 2. Virtual metrology system building process.
Data Acquisition, Data Processing, Dimensionality Reduction, Training VM Models, Performance Evaluation
VM1 predicts metrology measurements of wafers processed in Etching1 based on sensor data collected from Etching1 and the preceding actual metrology measurements. VM2 predicts metrology measurements of wafers processed in Etching2 based on sensor data collected from Etching2 and the preceding actual metrology measurement. Production sensor data and actual metrology measurements used in our experiment were collected for three months.

이 아래 LotID, WaferID, StepID (8개 Step)가 있다. [중요]
There are four metrology targets: three for VM1 and one for VM2. Because we developed a customized prediction model for each target, VM1 consists of three predictors while VM2 has one predictor. Each metrology target had its own control specification, such as mean, upper control limit (UCL), and lower control limit (LCL), as summarized in Table 3. Note that the values shown in the table are re-scaled for a proprietary reason. Since the purpose of VM is not only to predict target values but also to detect faulty wafers, whose metrology values are outside the control limit, we utilized the control specification as thresholds for fault detection.

3.5. Performance measure
We used two performance measures to evaluate VM models. In order to evaluate how well a VM model fits the relation between input data and metrology target values, mean squared error (MSE) was used,

Paper [9]: Adaptive virtual metrology design for semiconductor dry etching process through locally weighted partial least squares

[2] Application development of virtual metrology in semiconductor industry
4.4 Advanced Process Control
In a 300mm FAB environment which is developed with advanced nanotechnology, process control is much more difficult then before because of the much more tighten process window in advanced technology and non-visible defect.
Process control specification is easily to be out of the tool's capability. We originally rely on the metrology data feedback to APC (advanced process control) system control for recipe adjustment.
Virtual metrology integrated with real-time tool sensor data validation and real-time tool performance forecast, it can be adapted to advanced process control loop to provide real-time tool control capability. This real-time process control depicted in Fig 8 can improve wafer quality, tool productivity and cycle time.

VM성능에서 MAPE 사용
(Cited by An intelligent virtual metrology system with adaptive update for semiconductor manufacturing)
