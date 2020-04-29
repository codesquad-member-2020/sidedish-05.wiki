> 변동 사항
* **category 정보(id, name, description)가 "data" 안에 있고 sidedish에 관한 데이터는 "data" 안의 "sidedish" []에 있음**
* **n_price, s_price, badge 중 값이 없는 항목은 데이터를 받지 않음**
* **로그인 버튼 URL 추가**

# 로그인 버튼 URL
* https://github.com/login/oauth/authorize?client_id=1b7982028f6ef8e3a91a&scope=user%20public_repo
* github 로그인 상태면 메인 화면으로 redirect
* github 로그아웃 상태면 github 로그인 화면으로 이동

# API URL 목록
* IPv4: 13.209.106.36
* base url: /banchan
---
## 밥찬들
* 카테고리 번호 (categoryId)
    * 든든한 반찬: 1
    * 국물 요리: 2
    * 밑반찬: 3

### Method & Path
* 카테고리 별 전체 목록: GET /categories/{categoryId}
* 개별 상품: GET /categories/{categoryId}/sidedishes/{sidedishId}
### Content type
* application/json

### Success Response
* Status code: 200
- **주의사항: n_price, badge 필드의 경우 데이터가 없을 시 아예 보내지 않음**
```json
{
    "statusCode": 200,
    "message" : "Success",
    "data":
    {
        "category_id": 1,
        "category_name": "든든한 반찬",
        "category_description": "언제 먹어도 든든한 반찬",
        "sidedish": [
            {
                "sidedish_id": "HBDEF",
                "title": "[미노리키친] 규동 250g",
                "description": "일본인의 소울푸드! 한국인도 좋아하는 소고기덮밥",
                "main_image": "http://public.codesquad.kr/jk/storeapp/data/2d3f99a9a35601f4e98837bc4d39b2c8.jpg",
                "alt": "[미노리키친] 규동 250g",
                "delivery_type": [
                    "새벽배송", "전국택배"
                ],
                "n_price": "6,500원",
                "s_price": "7,000원",
                "badge": [
                    "이벤트특가"
                ]
            },
            {
                "sidedish_id": "HDF73",
                "title": "[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
                "description": "편식하는 아이도 좋아하는 건강한 연근조림",
                "main_image": "http://public.codesquad.kr/jk/storeapp/data/7674311a02ba7c88675f3186ddaeef9e.jpg",
                "alt": "[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
                "delivery_type": [
                    "새벽배송",
                    "전국택배"
                ],
                "s_price": "5,500원",
            },
            {
                "sidedish_id": "HF778",
                "title": "[소중한식사] 골뱅이무침 195g",
                "description": "매콤새콤달콤, 반찬으로도 안주로도 좋은",
                "main_image": "http://public.codesquad.kr/jk/storeapp/data/cad8eee316cf7151e07638aa57b32a9d.jpg",
                "alt": "[소중한식사] 골뱅이무침 195g",
                "delivery_type": [
                    "새벽배송",
                    "전국택배"
                ],
                "n_price": "7,000원",
                "s_price": "6,300원",
                "badge": [
                    "이벤트특가"
                ]
            }
        ]
    }
}
```

* Status code: 200
```json
{
    "statusCode": 200,
    "message": "Success",
    "data": 
    {
        "category_id": 1,
        "category_name": "든든한 반찬",
        "category_description": "언제 먹어도 든든한 반찬",
        "sidedish": [
            {        
                "sidedish_id": "HBDEF",
                "title": "[미노리키친] 규동 250g",
                "description": "일본인의 소울푸드! 한국인도 좋아하는 소고기덮밥",
                "main_image": "http://public.codesquad.kr/jk/storeapp/data/2d3f99a9a35601f4e98837bc4d39b2c8.jpg",
                "alt": "[미노리키친] 규동 250g",
                "delivery_type": [
                    "새벽배송", "전국택배"
                ],
                "n_price": "6,500원",
                "s_price": "7,000원",
                "badge": [
                    "이벤트특가"
                ]
            } 
        ]
    }
}
```

### Fail Response
* status code: 404

```json
{
    "statusCode": 404,
    "message": "Not Found"
}
```
---

## 상세 페이지
### Method & Path
* 개별 상품: GET /detail/{sidedishId}
### Content type
* application/json

### Success Response
* Status code: 200
- **주의사항: n_price의 경우 api 요청 시 데이터가 없을 경우 아예 보내지 않음**

```json
{
    "statusCode": 200,
	"message" : "Success",
    "data": {
        "sidedish_id": "H9881",
        "title": "제목",
        "main_image": "https://cdn.bmf.kr/_data/product/H9881/910a01a81c49cb75414edb759237501f.jpg",
        "thumb_image": ["https://cdn.bmf.kr/_data/product/H9881/910a01a81c49cb75414edb759237501f.jpg", "https://cdn.bmf.kr/_data/product/H9881/fbf29077698ca16f8050e43476b47f38.jpg", "https://cdn.bmf.kr/_data/product/H9881/c96c6949efc3391148e9b280a2c5ed0b.jpg", "https://cdn.bmf.kr/_data/product/H9881/71411e15d2d961df496f87f08648b345.jpg", "https://cdn.bmf.kr/_data/product/H9881/437196dacf46b52b11d0bccbc4231558.jpg"],
        "description": "경상도 명물 요리 세 가지를 한 상에!",
        "point": "312원",
        "delivery_info": "서울 경기 새벽배송 / 전국택배 (제주 및 도서산간 불가) [화 · 수 · 목 · 금 · 토] 수령 가능한 상품입니다.",
        "delivery_fee": "2,500원 (40,000원 이상 구매 시 무료)",
        "n_price": "39,000원",
        "s_price": "31,200원",
        "detail_section": 
        [            
            "https://cdn.bmf.kr/_data/product/H9881/7fb1ddf1adeadc5410cecd79441f7b65.jpg", "https://cdn.bmf.kr/_data/product/H9881/b776c59544b516a184d1363c2c802789.jpg", "https://cdn.bmf.kr/_data/product/H9881/cc2b4a61db410096db0e3c497096d63f.jpg", "https://cdn.bmf.kr/_data/product/H9881/77970960c8efe0992f9746c37062e1e4.jpg", "https://cdn.bmf.kr/_data/product/H9881/aa56cec7d2fe4dde0b124c17a06ffda6.jpg", "https://cdn.bmf.kr/_data/product/H9881/c9fbe313767400ce21ea83bb2b9d8e96.jpg", "https://cdn.bmf.kr/_data/product/H9881/320939f0d0fbe8e4846e20111f1aa4ce.jpg", "https://cdn.bmf.kr/_data/product/H9881/5778ae933121c5d131889ecbf5e2874c.jpg", "https://cdn.bmf.kr/_data/product/H9881/785291ed7fe3f2a8c7e06f443dea7553.jpg", "https://cdn.bmf.kr/_data/product/H9881/92ef47f6efdd0286f6af7f712c3c838d.jpg", "https://cdn.bmf.kr/_data/product/H9881/c0319354245ee2963ccb97d60943e8ff.jpg", "https://cdn.bmf.kr/_data/product/H9881/07b1864a06f3b0b26af9a7148ac70cfb.jpg", "https://cdn.bmf.kr/_data/product/H9881/ba2aba220a55924a00c668dd13c4cee1.jpg"
        ]
    }
}
```

### Fail Response
* status code: 404
```json
{
    "statusCode": 404,
    "message": "Not Found"
}
```