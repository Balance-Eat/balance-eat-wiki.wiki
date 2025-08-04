홈 화면에 필요한 데이터
<img width="275" height="236" alt="image" src="https://github.com/user-attachments/assets/4994bd4d-4b98-4499-acd7-e4ad08fa55aa" />

<img width="252" height="201" alt="image" src="https://github.com/user-attachments/assets/8670b4f0-f3cc-4d3b-b7d4-77083644db21" />

<img width="245" height="296" alt="image" src="https://github.com/user-attachments/assets/4e15460a-354e-40c2-9fba-fee56d5a026e" />

API 총 2개

1. 유저 정보 조회
(GET) /v1/users/me
[response]
### `USER` 테이블 필드 설명

| 필드명 | 타입 | 설명 |
| :--- | :--- | :--- |
| `data` | `object` | 응답 데이터 컨테이너 |
| `data.id` | `integer` | 사용자 고유 아이디 (Primary Key) |
| `data.uuid` | `string` | UUID 형식의 고유 식별자 |
| `data.name` | `string` | 사용자 이름 |
| `data.email` | `string` | 사용자 이메일 주소 |
| `data.gender` | `enum` | 사용자 성별 (MALE, FEMALE) |
| `data.age` | `integer` | 사용자 나이 |
| `data.weight` | `float` | 사용자 체중 (kg) |
| `data.height` | `float` | 사용자 신장 (cm) |
| `data.smi` | `float` | 골격근량 지수 |
| `data.fatPercentage` | `float` | 체지방률 (%) |
| `data.targetWeight` | `float` | 목표 체중 (kg) |
| `data.targetCalorie` | `integer` | 목표 칼로리 (kcal) |
| `data.targetSmi` | `float` | 목표 골격근량 지수 |
| `data.targetFatPercentage` | `float` | 목표 체지방률 (%) |
| `data.providerId` | `string` | 소셜 로그인 제공자 ID |
| `data.providerType` | `string` | 소셜 로그인 제공자 유형 (예: google, apple) |
| `data.createdAt` | `datetime` | 레코드 생성 일시 |
| `data.updatedAt` | `datetime` | 레코드 최종 수정 일시 |

Example)
```
{
    "data": {
        "id": 1,
        "uuid": "019872ec-7ce5-70c2-b08d-68352ab03334",
        "name": "홍길동",
        "email": "hong.gildong@example.com",
        "gender": "MALE",
        "age": 30,
        "weight": 75.5,
        "height": 178.0,
        "smi": 8.5,
        "fat_percentage": 20.1,
        "target_weight": 70.0,
        "target_calorie": 2500,
        "target_smi": 9.0,
        "target_fat_percentage": 15.0,
        "provider_type": "GOOGLE",
        "created_at": "2023-01-01T10:00:00",
        "updated_at": "2023-08-04T11:30:00"
    }
}
```

2. 오늘 식사 기록 조회
(GET) /v1/diets?date=yyyy-mm-dd
[response]

| 필드명 | 타입 | 설명 |
| :--- | :--- | :--- |
| `data` | `object` | 응답 데이터 컨테이너 |
| `data.dailyTotal` | `object` | 해당 날짜의 총 영양 정보 |
| `data.dailyTotal.totalCalorie` | `integer` | 총 칼로리 (kcal) |
| `data.dailyTotal.totalCarbohydrates` | `integer` | 총 탄수화물 (g) |
| `data.dailyTotal.totalProtein` | `integer` | 총 단백질 (g) |
| `data.dailyTotal.totalFat` | `integer` | 총 지방 (g) |
| `data.diets` | `array` | 식사 기록 목록 |
| `data.diets[].dietId` | `integer` | 식사 기록 고유 ID (`DIET` 테이블의 `id`) |
| `data.diets[].eatingAt` | `string` | 식사 시간 (ISO 8601) |
| `data.diets[].type` | `string` | 식사 유형 (아침, 점심, 저녁, 간식 등) |
| `data.diets[].items` | `array` | 해당 식사에 포함된 음식 목록 |
| `data.diets[].items[].foodId` | `integer` | 음식 고유 ID (`FOOD` 테이블의 `id`) |
| `data.diets[].items[].foodName` | `string` | 음식 이름 (`FOOD` 테이블의 `name`) |
| `data.diets[].items[].intake` | `integer` | 섭취량 (`DIET_ITEM` 테이블의 `intake`) |
| `data.diets[].items[].unit` | `string` | 섭취량 단위 (`FOOD` 테이블의 `unit`) |
| `data.diets[].items[].calories` | `integer` | 해당 섭취량의 칼로리 (계산된 값) |
| `data.diets[].items[].carbohydrates` | `integer` | 해당 섭취량의 탄수화물 (계산된 값) |
| `data.diets[].items[].protein` | `integer` | 해당 섭취량의 단백질 (계산된 값) |
| `data.diets[].items[].fat` | `integer` | 해당 섭취량의 지방 (계산된 값) |

Example)
```
{
  "code": 200,
  "message": "성공적으로 조회되었습니다.",
  "data": {
    "dailyTotal": {
      "totalCalorie": 145,
      "totalCarbohydrates": 4,
      "totalProtein": 25,
      "totalFat": 1
    },
    "diets": [
      {
        "dietId": 1,
        "eatingAt": "2025-08-04T20:15:00Z",
        "type": "저녁",
        "items": [
          {
            "foodId": 101,
            "foodName": "닭가슴살",
            "intake": 100,
            "unit": "g",
            "calories": 120,
            "carbohydrates": 0,
            "protein": 23,
            "fat": 1
          },
          {
            "foodId": 102,
            "foodName": "샐러드",
            "intake": 100,
            "unit": "g",
            "calories": 25,
            "carbohydrates": 3,
            "protein": 2,
            "fat": 0
          }
        ]
      }
    ]
  }
}
```

### 도메인
api.balance-eat.net