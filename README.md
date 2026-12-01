html
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>地圖與路線導航</title>
  <style>
    body, html {
      margin: 0;
      padding: 0;
      height: 100%;
    }
    #map {
      width: 100%;
      height: 100vh;
    }
    /* 隱藏左下角與右下角文字及控制項（請注意官方服務條款限制） */
    .gm-style-cc,
    a[href^="https://google.com"] {
      display: none !important;
    }
  </style>
</head>
<body>
  <div id="map"></div>

  <script>
    function initMap() {
      const directionsService = new google.maps.DirectionsService();
      const directionsRenderer = new google.maps.DirectionsRenderer({
        suppressMarkers: false, // 顯示起終點標記
        polylineOptions: {
          strokeColor: "#1a73e8", // 路線顏色
          strokeWeight: 6         // 路線粗細
        }
      });

      const map = new google.maps.Map(document.getElementById("map"), {
        center: { lat: 24.565, lng: 120.820 },
        zoom: 14,
        disableDefaultUI: true, // 關閉所有預設按鈕（縮放、街景、地圖類型等）
        styles: [
          {
            featureType: "poi", // 隱藏地圖上的預設商店/地標名稱，讓畫面更乾淨
            elementType: "labels",
            stylers: [{ visibility: "off" }]
          }
        ]
      });

      directionsRenderer.setMap(map);

      // 規劃並畫出路線
      calculateAndDisplayRoute(directionsService, directionsRenderer);
    }

    function calculateAndDisplayRoute(directionsService, directionsRenderer) {
      directionsService.route(
        {
          origin: "苗栗火車站",       // 起點（可改為經緯度物件 {lat: ..., lng: ...}）
          destination: "苗栗縣政府",  // 終點
          travelMode: google.maps.TravelMode.DRIVING // DRIVING(開車), WALKING(步行), BICYCLING(單車), TRANSIT(大眾運輸)
        },
        (response, status) => {
          if (status === "OK") {
            directionsRenderer.setDirections(response);
          } else {
            alert("路線規劃失敗：" + status);
          }
        }
      );
    }
  </script>

  <!-- 請替換為你的 API KEY，並確保在 Google Cloud Console 已啟用「Maps JavaScript API」與「Directions API」 -->
  <script
    src="https://googleapis.com"
    async
    defer
  ></script>
</body>
</html>
