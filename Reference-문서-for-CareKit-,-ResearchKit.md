# CareKit

## OCKStore
CareKit 에서 사용하는 디폴트 저장공간. 아래에 깔린 데이터 베이스는 코어 데이터임. 디폴트 저장소이다보니, 준수하는 프로토콜이 많은데, 아래는 인스턴스를 가지는 델리게이트 프로토콜들만 나열한 것.
* OCKCarePlanStoreDelegate, 
* OCKContactStoreDelegate, 
* OCKOutcomeStoreDelegate, 
* OCKPatientStoreDelegate, 
* OCKResetDelegate, 
* OCKTaskStoreDelegate 

Delegate가 아닌 프로토콜
* CareTaskProgress
> - 테스크에 대한 사용자의 진행상황을 나타내는 프로토콜. (사용자가 의사의 지시를 얼마나 수행하고 있나)
> - fractionCompleted 변수를 통해 진행상황을 Double 값으로 읽는다.

### Enums
```
enum OCKAdherence : Equatable
case noTasks
case noEvents
case progress(_ fractionCompleted: Double)
```

```
enum OCKAdherenceAggregator
case outcomeExists : 각각의 이벤트에 아웃컴이 있는지에 대한 퍼센테이지를 계산. 이벤트 있으면 100%, 없으면 0%
case percentOfOutcomeValuesThatExist : 아웃컴의 값을 아웃컴 기대값으로 나눈 것.
case compareTargetValues :
casae percentOfTargetValuesMet
case custom(_ closure: ([OCKAnyEvent]) -> OCKAdherence) : 하루에 의미있는 이벤트에 동작하고 adherence value를 리턴하는 커스텀 클로저를 지정.
```

## OCKHealthKitPassthroughStore
OCKEventStore의 서브클래스로, HealthKit의 결과물을 transparent하게 수정할 수 있도록 특화된 저장공간

## OCKHealthKitLinkage
HealthKit으로부터 어떻게 outcome 값을 얻어오는지에 대한 설정

## OCKTask

## OCKSchedule

## OCKContact


# ResearchKit
