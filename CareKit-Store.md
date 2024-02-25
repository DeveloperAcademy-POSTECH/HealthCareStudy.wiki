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
/// An `OCKCarePlan` represents a set of tasks, including both interventions and assesments, that a patient is supposed to complete as part of his
/// or her treatment for a specific condition. For example, a care plan for obesity may include tasks requiring the patient to exercise, record their
/// weight, and log meals. As the care plan evolves with the patient's progress, the care provider may modify the exercises and include notes each
/// time about why the changes were made.


### struct OCKContact: Codable, Equatable, Identifiable, OCKAnyContact
/// An `OCKContact` represents a contact that a user may want to get in touch with. A contact may be a care provider, a friend, or a family
/// member. Contacts must have at least a name, and may optionally have numerous other addresses at which to be contacted.

### struct OCKHealthKitTask: Codable, Equatable, OCKAnyVersionableTask, OCKAnyMutableTask
/// An `OCKHealthKitTask` represents some task or action that a patient is supposed to perform. Tasks are optionally associable with an `OCKCarePlan`
/// and must have a unique id and schedule. The schedule determines when and how often the task should be performed, and the
/// `impactsAdherence` flag may be used to specify whether or not the patients adherence to this task will affect their daily completion rings.


### struct OCKOutcome: Codable, Equatable, Identifiable, OCKAnyOutcome
/// An `OCKOutcome` represents the outcome of an event corresponding to a task. An outcome may have 0 or more values associated with it.
/// For example, a task that asks a patient to measure their temperature will have events whose outcome will contain a single value representing
/// the patient's temperature.


### struct OCKPatient: Codable, Equatable, Identifiable, OCKAnyPatient
환자를 나타내는 구조체

### struct OCKTask: Codable, Equatable, OCKAnyVersionableTask, OCKAnyMutableTask
/// An `OCKTask` represents some task or action that a patient is supposed to perform. Tasks are optionally associable with an `OCKCarePlan`
/// and must have a unique id and schedule. The schedule determines when and how often the task should be performed, and the
/// `impactsAdherence` flag may be used to specify whether or not the patients adherence to this task will affect their daily completion rings.

### typealias OCKStoreProtocol = OCKPatientStore & OCKCarePlanStore & OCKContactStore & OCKEventStore
(typealias OCKAnyStoreProtocol = OCKAnyPatientStore & OCKAnyCarePlanStore & OCKAnyContactStore & OCKAnyEventStore)
/// CareKit can support any store that conforms to this protocol. The `OCKStore` class included in CareKit is a CoreData store that the implements
/// `OCKStoreProtocol` to provide on device storage. Support for other databases such as JSON files, REST API's, websockets, and 3rd part databases
/// can be added by conforming them to `OCKStoreProtocol`.
///
/// `OCKStoreProtocol` requires that a minimum level of functionality be provided, and then provides enhanced functionality via protocol extensions.
/// The methods provided by protocol extensions are naive implementations and are not efficient. Developers may wish to use the customization points
/// on `OCKStoreProtocol` to provide more efficient implementations that take advantage of the underlying database's native features.
///
/// - Remark: All methods defined in this protocol are required to be implemented as batch operations and should function as transactions.
/// If any one operation should fail, the state of the store should be returned to the state it was in before the transaction began. For example,
/// if an attempt to save an array of 10 outcomes fails on the 6th outcome, the first successfully persisted 6 outcomes must be rolled back to restore
/// the store to the state it was in prior to the transaction.