# APIドキュメント

#### JWTトークンの取得

最初にトークンを取得する必要がある

POST　/api/auth/jwt/create

Request body

```application/json
{
    "username": "hoge",
    "password": "hogehoge"
}
```

Resoponse 200 OK

```application/json
{
	"refresh": "hogehogehoge",
    "access": "hogehogehoge"
}
```



#### JWTトークンのリフレッシュ

POST	/api/auth/jwt/refresh

Request body

```application/json
{
 	"refresh": "hogehogehoge"   
}
```

Response 200 OK

```json
{
    "access": "hogehoge"
}
```



#### ここより以下のAPIにはJEW認証が必要なのでヘッダーに以下を追加

Request headers

Authorization : JWT "token"

#### 家計簿データ全取得

GET /api/kakeibo

Response 200 OK

```application/json
[
	{
		"id": 2,
		"date": "2019-01-01",
		"category": 2,
		"money": 2000,
		"memo": "夕飯"
	},
	{
		"id": 3,
		"date": "2019-01-13",
		"category": 2,
		"money": 700,
		"memo": "マクドナルド"
	}
]
```

#### 家計簿データ登録

POST api/kakeibo/

Request body

```json
{
	"date": "2019-04-01"
}
```

```application/json
{
	"date": "2019-05-01",
	"category": 2,
	"money": 2000,
	"memo": "夕飯"
}
```

Response 201 Created

```application/json
{
    "id": 12,
    "date": "2019-05-01",
    "category": 2,
    "money": 2000,
    "memo": "夕飯"
}
```

#### 家計簿詳細データ

GET api/kakeibo/{id}/

Response 200 OK

```json
{
    "id": 12,
    "date": "2019-05-01",
    "category": 2,
    "money": 2000,
    "memo": "夕飯"
}
```

Response 200 OK

#### 家計簿データ更新

PUT　api/kakeibo/{id}/

Request body

```json
{
	"date": "2019-05-01",
	"category": 2,
	"money": 3000,
	"memo": "朝食"
}
```

Response 200 OK

```json
{
    "date": "2019-05-01",
    "category": 2,
    "money": 3000,
    "memo": "朝食"
}
```

#### 家計簿データ一部更新

PATCH api/kakeibo/{id}/

Request body

```json
{
	"date": "2019-04-01"
}
```

Responce 200 OK

```json
{
    "id": 12,
    "date": "2019-04-01",
    "category": 2,
    "money": 3000,
    "memo": "朝食"
}
```

#### 家計簿データ消去

DELETE　api/kakeibo/{id}/

Responce 204 No Content

#### 全カテゴリの取得

GET　/api/category/

Response 200 OK

```json
[
	{
		"id": 2,
		"category_name": "食費",
		"user": 2
	},
	{
		"id": 3,
		"category_name": "雑費",
		"user": 2
	}
]
```

#### カテゴリ登録

POST /api/category/

Request body

```json
{
	"category_name": "雑費",
        "balance_label": 0,
	"user": 2
}
```

Response 201Created

```json
{
	"id": 3,
	"category_name": "雑費",
        "balance_label": 0,
	"user": 2
}
```

Response 400 Bad Request

```json
{
	"non_field_errors": [
		"すでに登録されています"
	]
}
```

#### カテゴリ詳細

GET /api/category/{id}

Response 200 OK

```json
{
	"id": 1,
	"category_name": "交通費",

	"user": 1
}
```

#### カテゴリ更新

POST /api/category/{id}

Request body

```json
{
	"category_name": "食費",
        "balance_label": 0,
	"user": 1
}
```

Response 200 OK

```json
{
	"id": 1,
	"category_name": "食費",
        "balance_label": 0,
	"user": 1
}
```

カテゴリ一部更新

PATCH /api/category/{id}/

Request body

```json
{
	"category_name": "交通費"
}
```

Response 200 OK

```json
{
    "id": 1,
    "category_name": "交通費",
    "balance_label": 0,
    "user": 1
}
```

#### カテゴリ削除

DELETE /api/category/{id}/

Responce 204 No Content

