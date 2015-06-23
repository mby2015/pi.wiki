* url : http://www.paintinfo.co.kr/ishop/infoEtc/renew/server/list/hot.php
* request
   * POST
```javascript
$.ajax(url, {
   SubID: 'A1319' // Category Code 생략시 전체
})
```
* response
```json
// new
{
    "msg": "ok",
    "response": {
        "list": [
            {
                "id": "169408",
                "sub_id_key": "A1313B1322C1671",
                "item_price": "44500.00",
                "m_img": "Shop/Mimimg/406_ho/item/_title_thum_80461.jpg",
                "name": "자연N 이지플로어(4L) 바닥용/내·외부",
                "price": "44,500"
            },
            {
                "id": "152180",
                "sub_id_key": "A1313B1322C1671",
                "item_price": "35000.00",
                "m_img": "Shop/Itemimages/f3.jpg",
                "name": "시멘트 데코(바닥용)",
                "price": "35,000"
            },
            {
                "id": "110155",
                "sub_id_key": "A1313B1322C1671",
                "item_price": "88000.00",
                "m_img": "Shop/Mimimg/360_co/item/110155-1_thum_7.jpg",
                "name": "[미국NO.1셔윈윌리엄스] Porch & Floor_바닥전용_저광(4L)",
                "price": "88,000"
            }
        ]
    }
}
// best
{
    "msg": "ok",
    "response": {
        "list": [
            {
                "name": "시멘트 데코(바닥용)",
                "m_img": "Shop/Itemimages/f3.jpg",
                "id": "152180",
                "sub_id_key": "A1313B1322C1671",
                "item_price": "35000.00",
                "clicknum": "308",
                "price": "35,000"
            },
            {
                "name": "[미국NO.1셔윈윌리엄스] Porch & Floor_바닥전용_저광(4L)",
                "m_img": "Shop/Mimimg/360_co/item/110155-1_thum_7.jpg",
                "id": "110155",
                "sub_id_key": "A1313B1322C1671",
                "item_price": "88000.00",
                "clicknum": "225",
                "price": "88,000"
            },
            {
                "name": "에폭시바닥보호제 10평Set",
                "m_img": "Shop/Itemimages/1104_2.jpg",
                "id": "1104",
                "sub_id_key": "A1313B1322C1671",
                "item_price": "199900.00",
                "clicknum": "192",
                "price": "199,900"
            }
        ]
    }
}
```