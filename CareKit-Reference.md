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
카드는 careKitStyle(_:) 를 이용해 스타일링 할 수 있다.

### InstructionsTaskView
컨트롤러가 변하면 업데이트를 받는 카드. 뷰는 헤더뷰, 멀티-라인 레이블, 그리고 완료 버튼을 가지고 있음.
CareKit에서, 이 뷰는 테스크를 위한 특정 이벤트를 디스플레이하기 위한 것이다. 버튼의 상태는 이벤트의 완료상태를 나타낸다.
옵저브하는 컨트롤러를 업데이트 한다. 기본적으로, 컨트롤러로부터 오는 데이터는 뷰에 매핑된다. 매핑은 뷰를 리턴하는 클로저에 의해 커스터마이즈 될 수 있다. 클로저는 컨트롤러가 변경될 때 마다 호출된다. 
카드는 careKitStyle(_:) 를 이용해 스타일링 할 수 있다.

### NumericProgressTaskView
진행단계와 목표 값에 대해 헤더, 인스트럭션 그리고 인디케이터를 표시하는 카드.
CareKit에서, 이 뷰는 테스크의 특정 이벤트를 디스플레이하기 위해 사용됨

### OCKCartesianGraphView
축 위에 OCKMultiGraphableView를 표시한다. 초기화메소드는 enum값인 PlotType을 받아서 몇 가지 일반적인 그래프 타입 중 선택할 수 있도록 한다.


### OCKView
UIView의 서브클래스, OCKStylable 프로토콜을 준수한다.

### OCKStylable 프로토콜
OCKStyler 타입의 customStyle 변수 , style() 함수 , styleDidChange() 함수에 대한 구현 선언

### OCKStyler 프로토콜
color : OCKColorStyler , dimension : OCKDimensionStyler , animation : OCKAnimationStyler , appearance : OCKAppearanceStyler 에 대한 구현 선언.
OCKColorStyler 는 시스템 컬러들에 대한 매칭 값을 가지는 프로토콜이며, OCKDimensionStyler 는 크기에 대한 기본값을 가지는 프로토콜, OCKAnimationStyler는 뷰 애니메이션의 stateChangeDuration 값(0.2)을 가지는 프로토콜, OCKAppearanceStyler는 쉐도우, 라인너비, 코너 래디우스 등의 기본값을 가지는 프로토콜임. 전반적으로는 look & feel 영역을 담당하는 기본값들을 가지고 있는 프로토콜. OCKStylable 을 준수하는 OCKView는 기본적으로 레이블 컬러와 생긴 모양등이 통일성을 가지게 된다.


## ViewControllers

### OCKSimpleContactViewController
OCKContactViewController 의 서브클래스이며 OCKSimpleContactController , OCKSimpleContactViewSynchronizer 프로토콜 준수
연락처는 OCKSynchronizedStoreManager 에 있는 연락처를 이용해 초기화 하고 싱크로나이즈 한다.

### OCKSimpleContactViewController
Simple 과 동일한 구조로 Detailed 정보를 표시한다.


## OCKGraphable 파일내의 프로토콜들

### OCKCartesianGridProtocol
그래프에 그려질 수 있는 뷰나 레이어는 이 프로토콜을 준수한다. 
x축의 최소 - 최대값 , y축의 최소 - 최대값. 디폴트 값은 100

### OCKSinglePlotable : OCKCartesianGridProtocol
하나의 데이터 시리즈만을 그리는 뷰는 이 프로토콜을 준수한다. [CGPoint]로 데이터 포인트 값을 받는다

### OCKMultiPlotable : OCKCartesianGridProtocol
다수개의 데이터 시리즈를 지원하는 뷰는 이 프로토콜을 준수한다. 데이터 시리즈는 [OCKDataSeries] 값으로 받는다.
그래프의 Bounds 는 시리즈 내의 각 값의 flatMap을 통해 최대. 최소값을 구한 뒤 디폴트 값과의 비교를 통해 정한다.

### OCKGradientPlotable
gradientLayer: CAGradientLayer 변수와 pointsLayer: CAShapeLayer 변수, 그리고 makePath() 함수로 이루어진 프로토콜.
drawPoints() 명령으로 그래프를 그린다.


### struct OCKDataSeries : Equatable
챠트에 그려질 데이터 그룹 하나를 나타냄. 대부분의 경우, CareKit은 다수개의 데이터 시리즈를 받아서 그리는데, 몇 개의 데이터 시리즈가 하나의 축 위에서 쉽게 비교할 수 있도록 하기 위함이다. 
각 데이터 시리즈가 dataPoints: [CGPoint] 를 가지므로, [OCKDataSeries]는 dataPoints 의 배열이 되는 구조. 
title 과 size 외에 gradient의 Start/End Color 값을 가짐.