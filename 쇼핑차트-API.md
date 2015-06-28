### URL

http://www.paintinfo.co.kr/ishop/infoEtc/renew/server/list/chart.php

### 각 메뉴(NEW/BEST/SALE/FREE)요청 및 결과 값

* request
```javascript
$.ajax({
    SubID: "A1313", //생략시 전체
    type: "new / best / sale / free", //중에서 택1
});
```
* response 
```javascript
{
  "msg": "ok",
  "response": {
    "list": [
      {
        "id": "173258",
        "sub_id_key": "A1313B1325C1345D4067",
        "company_id": "lineQ120",
        "milage_price": "0.00",
        "discount_milige": "1.00",
        "corner_case": "IL",
        "name": "페인트펜 메탈릭 리핑 펜",
        "item_price": "9000.00",
        "grade_sale_check": "",
        "product": "리폼코리아",
        "brand": "LINEQ",
        "s_img": "Shop\\/Mimimg\\/140_li\\/item\\/lineq20150626-5_thum_32779.jpg",
        "m_img": "Shop\\/Mimimg\\/140_li\\/item\\/lineq20150626-5_thum_37852.jpg",
        "b_img": "Shop\\/Mimimg\\/140_li\\/item\\/lineq20150626-5_thum_86685.jpg",
        "newimage_check": "Y",
        "hitimage_check": "N",
        "saleimage_check": "N",
        "formimage_check": "N",
        "price": "9000.00",
        "delivery_free_check": "N",
        "delivery_free_hold": "N",
        "newimg_edate": "2015-07-26",
        "sale_price": "0.00",
        "giftimage_check": "N",
        "percent_check": "N",
        "discount_check": "N",
        "discount_percent": "10",
        "discount_start": "2012092800",
        "discount_end": "2012103124",
        "sell_num": "12",
        "stock": "16777215",
        "shop_name": "LINEQ",
        "status_price1": "100000.00"
      }
    ]
  }
}
```