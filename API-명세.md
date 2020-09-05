# Store

**GET** `/store/:category_id?offset=&limit=`

> category에 해당하는 store 정보를 불러옵니다.
> `offset` 부터 `limit` 개 상점의 정보를 불러옵니다.

**GET**`/store/:category_id/:store_id`

> `store_id`에 해당하는 가게 정보를 불러옵니다. 

# Cart

**GET** `/cart/:card_id`

> 장바구니의 정보(담긴 상품, 수량, 가격)를 가져옵니다.

**POST** `/cart/:cart_id`

> 장바구니에 상품을 담습니다.

```json
{
  "product_id": 123,
  "quantity": 2
}
```

**PUT** `/cart/:cart_id/:product_id`

> 장바구니에 담긴 상품의 수량을 수정합니다.

```json
{
  "quantity": 1
}
```

**DELETE** `/cart/:cart_id/:product_id`

> 장바구니에 담긴 상품을 삭제합니다.


# Order

**GET** `/order`

> 유저의 주문내역을 모두 가져옵니다.

**POST** `/order`

> 장바구니에 담긴 상품을 결제하고 주문합니다.

```json
{
  "cart_id": 3
}
```

