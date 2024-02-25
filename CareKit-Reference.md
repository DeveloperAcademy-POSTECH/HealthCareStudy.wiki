# CareKit

## OCKStore
CareKit 에서 사용하는 디폴트 저장공간. 아래에 깔린 데이터 베이스는 코어 데이터임. 디폴트 저장소이다보니, 준수하는 프로토콜이 많은데, 아래는 인스턴스를 가지는 델리게이트 프로토콜들만 나열한 것.
* OCKCarePlanStoreDelegate, 
* OCKContactStoreDelegate, 
* OCKOutcomeStoreDelegate, 
* OCKPatientStoreDelegate, 
* OCKResetDelegate, 
* OCKTaskStoreDelegate 


## OCKSynchronizedStoreManager
OCKStore를 준수하는 모든 종류의 스토어들을 wrap하고 CareKit 뷰로의 동기화를 제공한다.
스토어의 활동을 listening하는 컨트롤러는 스스로를 store delegate로 설정한다.
OCKPatientStoreDelegate, OCKCarePlanStoreDelegate, OCKContactStoreDelegate, OCKTaskStoreDelegate, OCKOutcomeStoreDelegate 준수. 


## Delegate가 아닌 프로토콜
* CareTaskProgress
> - 테스크에 대한 사용자의 진행상황을 나타내는 프로토콜. (사용자가 의사의 지시를 얼마나 수행하고 있나)
> - fractionCompleted 변수를 통해 진행상황을 Double 값으로 읽는다.

## Enums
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

### OCKHealthKitPassthroughStore
OCKEventStore의 서브클래스로, HealthKit의 결과물을 transparent하게 수정할 수 있도록 특화된 저장공간

### OCKStoreCoordinator
OCKStoreCoordinator 다른 스토어 또는 스토어 그룹으로 연결시키는 특별한 스토어. 읽기와 쓰기에서 다른 동작을 할 수 있다. 어떤 오브젝트가 write 되어야 할 때, 여러 스토어 중 그 오브젝트를 write할 수 있는 스토어를 찾아서 매칭해 줌. CoreData의 Coordinator와 유사.

### OCKHealthKitLinkage
HealthKit으로부터 어떻게 outcome 값을 얻어오는지에 대한 설정

### OCKTask

### OCKSchedule

### OCKContact

## Views

### SimpleTaskView
컨트롤러가 변하면 업데이트 되는 카드. 뷰는 헤더뷰와 완료 버튼을 가지고 있다. 뷰 영역 전체가 Tap 가능하다.
CareKit에서, 이 뷰는 테스크의 특정 이벤트를 표시하기 위해 사용된다. 버튼의 상태는 이벤트의 완료 상태를 나타낸다.
뷰는 observed controller에 의해 업데이트 된다. 기본적으로, 컨트롤러로부터의 데이터가 뷰에 매핑된다. 뷰를 리턴하는 클로저에 의해 커스터마이즈 가능. 컨트롤러다 변할 때마다 호출되는 클로저. 
카드 스타일링 지원 careKitStyle(_:)