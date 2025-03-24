[@JustHm](https://github.com/justhm)

## 유닛 테스트 시도하기

일전에 Unit Test, UI Test 하는법을 알아와 다음 프로젝트에서는 꼭 적용해봐야지! 라는 다짐을 가진지 6개월.. 적용해본적이 없다.

그래서 이번 팀프로젝트를 통해 통합 Service 구현(CoreData, FileManager, Moya)을 뷰에 적용하기 전에 테스트를 해보기로 했다.

마침 Service 구현이 완성되었지만, 아직 뷰가 완성되지 않은곳이 많아 여유롭게 테스트를 해볼 수 있었다.

## 테스트 코드 작성해보기

### 테스트 초기 세팅

```swift
@testable import Pinit

final class PinitTests: XCTestCase {
    var service: Service!

    var context: NSManagedObjectContext!
    var imageStore: ImageStoreRepository!
    var moya: MoyaProvider<Router>!
    
    override func setUpWithError() throws {
        let container = NSPersistentContainer(name: "Pinit")
        let description = NSPersistentStoreDescription()
        description.type = NSInMemoryStoreType // 임시 메모리에 저장되게함.
        container.persistentStoreDescriptions = [description]
        container.loadPersistentStores { storeDescription, error in
            XCTAssertNil(error, "CoreData In-Memory Store 생성 실패")
        }
        context = container.newBackgroundContext()
        
        let tempDIR = URL(fileURLWithPath: NSTemporaryDirectory())
        imageStore = ImageStoreRepositoryImpl(fileManagerURL: tempDIR) // 임시 메모리에 사진 저장되게함.
        
        moya = MoyaProvider<Router>()
        
        service = ServiceImpl(
            dbRepository: DBRepositoryImpl(context: context),
            imageStore: imageStore,
            moyaProvider: moya
        )
    }
...
}
```

먼저 CoreData, FileManager 의 경우 Repository로 따로 구현을하고 이를 Service에서 주입받아 사용하게 만들었는데,

테스트에서는 CoreData, FileManager에 `NSInMemoryStoreType`, `NSTemporaryDirectory` 옵션을 줬다.

나중에 테스트시 임시 메모리에서 동작하게 해 테스트 데이터가 저장되지 않게하기 위함이다.

```swift
func test_샘플데이터로_핀추가_확인() throws {
    // Given
    let pins = PinEntity.sampleData
    // When
    for pin in pins {
        // Then
        XCTAssertTrue(service.addPin(pin: pin), "Pin 추가 실패")
    }
    do {
        let request = PinDTO.fetchRequest()
        let fetchResult = try context.fetch(request)
        XCTAssertEqual(fetchResult.count, PinEntity.sampleData.count, "추가된 Pin 개수 다름")
    }
    catch {
        XCTFail("Fetch 실패: \(error.localizedDescription)")
    }
}
func test_핀_전부가져오기() {
    // Given
    for sample in PinEntity.sampleData {
        XCTAssertTrue(service.addPin(pin: sample), "Pin 추가 실패")
    }
    
    // When
    var pins: [PinEntity] = []
    service.fetchAllPins { items in
        pins = items
        
        // Then
        XCTAssertEqual(pins.count, PinEntity.sampleData.count, "Pin 개수 다름")
        for i in 0..<pins.count { //저장 순서 보장 되나봄
            XCTAssertEqual(pins[i], PinEntity.sampleData[i], "Pin 데이터가 다름!!")
        }
    }
}
```

테스트는 간단히 작성했다!

이번 테스트에서 의의는 제대로 동작하는지 뷰에 연결전 확인이 제일 컸다.

확인했던 문제는...

1. Moya 문제점
    1. 디코딩 에러
2. CoreData 문제점
    1. Predicate 쿼리문에 파라미터가 제대로 넘어가지 않아 제대로 페치되지 않음

뷰에 연결하기 전 체크하고 수정하여 정말 연결만 하면 완성되게 서비스를 구현할 수 있었다.