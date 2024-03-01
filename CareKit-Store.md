## class OCKStore : OCKStoreProtocol, Equatable 
CareKit 에서 사용하는 디폴트 저장공간. 아래에 깔린 데이터 베이스는 코어 데이터임. 디폴트 저장소이다보니, 준수하는 프로토콜이 많은데, 아래는 인스턴스를 가지는 델리게이트 프로토콜들만 나열한 것.

### 지원타입
OCKStore 가 지원하는 모든 타입들, 그리고  해당 델리게이트들
* OCKCarePlan (OCKCarePlanStoreDelegate)
* OCKContact (OCKContactStoreDelegate)
* OCKOutcome (OCKOutcomeStoreDelegate)
* OCKPatient (OCKPatientStoreDelegate) 
* OCKHealthKitTask
* OCKTask (OCKTaskStoreDelegate)
* (OCKResetDelegate)

### 초기화하기
init(
        name: String,
        securityApplicationGroupIdentifier: String? = nil,
        type: OCKCoreDataStoreType = .onDisk(),
        remote: OCKRemoteSynchronizable? = nil
    )
이름과 스토어 타입을 지정함으로서 새로운 스토어 초기화하기. name은 디스크에 저장되는 경우 파일네임이 됨. 두번째 매개변수는 파일을 공유할 샌드박스 앱의 그룹 id 를 받는다. remote 매개변수는 싱크 엔드포인트를 지정함.

## OCKSynchronizedStoreManager
OCKStore를 준수하는 모든 종류의 스토어들을 wrap하고 CareKit 뷰로의 동기화를 제공한다.
스토어의 활동을 listening하는 컨트롤러는 스스로를 store delegate로 설정한다.
OCKPatientStoreDelegate, OCKCarePlanStoreDelegate, OCKContactStoreDelegate, OCKTaskStoreDelegate, OCKOutcomeStoreDelegate 준수. 


### protocol OCKRemoteSynchronizationDelegate : AnyObject
OCKRemoteSynchronizable 로부터 오는 중요한 이벤트를 listen 하기 위해 이 프로토콜을 준수.
func didRequestSynchronization(_ remote: OCKRemoteSynchronizable) 함수는 리모트 엔드포인트가 변경되어 디바이스의 데이터베이스에 반영될 필요가 있을 때마다 호출됨.
func remote(_ remote: OCKRemoteSynchronizable, didUpdateProgress progress: Double) 함수는 사용자에게 진행상황을 알릴 때 리모트에 의해 트리거됨.

### protocol OCKRemoteSynchronizable: AnyObject
CareKitStore 가 내가 선택한 엔드포인트와 싱크를 하기 위해 이 프로토콜을 구현함. 
var delegate: OCKRemoteSynchronizationDelegate? 델리게이트가 설정되면, 리모트 스토어에 의해 전달되는 중요한 이벤트들에 대해 델리게이트가 얼러트를 받게 됨.
automaticallySynchronizes가 true 이면 스토어는 로컬에서 수정된 모든 것에 대해 매번 싱크로나이즈를 하려고 시도할 것임.
func pullRevisions() 함수를 통해 마지막 싱크가 수행된 이후 서버에 만들어진 변경사항들에 대한 도큐먼트를 서버로부터 리비전 레코드를 가져옴.
func pushRevisions() 함수를 통해 디바이스에서 서버로 리비전을 푸시함.
func chooseConflictResolution() 으로 컨플릭 상황 정리함.

### struct OCKRevisionRecord: Equatable, Codable
Revision record는 싱크로나이즈 중에 CareKit 과 리모트 데이터베이스간에 교환하는 기록이다. 각 리비전 레코드는 엔티티와 knowledge vector의 배열을 가지고 있다.
let entities: [OCKEntity] 배열은 수정된 엔티티들이 데이터베이스에 삽입된 순서대로 있다. 처음이 오래된 것.
let knowledgeVector: KnowledgeVector 각 디바이스들이 리비전 레코드를 작성한 순간 알고 있는 다른 디바이스들의 상태 값을 나타낸다. knowledge vector 는 Lamport Timestamps 라고도 하며, 싱크된 클락이 없는 상태에서 싱크를 맞추기 위한 기법.

### struct OCKCarePlan: Codable, Equatable, Identifiable, OCKAnyCarePlan
OCKCarePlan 은 특정 조건에서 환자가 치료의 일환으로 완료하게 되는 테스크의 세트를 나타냄. 교육과 평가를 포함함. 예를 들어, 비만을 위한 케어 플랜은 환자가 운동을 하는 것, 체중을 재는 것, 식사를 기록하는 것을 포함하고 있다. 
케어 플랜이 환자의 진행단계에 따라 발전함에 따라, 케어 공급자는 운동을 수정할 수 있으며, 변경이 생기게 된 이유에 대해 매번 노트를 포함한다.

