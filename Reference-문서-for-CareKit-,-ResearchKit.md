# CareKit

## OCKStore
CareKit 에서 사용하는 디폴트 저장공간. 아래에 깔린 데이터 베이스는 코어 데이터임. 디폴트 저장소이다보니, 준수하는 프로토콜이 많은데, 아래는 인스턴스를 가지는 델리게이트 프로토콜들만 나열한 것.
* OCKCarePlanStoreDelegate, 
* OCKContactStoreDelegate, 
* OCKOutcomeStoreDelegate, 
* OCKPatientStoreDelegate, 
* OCKResetDelegate, 
* OCKTaskStoreDelegate 

## OCKHealthKitPassthroughStore
OCKEventStore의 서브클래스로, HealthKit의 결과물을 transparent하게 수정할 수 있도록 특화된 저장공간

## OCKHealthKitLinkage
HealthKit으로부터 어떻게 outcome 값을 얻어오는지에 대한 설정

## OCKTask

## OCKSchedule

## OCKContact


# ResearchKit
