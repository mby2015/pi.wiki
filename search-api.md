### URL
http://www.paintinfo.co.kr/ishop/infoEtc/renew/server/search/search.php


### 정렬타입 추가
```
$.ajax({
...
keyword: '오스트랄로피테쿠스',
line_number: 10, // 한번에 뿌려지는 아이템 갯수
page_number: 10, // 페이지 번호
sort_type: 'best | new_arrival | hot | high_price | low_price | sale | newest '//중 택1
});

```
### 검색결과 없을때
```javascript
$.ajax({
...
keyword: '오스트랄로피테쿠스',
line_number: 10, // 한번에 뿌려지는 아이템 갯수
page_number: 10 // 페이지 번호
});
```

```json
{
    "msg": "ok",
    "response": {
        "total": "0",
        "list": [],
        "cate_list": [],
        "brand_list": []
    }
}
```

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
        "total": "2300",
        "list": [
            {
                "id": "171027",
                "company_id": "nordicwinter",
                "sell_num": "1",
                "sub_id_key": "A1316B1905C3947D3969",
                "milage_price": "1.00",
                "discount_milige": "1.00",
                "corner_case": "IL",
                "name": "디아 북유럽패브릭수건 2종",
                "item_price": "12900.00",
                "grade_sale_check": "",
                "product": "은후네집",
                "s_img": "Shop/Mimimg/451_no/item/nordicwinter20150527-27_thum_74163.jpg",
                "m_img": "Shop/Mimimg/451_no/item/nordicwinter20150527-27_thum_30089.jpg",
                "b_img": "Shop/Mimimg/451_no/item/nordicwinter20150527-27_thum_62001.jpg",
                "newimage_check": "Y",
                "hitimage_check": "",
                "saleimage_check": "",
                "formimage_check": "N",
                "price": "12900.00",
                "delivery_free_check": "N",
                "newimg_edate": "2015-06-27",
                "sale_price": "0.00",
                "giftimage_check": "N",
                "percent_check": "Y",
                "discount_check": "Y",
                "discount_percent": "35",
                "discount_start": "2015062000",
                "discount_end": "2015072024",
                "cpid": "nordicwinter",
                "stock": "16777215",
                "mcid": "451",
                "shop_name": "북유럽의겨울",
                "relevance": "1"
            },
             ......중략.......
        ],
        "cate_list": [
            {
                "sub_id_key": "A1315B1414C2478",
                "cnt": "3",
                "cname": "뮤럴벽지"
            },
            {
                "sub_id_key": "A1314B1579C3894D3907",
                "cnt": "26",
                "cname": "시트지/필름지"
            },
            {
                "sub_id_key": "A1314B1584C2105",
                "cnt": "6",
                "cname": "리폼스티커"
            }
            .....중략......
        ],
        "brand_list": [
            {
                "id": "create",
                "cnt": "2",
                "name": "Create50"
            },
            {
                "id": "admin",
                "cnt": "94",
                "name": "페인트인포"
            },
            {
                "id": "bisco00",
                "cnt": "2",
                "name": "비스코"
            }
            ..... 중략 .........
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
            ....중략....
        ],
        "cate_list": [
            {
                "sub_id_key": "A1316B1470C1472",
                "cnt": "1",
                "cname": "패브릭원단"
            },
            {
                "sub_id_key": "A1316B1905C3947D3950",
                "cnt": "2",
                "cname": "홈패션"
            }
        ],
        "brand_list": [
            {
                "id": "admin",
                "cnt": "1",
                "name": "페인트인포"
            },
            {
                "id": "haveon",
                "cnt": "2",
                "name": "이즈워즈"
            }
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
page_number: 1 // 페이지 번호,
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
            }
            ......중략.......
        ],
        "cate_list": [
            {
                "sub_id_key": "A1315B1414C2478",
                "cnt": "3",
                "cname": "뮤럴벽지"
            }
            ...... 중략 .....
        ],
        "brand_list": [
            {
                "id": "create",
                "cnt": "2",
                "name": "Create50"
            }
            .....중략....
        ]
    }
}
```