### struct OCKContact: Codable, Equatable, Identifiable, OCKAnyContact
OCKContact 는 사용자가 연락을 취하기를 원할만한 연락처를 나타낸다. 연락처는 케어 제공자, 친구 또는 가족 구성원이 될 수 있다. 연락처는 최소한 이름을 가지고 있어야 하며, 부가적으로 다양한 다른 연락처들을 가질 수 있음.

### struct OCKHealthKitTask: Codable, Equatable, OCKAnyVersionableTask, OCKAnyMutableTask
OCKHealthKitTask 는 환자가 수행하게 될 어떤 테스크나 액션을 나타낸다. 테스크는 옵셔널하게 OCKCarePlan과 연결될 수 있으며 고유의 id와 스케쥴을 가지고 있어야 한다. 스케쥴은 그 테스크가 언제 , 얼마나 자주 수행되어야 하는지를 결정하며, 'impactsAdherence' 플래그는 환자가 이 테스크를 엄격하게 따라야 하는지가 매일의 완성 링에 영향을 미칠지에 대한 것을 지정하기 위해 사용된다. 

역자 참고 : 'adherence'는 환자가 처방에 엄격하게 따르는 것을 의미하고, 'concordance'는 환자와 의사가 처방에 상호 동의하는 것, 'persistence'는 환자가 처방에 따라 약물을 복용하는 것, 'compliance'는 환자가 의사의 처방에 수동적으로 따르는 것으로 분류된다


### struct OCKOutcome: Codable, Equatable, Identifiable, OCKAnyOutcome
OCKOutcome은 테스크에 해당하는 이벤트의 결과물을 나타낸다. 결과물은 연관된 0 또는 그 이상의 값을 가질 수 있다. 예를 들어, 환자에게 체온을 측정하도록 요청하는 테스크는 결과물로 환자의 체온을 나타내는 하나의 값을 가질 것이다. 


### struct OCKPatient: Codable, Equatable, Identifiable, OCKAnyPatient
환자를 나타내는 구조체

### struct OCKTask: Codable, Equatable, OCKAnyVersionableTask, OCKAnyMutableTask
OCKTask 는 환자가 수행하게 될 테스크 또는 액션을 나타낸다. 테스크는 옵셔널하게 OCKCarePlan과 연결될 수 있으며 고유의 id와 스케쥴을 가지고 있어야 한다. 스케쥴은 그 테스크가 언제 , 얼마나 자주 수행되어야 하는지를 결정하며, 'impactsAdherence' 플래그는 환자가 이 테스크를 엄격하게 따라야 하는지가 매일의 완성 링에 영향을 미칠지에 대한 것을 지정하기 위해 사용된다. 


### typealias OCKStoreProtocol = OCKPatientStore & OCKCarePlanStore & OCKContactStore & OCKEventStore
(typealias OCKAnyStoreProtocol = OCKAnyPatientStore & OCKAnyCarePlanStore & OCKAnyContactStore & OCKAnyEventStore)
CareKit은 이 프로토콜을 준수한다면 어떤 저장소든 지원한다. CareKit 안에 포함되어 있는 OCKStore 클래스는 다바이스 내에서 저장공간을 제공하기 위해 만들어진 OCKStoreProtocol을 준수하는 CoreData 저장소이다. 다른 데이터베이스들 예를 들어 JSON 파일, REST API, 웹소켓, 그리고 다른 제3자 데이터베이스들 역시 OCKStoreProtocol을 준수하도록 해서 추가 가능하다.
OCKStoreProtocol 는 최소 레벨의 기능을 제공하기를 요구하는데, 추가적인 기능 개선은 프로토콜 확장을 통해 제공 가능하다.
프로토콜 확장으로 제공되는 메소드들은 나이브한(세련되지 않은) 구현 이며 효과적이지 않다. 개발자들은 커스터마이즈 포인트인 OCKStoreProtocol을 이용해서 아래에 깔린 데이터베이스가 제공하는 네이티브 기능들을 활용해 더 효과적인 구현을 제공하길 원할 것이다.

- 주목: 이 프로토콜에 정의된 모든 메소드들은 배치 오퍼레이션으로 구현되어야 하며 트랜젝션으로 기능해야 한다. 어떤 동작이든 하나가 실패하면 저장소의 상태는 트랜젝션이 시작되기 전의 상태로 리턴될 수 있어야 한다. 예를 들어, 10개의 결과물의 배열을 저장하려고 시도하는데, 6번째 결과물이 실패한 경우, 첫 번째 성공적으로 저장된 6개의 결과물들이 되돌려져서 저장소를 트랜젝션 이전의 상태로 복구되어야 한다. 