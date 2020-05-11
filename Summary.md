https://blog.lgcns.com/2028 제조에서 edge computing
Classification at the Edge: Implementation and Performance Evaluation   kubernetes, edge

1. MAD (Mean Absolute Deviation) : Sum of|A - F|/n
2. RMSE : 에러가 예측하려는 크기에 의존적인 에러 존재
          https://brunch.co.kr/@chris-song/34
3. MAPE (Mean Absolute Percent Error) : MAD
   - MAPE는 scale에 민감, 실제 값이 0 근처의 값에서는 사용하기 어려움
   - http://blog.naver.com/PostView.nhn?blogId=wjn21&logNo=220678061744&parentCategoryNo=&categoryNo=12&viewDate=&isShowPopularPosts=false&from=postView
   - RMSE의 크기 의존적인 부분의 단점을 커버
   - 이 단점에 대응하기 위해 MPE도 추가로 확인하는게 좋음
4. MPE (Mean Percent Error)
5. R-square

NoSQL 개요
비관계형, 비구조적인 데이터를 다수의 서버에 분산저장하는 데이터베이스로 'Shared Nothing ' 방식의 수평확장이 가능하다.
NoSQL은 데이터 모델 측면에서 Key-Value, Document, Column Family, Graph 형으로 구분된다.  

Wafer DB : Mining semiconductor manufacturing data for productivity improvement - an integrated relational database approach

Container : An Implementation of Scalable High Throughput Data Platform for Logging Semiconductor Testing Results

2. 메타정보는 RDB 
   1) Product : pno#, Prod Name, 
   2) ProductSpec : sno#, pno@, sname, u_limit, l_limit
   3) ProcStep : psno#, pno@, recipe, ptime, psname
   4) ProcessSpec : spno#, psno#, sname, u_limit, l_limit
   5) Equipment : Equid#, Equipname, location, state
   6) ProcessStep_Equ : psno#, Equid#
   7) Job : Job id#, job_flag (Batch, Wafer), start_time, due_date, order_no
   8) Process : Proc#, Equid#, Job id#, start_time, end_time, Arrival_time, state (passed/working/waiting)
      Measurement(설비/공정변수) : Proc#, Equip_variable, value
	  
3. RDB 핵심  설비변수/공정변수는 어떻게?
    Process : Proc#, Equid#, #Lot_ID, #wafer_ID, input_recipe[], start_time, end_time, 
	          Arrival_time (barcode, rfid에 의한 도착 시간), state (대기, 가공 중, 가공완료, 계측)
	설비변수 Measurement : Proc#, Equip_variable[], value[] (가공중에 측정된 설비변수(Recipe에 정의)로 센서에 의해 기록)
	공정변수 Measurement : Proc#, Proc_variable[], value[] ==> (가공 후, 계측장비에 센서에 의해 기록)
	
	ProcessStepSoec_Equ : Equid#, psno#, pno@, recipe, ptime, spno#, u_limit, l_limit
	Equipment : Equid#, Equipname, location, state(작업중 / 보전을 위한 점검중 / 고장)
	Product, ProdcutSpec, Order, Job, Worker 등은 동일 

4. DB는 Virtaul Equipment Temporal DB와 Fab Meta DB (실험의 변수 내용들이 들어가야 함)
   - RDB : Fab Meta DB (Product, ProdcutSpec, Equipment, Order, Worker 등 마스터 정보)
   - NoSQL : Virtaul Equipment Temporal DB
     key-value, Column-Family, Document, Graph
	 특별한 용도의 Time Series DB, In-Memory DB 사용
	 ==> WIP 중심의 실제 및 가상 계측 정보 (Process, 설비 및 공정 Measurement 정보)
	 참고 : https://toma0912.tistory.com/83

5. 자.. 이제 RDB를 NoSQL로 변환해 보자..
   Local VE Trace DB 
   Proc#, Equid#, #Lot_ID, #wafer_ID, input_recipe[], start_time, end_time, 
	          Arrival_time (barcode, rfid에 의한 도착 시간), state
   
   1. Actual Process Table
	   Process_ID, Equip ID, Lot ID, 
	   Input_Recipe {
		  recipe_name[], value[]
		  예제 
		  Lithography (렌즈초점 매개변수, 노출된 빛의 이온주입량)
		  Plasma Etch (RF 전력, chamber 압력, 전극 간격, 가스유량)
		  ....
		}
	   Start_time,
	   End_time,
	   Arrival_time (barcode, rfid에 의한 도착 시간), 
	   State (대기, 가공중, 가공완료, 계측),
	   EQ Mesurement (설비, FD 변수) {
		 EQ_variable[], value[]
		 예제 ------
		 압력,
		 헬륨가스,
		 전압1, 
		 전압2,
         가스종별 농도
		 ....
	   },
	   Proc Mesurement (공정 변수) {
		 Proc_variable[], value[]
		 예제 ------
		 CD,
		 CD균일도
		 ....
	   }
	   
	2. Actual Metrology Table {
	   Process_ID, Equip ID, Lot ID, Wafer_ID,
	   EQ Mesurement (설비, FD 변수) {
		 EQ_variable[], value[]
		 예제 ------
		 압력,
		 헬륨가스,
		 전압1, 
		 전압2,
         가스종별 농도
		 ....
	   },
	   Proc Mesurement (공정 변수) {
		 Proc_variable[], value[]
		 예제 ------
		 CD,
		 CD균일도
		 ....
	   }
	}
	
	3. Virtual Metrology Table {
	   Process_ID, Equip ID, Lot ID, Wafer_ID,
	   FD Mesurement (설비, FD 변수) {
		 EQ_variable[], value[]
		 예제 ------
		 압력,
		 헬륨가스,
		 전압1, 
		 전압2,
         가스종별 농도
		 ....
	   },
	   Proc Mesurement (공정 변수) {
		 Proc_variable[], value[]
		 예제 ------
		 CD,
		 CD균일도
		 ....
	   }
	}
	   
	
	Global VE Trace DB {
		Lot ID, 
		Wafer ID,		
		Process Step No (CVD, Etching)....{
			EQU_ID,
			Process ID,
            Flag (Actaul, VM)
			Input_Recipe {
				recipe_name[], value[]
				예제 
				Lithography (렌즈초점 매개변수, 노출된 빛의 이온주입량)
				Plasma Etch (RF 전력, chamber 압력, 전극 간격, 가스유량)
				....
			}
			Start Time,
			End Time,
			FD Mesurement (설비, FD 변수) {
				EQ_variable[], value[]
				예제 ------
				압력,
				헬륨가스,
				전압1, 
				전압2,
				가스종별 농도
				....
			},
			Proc Mesurement (공정 변수) {
				Proc_variable[], value[]
				예제 ------
				CD,
				CD균일도
				....
			}			
	   }

