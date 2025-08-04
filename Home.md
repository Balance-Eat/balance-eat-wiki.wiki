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
| `id` | `integer` | 사용자 고유 아이디 (Primary Key) |
| `uuid` | `string` | UUID 형식의 고유 식별자 |
| `name` | `string` | 사용자 이름 |
| `email` | `string` | 사용자 이메일 주소 |
| `gender` | `enum` | 사용자 성별 (MALE, FEMALE) |
| `age` | `integer` | 사용자 나이 |
| `weight` | `float` | 사용자 체중 (kg) |
| `height` | `float` | 사용자 신장 (cm) |
| `smi` | `float` | 골격근량 지수 |
| `fat_percentage` | `float` | 체지방률 (%) |
| `target_weight` | `float` | 목표 체중 (kg) |
| `target_calorie` | `integer` | 목표 칼로리 (kcal) |
| `target_smi` | `float` | 목표 골격근량 지수 |
| `target_fat_percentage` | `float` | 목표 체지방률 (%) |
| `provider_id` | `string` | 소셜 로그인 제공자 ID |
| `provider_type` | `string` | 소셜 로그인 제공자 유형 (예: google, apple) |
| `created_at` | `datetime` | 레코드 생성 일시 |
| `updated_at` | `datetime` | 레코드 최종 수정 일시 |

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
- 적어두기 (todo)

도메인
api.balance-eat.net