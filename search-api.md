### 제품 이름 검색

* request(문자형식)
```javascript
$.ajax({
...
keyword: '유럽',
line_number: 10, // 한번에 뿌려지는 아이템 갯수
page_number: 10 // 페이지 번호
});
```
* response
```json
{
    "msg": "ok",
    "response": {
        "total": "74518",
        "list": [
            {
                "id": "133016",
                "company_id": "admin",
                "sell_num": "1072",
                "sub_id_key": "A1764B1767C1788",
                "milage_price": "1.00",
                "discount_milige": "0.00",
                "corner_case": "IL",
                "name": "DAC-고급경첩_엔틱",
                "item_price": "800.00",
                "grade_sale_check": "",
                "product": "페인트인포",
                "s_img": "Shop/Itemimages/100_1380272748523.jpg",
                "m_img": "Shop/Itemimages/200_1380272748707.jpg",
                "b_img": "Shop/Itemimages/400_1380272738600.jpg",
                "newimage_check": "Y",
                "hitimage_check": "N",
                "saleimage_check": "N",
                "formimage_check": "N",
                "price": "800.00",
                "delivery_free_check": "N",
                "newimg_edate": "2013-07-31",
                "sale_price": "0.00",
                "giftimage_check": "N",
                "percent_check": "N",
                "discount_check": "N",
                "discount_percent": "0",
                "discount_start": "2010032618",
                "discount_end": "2010032618",
                "cpid": "admin",
                "stock": "16777215",
                "mcid": "320",
                "shop_name": "페인트인포",
                "relevance": "1"
            },
            {
                "id": "136019",
                "company_id": "adminCutitem",
                "sell_num": "667",
                "sub_id_key": "A1355B1357C2565",
                "milage_price": "1.00",
                "discount_milige": "0.00",
                "corner_case": "IL",
                "name": "원목문짝만들기 완제품 - 프로방스풍 문짝(18T)",
                "item_price": "450.00",
                "grade_sale_check": "",
                "product": "페인트인포",
                "s_img": "Shop/Mimimg/390_ad/item/185_pro.jpg",
                "m_img": "Shop/Mimimg/390_ad/item/185_pro_1389328161252.jpg",
                "b_img": "Shop/Itemimages/20130912151349947_thum_350.jpg",
                "newimage_check": "Y",
                "hitimage_check": "Y",
                "saleimage_check": "N",
                "formimage_check": "N",
                "price": "450.00",
                "delivery_free_check": "N",
                "newimg_edate": "2013-10-12",
                "sale_price": "0.00",
                "giftimage_check": "N",
                "percent_check": "N",
                "discount_check": "N",
                "discount_percent": "0",
                "discount_start": "2004022313",
                "discount_end": "2004022313",
                "cpid": "adminCutitem",
                "stock": "16777215",
                "mcid": "390",
                "shop_name": "페인트인포컷팅",
                "relevance": "1"
            }
...중략...
        ]
    }
}
```

### 제품 번호 검색
* request(숫자형식) -> 제품번호 결과페이지 출력해야함
```javascript
$.ajax({
...
keyword: '유럽',
line_number: 10, // 한번에 뿌려지는 아이템 갯수
page_number: 10 // 페이지 번호
});
```

```json 
{
    "msg": "ok",
    "response": {
        "total": null,
        "list": [
            {
                "id": "1115",
                "company_id": "admin",
                "sell_num": "6",
                "sub_id_key": "A1764B4034C4035D4044",
                "milage_price": "1.00",
                "discount_milige": "0.00",
                "corner_case": "IL",
                "name": "ENT-518",
                "item_price": "2000.00",
                "grade_sale_check": "",
                "product": "페인트인포",
                "s_img": "Shop/Itemimages/100_1386312598453.jpg",
                "m_img": "Shop/Itemimages/200_1386312598200.jpg",
                "b_img": "Shop/Itemimages/400_1386312598807.jpg",
                "newimage_check": "N",
                "hitimage_check": "N",
                "saleimage_check": "N",
                "sale_price": "0.00",
                "giftimage_check": "N",
                "formimage_check": "N",
                "price": "2000.00",
                "delivery_free_check": "N",
                "delivery_free_hold": "N",
                "newimg_edate": null,
                "percent_check": "N",
                "discount_check": "N",
                "discount_percent": "0",
                "discount_start": "2004100415",
                "discount_end": "2004100415",
                "cpid": "admin",
                "stock": "1",
                "mcid": "320",
                "shop_name": "페인트인포",
                "status_price1": "50000.00"
            }
...중략....
        ]
    }
}
```

### 제품 검색 - 브랜드, 카테고리 선택
* request
```javascript
$.ajax({
...
keyword: '유럽',
line_number: 10, // 한번에 뿌려지는 아이템 갯수
page_number: 10 // 페이지 번호,
SubID: 'A1313', // 카테고리 선택시
brand: 'create' // 브랜드 선택시 
});
```
* response
```json
{
    "msg": "ok",
    "response": {
        "total": "5",
        "list": [
            {
                "id": "141046",
                "company_id": "admin",
                "sell_num": "76",
                "sub_id_key": "A1313B1325C1343",
                "milage_price": "1.00",
                "discount_milige": "0.00",
                "corner_case": "IL",
                "name": "스텐실본 북유럽심볼1",
                "item_price": "4200.00",
                "grade_sale_check": "",
                "product": "페인트인포",
                "s_img": "Shop/Itemimages/100_1387512720650.jpg",
                "m_img": "Shop/Itemimages/200_1387512720677.jpg",
                "b_img": "Shop/Itemimages/400_1387512720198.jpg",
                "newimage_check": "N",
                "hitimage_check": "Y",
                "saleimage_check": "N",
                "formimage_check": "N",
                "price": "4200.00",
                "delivery_free_check": "N",
                "newimg_edate": "0000-00-00",
                "sale_price": "0.00",
                "giftimage_check": "N",
                "percent_check": "N",
                "discount_check": "N",
                "discount_percent": "0",
                "discount_start": "2004031618",
                "discount_end": "2004031618",
                "cpid": "admin",
                "stock": "16777215",
                "mcid": "320",
                "shop_name": "페인트인포",
                "relevance": "1"
            },
            {
                "id": "141047",
                "company_id": "admin",
                "sell_num": "41",
                "sub_id_key": "A1313B1325C1343",
                "milage_price": "1.00",
                "discount_milige": "0.00",
                "corner_case": "IL",
                "name": "스텐실본 북유럽심볼2",
                "item_price": "4200.00",
                "grade_sale_check": "",
                "product": "페인트인포",
                "s_img": "Shop/Itemimages/100_1387512793281.jpg",
                "m_img": "Shop/Itemimages/200_1387512793594.jpg",
                "b_img": "Shop/Itemimages/400_1387512793177.jpg",
                "newimage_check": "Y",
                "hitimage_check": "N",
                "saleimage_check": "N",
                "formimage_check": "N",
                "price": "4200.00",
                "delivery_free_check": "N",
                "newimg_edate": "2014-02-23",
                "sale_price": "0.00",
                "giftimage_check": "N",
                "percent_check": "N",
                "discount_check": "N",
                "discount_percent": "0",
                "discount_start": "2004031618",
                "discount_end": "2004031618",
                "cpid": "admin",
                "stock": "16777215",
                "mcid": "320",
                "shop_name": "페인트인포",
                "relevance": "1"
            }
......중략......
        ]
    }
}
```