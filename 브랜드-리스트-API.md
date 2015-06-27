### 브랜드 리스트 

* url 

http://www.paintinfo.co.kr/ishop/infoEtc/renew/server/list/brand.php

* request
```javascript
$.ajax({
   keyword: "브랜드",
   page_number: 1,
   list_number: 10,
   type: "new_brand" | "new_arrival" | "hot_click"
});
```

* response

기본 구성 데이터는 브랜드 정보와 브랜드 아이템정보로 구성된다.<br>
응답값의 형태가 **기획전이 있을때와 없을때**로 달라진다.
```javascript
{
  "msg": "ok",
  "response": {
    "list": [
      {
        "compony_id": "ccbrand",
        "shopname": "씨씨브랜드",
        "comname": "골든하비스트 코퍼레이션",
        "comitems": "가구,소파,인테리어소품",
        "brandlogo": "loge(150-100).jpg",
        "agree_date": "2014-05-02 17:53:24",
        "item_list": {
          "itemCount": "120",
          "pjInfo": "오렌지 마멀레이드를 닮은 소파베드" // 기획전이 있을때
        }
      },
      {
        "compony_id": "oliveland",
        "shopname": "하하홈",
        "comname": "올리브랜드",
        "comitems": "인테리어가구,소품",
        "brandlogo": "hahahome.jpg",
        "agree_date": "2011-11-17 13:02:08",
        "item_list": {
          "itemCount": "176",
          "pjInfo": null // 기획전이 없을때
        }
      }
    ],
    "total": 2
  }
}
```

### 브랜드 검색 결과 없을경우
* request
```javascript
$.ajax({
   keyword: "오스트랄로피테쿠스",
   page_number: 1,
   list_number: 10,
   type: "new_brand" | "new_arrival" | "hot_click"
});
```

* resopnse
```javascript
{
  "msg": "ok",
  "response": {
    "list": null,
    "total": 0
  }
}
```