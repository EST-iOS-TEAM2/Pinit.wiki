[@HISEHOONAN](https://github.com/HISEHOONAN)
### 1. **Router (Moya의 네트워크 요청 설정)**

`Router`는 `TargetType` 프로토콜을 구현하여 네트워크 요청을 설정하는 곳입니다. 각 API 요청을 구성할 때 필요한 정보를 정의하는 곳입니다.

```swift
var BASEURL : String = "https://api.openweathermap.org/data/2.5"

enum Router {
    case getWeather(lat: Double, lon: Double, lang: String)
}

```

- `BASEURL`: 네트워크 요청의 기본 URL입니다.
- `Router`: `enum` 타입으로 API 요청을 정의하며, 여기서는 `getWeather` 요청만을 다룹니다.
- `getWeather`: 날씨 정보를 가져오는 API 요청으로, `lat`, `lon`, `lang` 파라미터를 받습니다.

### `TargetType` 프로토콜을 구현한 부분

`TargetType` 프로토콜을 통해 네트워크 요청에 대한 여러 정보를 설정합니다:

```swift
extension Router : TargetType {
    var baseURL: URL { URL(string: BASEURL)! }

    var path: String {
        switch self {
        case .getWeather: return "/weather"
        }
    }

    var method: Moya.Method {
        .get
    }

    var task: Moya.Task {
        switch self {
        case .getWeather(let lat, let lon, let lang):
            return .requestParameters(parameters: [
                "lat": lat,
                "lon": lon,
                "appid": Bundle.main.WeaterKey,  // API 키
                "lang": lang,
            ], encoding: URLEncoding.default)
        }
    }

    var headers: [String: String]? {
        return ["Content-Type": "application/json"]
    }
}

```

- `baseURL`: API의 기본 URL을 설정합니다.
- `path`: 요청할 API 엔드포인트를 정의합니다. 여기서는 날씨 정보를 가져오는 `/weather`입니다.
- `method`: HTTP 메서드를 지정합니다. 이 경우 `GET` 메서드를 사용합니다.
- `task`: 요청할 파라미터를 설정합니다. `getWeather` 요청은 위도(`lat`), 경도(`lon`), 언어(`lang`), API 키(`appid`)를 파라미터로 받습니다. 파라미터는 `URLEncoding.default`를 사용하여 URL 쿼리로 인코딩됩니다.
- `headers`: 요청 헤더를 설정하며, JSON 형식으로 데이터를 보내기 위해 `Content-Type: application/json`을 설정합니다.

### 2. **fetchCurrentWeather (네트워크 요청 및 응답 처리)**

`fetchCurrentWeather` 함수는 `Router`에서 정의한 `getWeather` API를 호출하여 날씨 정보를 받아오는 함수입니다.

```swift
func fetchCurrentWeather(latitude: Double, longitude: Double, completion: @escaping (WeatherResponse?) -> Void) {
    provider.request(.getWeather(lat: latitude, lon: longitude, lang: "kr")) { result in
        switch result {
        case .success(let response):
            do {
                let weatherData = try JSONDecoder().decode(WeatherResponse.self, from: response.data)
                completion(weatherData)
            } catch {
                print("Decoding error: \(error.localizedDescription)")
                completion(nil)
            }
        case .failure(let error):
            print("Network error: \(error.localizedDescription)")
            completion(nil)
        }
    }
}

```

### `provider.request` 사용

- `provider.request(.getWeather(lat: longitude: lang:))`는 `Moya`의 `Provider`를 사용하여 `Router`에서 정의한 `getWeather` API를 호출합니다. 이때 `latitude`, `longitude`, `lang` 값을 파라미터로 전달하여 요청을 보냅니다.

### 결과 처리

- `result`를 받아서 `switch` 문으로 성공과 실패를 구분합니다.
    - **성공한 경우 (`.success`)**:
        - 응답 데이터(`response.data`)를 `WeatherResponse` 모델로 디코딩합니다.
        - 디코딩에 성공하면 `completion(weatherData)`를 호출하여 날씨 정보를 반환합니다.
        - 만약 디코딩 오류가 발생하면, 에러 메시지를 출력하고 `completion(nil)`을 호출합니다.
    - **실패한 경우 (`.failure`)**:
        - 네트워크 오류가 발생하면, 오류 메시지를 출력하고 `completion(nil)`을 호출합니다.

### 3. **WeatherResponse 모델**

주어진 `WeatherResponse`, `Coord`, `Weather` 모델은 서버에서 반환하는 날씨 정보를 담기 위한 구조체입니다.

- `WeatherResponse`: 날씨 응답 데이터를 담고 있으며, `coord`와 `weather` 배열을 포함하고 있습니다.
- `Coord`: 위도(`lat`)와 경도(`lon`) 정보를 담고 있습니다.
- `Weather`: 날씨 정보를 담고 있으며, `id`, `main`, `description`, `icon`을 포함합니다.

### 

```swift
//
//  WeatherModel.swift
//  Pinit
//
//  Created by 안세훈 on 3/14/25.
//

import Foundation

struct WeatherResponse : Codable {
    let coord: Coord
    let weather: [Weather]
}

// MARK: - Coord
struct Coord: Codable {
    let lon, lat: Double
}

// MARK: - Weather
struct Weather: Codable {
    let id: Int
    let main, description, icon: String
}

```

### 4. **전체 흐름**

1. `fetchCurrentWeather` 함수가 호출되면 `Moya`의 `provider.request`를 사용하여 날씨 API에 요청을 보냅니다.
2. 서버에서 응답이 오면, 성공적인 응답이라면 날씨 데이터를 `WeatherResponse`로 디코딩하고, 실패하면 오류 메시지를 출력합니다.
3. 최종적으로 `completion` 클로저를 통해 날씨 데이터를 반환하거나 실패 시 `nil`을 반환합니다.

### 결론

이 코드는 `Moya`를 사용하여 네트워크 요청을 보내고, 서버로부터 날씨 데이터를 받아오는 구조입니다. `Router`는 네트워크 요청의 세부 설정을 담당하고, `fetchCurrentWeather` 함수는 실제로 요청을 보내고 결과를 처리하는 역할을 합니다. `Moya`를 사용하면 네트워크 요청을 쉽게 설정하고, 응답을 간편하게 처리할 수 있습니다.