# OECU バス時刻表WebAPI / v2
* WebAPI ベースURL: http://bus.oden.oecu.jp/api/2

## 路線API - /routes

### 路線リストの取得 - GET /routes
路線情報のリストを取得できます。

#### リクエスト URL
    http://bus.oden.oecu.jp/api/2/routes

#### リクエスト クエリ
* id:　路線ID (任意) - 取得する路線情報を指定した路線IDのみに限定します。

#### レスポンス サンプル

```json
{
    "Route": [
        {
            "id": 1,
            "routePrefix": "スクールバス",
            "routeName": "四條畷行き",
            "management": "大阪電気通信大学",
            "departureLocation": "寝屋川キャンパス",
            "arrivalLocation": "四條畷キャンパス",
            "departureLocationLat": null,
            "departureLocationLng": null,
            "arrivalLocationLat": null,
            "arrivalLocationLng": null
        },
        {
            "id": 2,
            "routePrefix": "スクールバス",
            "routeName": "寝屋川行き",
            "management": "大阪電気通信大学",
            "departureLocation": "四條畷キャンパス",
            "arrivalLocation": "寝屋川キャンパス",
            "departureLocationLat": null,
            "departureLocationLng": null,
            "arrivalLocationLat": null,
            "arrivalLocationLng": null
        }
    ],
    "status": {
        "message": "Success: OK",
        "code": 200
    }
}
```