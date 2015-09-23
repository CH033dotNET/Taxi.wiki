<!doctype html>
<html>
<head>
<meta charset="utf-8">
<style >
      body {
        margin: 0;
        padding: 10px 20px 20px;
        font-family: Arial;
        font-size: 16px;
      }
      #map-container {
        padding: 6px;
        border-width: 1px;
        border-style: solid;
        border-color: #ccc #ccc #999 #ccc;
        -webkit-box-shadow: rgba(64, 64, 64, 0.5) 0 2px 5px;
        -moz-box-shadow: rgba(64, 64, 64, 0.5) 0 2px 5px;
        box-shadow: rgba(64, 64, 64, 0.1) 0 2px 5px;
        width: 600px;
      }
      #map {
        width: 600px;
        height: 400px;
      }
    </style>
<script type="text/javascript" src="https://maps.googleapis.com/maps/api/js">

</script>

<script type="text/javascript">
function initMap() {
  var map = new google.maps.Map(document.getElementById('map'), {
    zoom: 15,
    center: {lat: 48.290718, lng:  25.934960}  
  });
  var geocoder = new google.maps.Geocoder;
  var infowindow = new google.maps.InfoWindow;

  map.addListener('click', function(e) {
    geocodeLatLng(e.latLng,geocoder, map, infowindow);
  });
}

function geocodeLatLng(LatLong,geocoder, map, infowindow) {
  var lon = LatLong.lat();
  var lng = LatLong.lng();
  var latlng = {lat: lon, lng: lng};
  geocoder.geocode({'location': latlng}, function(results, status) {
    if (status === google.maps.GeocoderStatus.OK) {
      if (results[1]) {
        var marker = new google.maps.Marker({
          position: latlng,
          map: map
        });
        infowindow.setContent(results[0].formatted_address);
        infowindow.open(map, marker);
      } else {
        window.alert('No results found');
      }
    } else {
      window.alert('Geocoder failed due to: ' + status);
    }
  });
}

google.maps.event.addDomListener(window, 'load', initMap);
</script>

</head>

<body><p>Some text</p>

<div id="map-container">
<div id="map"></div>
</div>
<form>
<input type="submit" id = "submit" value ="off">
</form>
</body>

</html>