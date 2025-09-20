# Response Для /user/profile - UserProfileDto (DTO)
| Атрибут  | Тип данных              | Обязательность |
|----------|-------------------------|----------------|
| id       | uuid                    | +              |
| email    | text(Currency enum)     | +              |
| accounts | List<ProfileAccountDto> | +              |

# ProfileAccountDto (DTO)
| Атрибут  | Тип данных    | Обязательность |
|----------|---------------|----------------|
| id       | uuid          | +              |
| title    | text          | +              |
| currency | text          | +              |
| amount   | bigdecimal    | +              |

