[@HISEHOONAN](https://github.com/HISEHOONAN)

### 1. **FSCalendar 기본 설정**

`FSCalendar`는 iOS에서 캘린더를 쉽게 구현할 수 있는 라이브러리로, 다음과 같은 설정을 통해 사용되었습니다:

- **UI 설정:**
    - **배경색 및 모서리 설정:** 캘린더의 배경색을 흰색으로, 모서리는 `10`으로 둥글게 처리하고, 테두리 색상은 라벤더 색상(`Lavender10`)으로 지정했습니다.
    - **글꼴 설정:** 캘린더의 제목(년월), 요일, 날짜에 대해 각각 다른 폰트를 설정했습니다.
        - `headerTitleFont`: 제목(년월) 폰트를 `Pretendard_Bold20`로 설정
        - `weekdayFont`: 요일 폰트를 `Pretendard_Medium16`로 설정
        - `titleFont`: 날짜 폰트를 `Pretendard_Medium14`로 설정
    - **색상 설정:**
        - **오늘 날짜:** 오늘 날짜는 `Lavender10` 색상으로 강조하고, 선택 시 `Purple50` 색상으로 표시됩니다.
        - **요일 색상:** 일요일은 빨간색(`systemRed`), 토요일은 보라색(`Purple`)으로 표시하며, 나머지 평일은 기본 색상(`label`)을 사용합니다.
    - **Header (연도, 월) 포맷:** "YYYY년 MM월" 형식으로 설정하여 한국어로 연도와 월을 표시합니다.
- **기타 설정:**
    - **Locale 설정:** `ko_KR`로 설정하여 한국어로 날짜 정보를 표시합니다.
    - **첫 번째 주 시작 요일 설정:** 첫 번째 요일을 월요일(1)로 설정했습니다.
    - **헤더 최소 알파 값:** `headerMinimumDissolvedAlpha` 값을 `0.0`으로 설정하여 헤더가 스크롤될 때 완전히 사라지도록 처리했습니다.
    - **Placeholders:** 날짜가 없는 영역을 숨기도록 `placeholderType = .none`으로 설정했습니다.

### 2. **FSCalendar Delegate Methods**

`FSCalendarDelegate` 및 `FSCalendarDataSource` 프로토콜을 활용하여 캘린더에서 선택된 날짜에 따라 특정 동작을 처리했습니다.

- **날짜 선택:** 사용자가 특정 날짜를 선택하면 `didSelect` 메소드가 호출되어 해당 날짜의 `PinEntity` 데이터를 가져오고, 이를 `PinCollectionViewAdapter`에 전달하여 컬렉션 뷰를 업데이트합니다.
    
    ```swift
    func calendar(_ calendar: FSCalendar, didSelect date: Date, at monthPosition: FSCalendarMonthPosition) {
        service.fetchPinsByDate(date: date) { items in
            self.adapter?.data = items
            self.PinCollectionView.reloadData()
        }
    }
    
    ```
    
- **날짜별 색상 설정:** 날짜의 요일에 따라 색상을 다르게 설정하기 위해 `titleDefaultColorFor` 메소드를 사용하여 일요일은 빨간색, 토요일은 보라색, 나머지 요일은 기본 색상을 사용하도록 설정했습니다.
    
    ```swift
    func calendar(_ calendar: FSCalendar, appearance: FSCalendarAppearance, titleDefaultColorFor date: Date) -> UIColor? {
        let day = Calendar.current.component(.weekday, from: date) - 1
        if Calendar.current.shortWeekdaySymbols[day] == "Sun" || Calendar.current.shortWeekdaySymbols[day] == "일" {
            return .systemRed
        } else if Calendar.current.shortWeekdaySymbols[day] == "Sat" || Calendar.current.shortWeekdaySymbols[day] == "토" {
            return DesignSystemColor.Purple.value
        } else {
            return .label
        }
    }
    
    ```
    

### 3. **FSCalendar Delegate Appearance 설정**

`FSCalendarDelegateAppearance` 프로토콜을 사용하여 날짜 선택 시 특정 날짜의 색상 및 스타일을 커스터마이즈할 수 있습니다. 예를 들어, 오늘 날짜를 강조하고 선택된 날짜와 선택되지 않은 날짜의 색을 다르게 설정했습니다.

### 4. **핵심 UI 설정**

캘린더의 크기와 위치는 `SnapKit`을 사용하여 오토 레이아웃으로 설정했습니다. `PinCalendar`는 `safeAreaLayoutGuide`와 일정 간격을 두고 배치되며, `PinCollectionView`는 캘린더 아래에 위치합니다.

```swift
PinCalendar.snp.makeConstraints{
    $0.top.equalTo(view.safeAreaLayoutGuide)
    $0.leading.trailing.equalToSuperview().inset(16)
    $0.height.equalTo(300)
}
PinCollectionView.snp.makeConstraints{
    $0.top.equalTo(PinCalendar.snp.bottom).offset(16)
    $0.leading.trailing.equalToSuperview()
    $0.bottom.equalTo(view.safeAreaLayoutGuide)
}

```