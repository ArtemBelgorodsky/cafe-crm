# JSON-массивы для Mokky

Ниже приведены готовые массивы данных для коллекций на mokky.dev. Название каждого раздела совпадает с названием коллекции, которую нужно создать в Mokky.

## categories

```json
[
  {
    "id": 1,
    "name": "Кофе",
    "sortOrder": 10,
    "color": "#3f8f5b"
  },
  {
    "id": 2,
    "name": "Завтраки",
    "sortOrder": 20,
    "color": "#e7a456"
  },
  {
    "id": 3,
    "name": "Горячие блюда",
    "sortOrder": 30,
    "color": "#c96d32"
  },
  {
    "id": 4,
    "name": "Десерты",
    "sortOrder": 40,
    "color": "#d786a6"
  },
  {
    "id": 5,
    "name": "Напитки",
    "sortOrder": 50,
    "color": "#367da8"
  }
]
```

## menu_items

```json
[
  {
    "id": 1,
    "name": "Капучино",
    "categoryId": 1,
    "price": 190,
    "cookNorm": 4,
    "active": true,
    "description": "Классический кофейный напиток с молочной пеной",
    "imageUrl": ""
  },
  {
    "id": 2,
    "name": "Раф ванильный",
    "categoryId": 1,
    "price": 260,
    "cookNorm": 5,
    "active": true,
    "description": "Кофейный напиток со сливками и ванильным сиропом",
    "imageUrl": ""
  },
  {
    "id": 3,
    "name": "Омлет с сыром",
    "categoryId": 2,
    "price": 330,
    "cookNorm": 9,
    "active": true,
    "description": "Омлет из трех яиц с сыром и зеленью",
    "imageUrl": ""
  },
  {
    "id": 4,
    "name": "Сэндвич с курицей",
    "categoryId": 2,
    "price": 360,
    "cookNorm": 7,
    "active": true,
    "description": "Сэндвич с куриным филе, овощами и фирменным соусом",
    "imageUrl": ""
  },
  {
    "id": 5,
    "name": "Паста с томатами",
    "categoryId": 3,
    "price": 520,
    "cookNorm": 15,
    "active": true,
    "description": "Паста с томатным соусом, базиликом и сыром",
    "imageUrl": ""
  },
  {
    "id": 6,
    "name": "Крем-суп грибной",
    "categoryId": 3,
    "price": 410,
    "cookNorm": 12,
    "active": true,
    "description": "Нежный крем-суп из шампиньонов со сливками",
    "imageUrl": ""
  },
  {
    "id": 7,
    "name": "Чизкейк",
    "categoryId": 4,
    "price": 280,
    "cookNorm": 3,
    "active": true,
    "description": "Классический чизкейк с ягодным соусом",
    "imageUrl": ""
  },
  {
    "id": 8,
    "name": "Лимонад облепиха",
    "categoryId": 5,
    "price": 230,
    "cookNorm": 4,
    "active": true,
    "description": "Домашний лимонад с облепихой и мятой",
    "imageUrl": ""
  }
]
```

## branches

```json
[
  {
    "id": 1,
    "name": "Кафе на Центральной",
    "address": "ул. Центральная, 12",
    "plan": 90000,
    "isActive": true,
    "phone": "+7 900 100-10-10",
    "openingHours": "08:00-22:00"
  },
  {
    "id": 2,
    "name": "Кафе у Парка",
    "address": "пр. Зеленый, 8",
    "plan": 76000,
    "isActive": true,
    "phone": "+7 900 200-20-20",
    "openingHours": "09:00-23:00"
  },
  {
    "id": 3,
    "name": "Кафе на Вокзале",
    "address": "пл. Вокзальная, 2",
    "plan": 68000,
    "isActive": true,
    "phone": "+7 900 300-30-30",
    "openingHours": "07:00-22:00"
  }
]
```

## users

```json
[
  {
    "id": 1,
    "name": "Анна Соколова",
    "login": "anna",
    "role": "cashier",
    "branchId": 1,
    "isActive": true
  },
  {
    "id": 2,
    "name": "Илья Котов",
    "login": "ilya",
    "role": "cook",
    "branchId": 1,
    "isActive": true
  },
  {
    "id": 3,
    "name": "Мария Лебедева",
    "login": "maria",
    "role": "manager",
    "branchId": 2,
    "isActive": true
  },
  {
    "id": 4,
    "name": "Павел Орлов",
    "login": "pavel",
    "role": "admin",
    "branchId": 3,
    "isActive": true
  }
]
```

## orders

