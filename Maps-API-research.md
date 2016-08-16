# Google Maps API

## Google Maps Geocoding API
- https://developers.google.com/maps/documentation/geocoding/intro

### what is Geocoding?

> Geocoding is the process of converting addresses (like "1600 Amphitheatre Parkway, Mountain View, CA")
> into geographic coordinates (like latitude 37.423021 and longitude -122.083739), 
> which you can use to place markers on a map, or position the map.

### This is not designed to response in real time to user input
- For dynamic deocoding, see the documentfor the Google Maps JavaScript API client geocoder.

### Request Format
- over HTTPS, use:
    https://maps.googleapis.com/maps/api/geocode/outputFormat?parameters
- over HTTP, use:
    http://maps.googleapis.com/maps/api/geocode/outputFormat?parameters
- outputFormat
> json for JSON/ xml for XML
 