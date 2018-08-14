1. 생산공정관리의 목적은 생산계획에 따라서 실제로 제품을 만드는 현장에서 발생하는 모든 문제를 최적으로 제어하여 수율(Yield)과 생산성(Productivity)을 향상시키는 것이다. 수율은 정상품질의 제품 비율을 뜻하며(불량률의 반대 개념), 생산성은 단위시간 동안 만들어내는 제품 수를 의미한다.

2. Product(또는 Part도 됨)는 Product spec. (제품 규격)에 대한 속성 정보를 다 수 가지고 있으며 각 Product spec.은 Upper limit(상한 값)과 Lower limit(하한 값)을 가지고 있다. 또한 Product의 속성인 Process step(공정진행 단계) 은 제품이 완성되기까지 진행되는 공정에 대한 속성 정보를 담고 있으며 구체적으로 공정 순서를 지정한 Step #, Processing time(가공 시간), 해당 순서에 해당하는 Equipment , 그리고 가공방법에 대한 정보를 담고 있는 Process recipe(공정 레시피) 를 갖는다. 또한 Process step은 해당 공정의 결과를 측정할 때 필요한 공정 규격 정보인 Process spec. (공정 규격)을 속성으로 갖는다. Process spec.은 Product spec.과 유사하게 Upper limit와 Lower limit을 가지고 있다. 

3. Equipment은 가동중인 지, 고장이 났는지 혹은 보전(Maintenance)을 위하여 점검중인 지에 대한 State 정보를 속성으로 갖는다. 

4. Process는 관계임에도 Job의 Arrival time과 가공의 시작과 끝을 기록하는 Start time과 End time 속성이 있다. 그리고 Job이 Equipment에서 대기, 가공 중, 또는 가공완료인지를 기록한 State 속성이 있다. 또한 가공 중에 측정된 설비변수(레시피에 정의) 값을 기록하는 Measurement 속성이 있다. 

5. 설비에는 [그림 2.3]와 같이 다양한 센서가 부착되어 있어 실제로 투입된 설비변수 값을 실시간으로 모니터링하고 이 기록을 근거로 공정이 정상인지 비정상인지를 판단하게 된다.

6.  [그림 2.4]를 보면 Equipment에서 Job의 공정이 진행 중일 때 모니터링 되는 변수를 설비변수라고 하고 공정이 Equipment에서 끝나고 오프라인 계측기(Off-line metrology)로 Job의 상태를 측정한 것을 공정변수라고 한다. 공정변수는 Process spec.의 Upper limit과 Lower limit사이에 존재해야 정상적으로 공정이 완료되었다고 간주한다. 그리고 모든 공정이 완료되면 Job의 상태도 검사해야 하는데 이 때는 Job내의 개별 완제품의 상태를 오프라인 계측기로 측정한다. 완제품의 상태를 출력변수라고 부르며 측정된 값은 Product spec.의 Upper limit과 Lower limit사이에 존재해야 정상 품질의 제품이 된다. 

7. Process Table : run no, start time, end time, arrival time, state, job no, equipment no, worker no