```json
[
  {
    "id": 1201,
    "branchId": 1,
    "cashierId": 1,
    "customerName": "Гость 18",
    "status": "completed",
    "channel": "Зал",
    "discount": 5,
    "total": 627,
    "createdAt": "2026-08-23T06:54:00.000Z",
    "updatedAt": "2026-08-23T07:17:00.000Z"
  },
  {
    "id": 1202,
    "branchId": 2,
    "cashierId": 3,
    "customerName": "Елена",
    "status": "ready",
    "channel": "Самовывоз",
    "discount": 0,
    "total": 980,
    "createdAt": "2026-08-23T08:09:00.000Z",
    "updatedAt": "2026-08-23T08:24:00.000Z"
  },
  {
    "id": 1203,
    "branchId": 1,
    "cashierId": 1,
    "customerName": "Стол 4",
    "status": "cooking",
    "channel": "Зал",
    "discount": 10,
    "total": 531,
    "createdAt": "2026-08-23T08:16:00.000Z",
    "updatedAt": "2026-08-23T08:22:00.000Z"
  },
  {
    "id": 1204,
    "branchId": 3,
    "cashierId": 1,
    "customerName": "Дмитрий",
    "status": "new",
    "channel": "Доставка",
    "discount": 0,
    "total": 820,
    "createdAt": "2026-08-23T08:27:00.000Z",
    "updatedAt": "2026-08-23T08:27:00.000Z"
  }
]
```

## order_items

```json
[
  {
    "id": 1,
    "orderId": 1201,
    "menuItemId": 1,
    "quantity": 2,
    "unitPrice": 190,
    "cookNorm": 4
  },
  {
    "id": 2,
    "orderId": 1201,
    "menuItemId": 7,
    "quantity": 1,
    "unitPrice": 280,
    "cookNorm": 3
  },
  {
    "id": 3,
    "orderId": 1202,
    "menuItemId": 5,
    "quantity": 1,
    "unitPrice": 520,
    "cookNorm": 15
  },
  {
    "id": 4,
    "orderId": 1202,
    "menuItemId": 8,
    "quantity": 2,
    "unitPrice": 230,
    "cookNorm": 4
  },
  {
    "id": 5,
    "orderId": 1203,
    "menuItemId": 3,
    "quantity": 1,
    "unitPrice": 330,
    "cookNorm": 9
  },
  {
    "id": 6,
    "orderId": 1203,
    "menuItemId": 2,
    "quantity": 1,
    "unitPrice": 260,
    "cookNorm": 5
  },
  {
    "id": 7,
    "orderId": 1204,
    "menuItemId": 6,
    "quantity": 2,
    "unitPrice": 410,
    "cookNorm": 12
  }
]
```

## shifts

```json
[
  {
    "id": 1,
    "userId": 1,
    "branchId": 1,
    "openedAt": "2026-08-23T06:00:00.000Z",
    "closedAt": null,
    "status": "open",
    "revenue": 627,
    "ordersCount": 1
  },
  {
    "id": 2,
    "userId": 1,
    "branchId": 1,
    "openedAt": "2026-08-22T08:00:00.000Z",
    "closedAt": "2026-08-22T20:00:00.000Z",
    "status": "closed",
    "revenue": 14500,
    "ordersCount": 42
  },
  {
    "id": 3,
    "userId": 3,
    "branchId": 2,
    "openedAt": "2026-08-23T07:30:00.000Z",
    "closedAt": null,
    "status": "open",
    "revenue": 0,
    "ordersCount": 0
  },
  {
    "id": 4,
    "userId": 3,
    "branchId": 2,
    "openedAt": "2026-08-21T09:00:00.000Z",
    "closedAt": "2026-08-21T21:00:00.000Z",
    "status": "closed",
    "revenue": 9800,
    "ordersCount": 28
  }
]
```

## promotions

```json
[
  {
    "id": 1,
    "name": "Скидка постоянного клиента",
    "type": "percent",
    "value": 10,
    "startsAt": "2026-08-01T00:00:00.000Z",
    "endsAt": "2026-08-31T23:59:59.000Z",
    "active": true
  },
  {
    "id": 2,
    "name": "Завтрак выгоднее",
    "type": "fixed",
    "value": 100,
    "startsAt": "2026-08-01T00:00:00.000Z",
    "endsAt": "2026-09-30T23:59:59.000Z",
    "active": true
  },
  {
    "id": 3,
    "name": "Пятая чашка кофе",
    "type": "loyalty",
    "value": 1,
    "startsAt": "2026-01-01T00:00:00.000Z",
    "endsAt": "2026-12-31T23:59:59.000Z",
    "active": true
  }
]
```

## feedback

```json
[
  {
    "id": 1,
    "orderId": 1201,
    "rating": 5,
    "comment": "Быстро приготовили заказ",
    "createdAt": "2026-08-23T07:20:00.000Z"
  },
  {
    "id": 2,
    "orderId": 1202,
    "rating": 4,
    "comment": "Удобный самовывоз, хотелось бы больше соуса",
    "createdAt": "2026-08-23T08:29:00.000Z"
  },
  {
    "id": 3,
    "orderId": 1203,
    "rating": 5,
    "comment": "Приятный сервис и горячий завтрак",
    "createdAt": "2026-08-23T08:31:00.000Z"
  }
]
```

## Связи коллекций

- `menu_items.categoryId` -> `categories.id`
- `orders.branchId` -> `branches.id`
- `orders.cashierId` -> `users.id`
- `order_items.orderId` -> `orders.id`
- `order_items.menuItemId` -> `menu_items.id`
- `users.branchId` -> `branches.id`
- `feedback.orderId` -> `orders.id`
