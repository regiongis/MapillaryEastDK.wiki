# Download data

# Indlæs i PostgreSQL


# Danske vejskilte navne
Mapillarys [https://www.mapillary.com/developer/api-documentation/#traffic-signs trafikskilte navne] er på engelsk. For at gøre brugen af trafikskilte datasættet lettere er der påbegyndt en dansk oversættelse samt den officielle danske tavlekode betegnelse. Eksempel 'regulatory--keep-right-g1' er på dansk 'Påbudt passage højre om D 15'. Oversættelsen kan hentes i denne her [https://github.com/regiongis/MapillaryEastDK/blob/master/danish_traffic_translation.csv CSV fil]- Oversættelsen er ikke komplet endnu.<br>
Når oversættelse samt Mapillary trafikdatasæt skal merges i PostgreSQL skal der laves et VIEW i stil med<br />
`<syntaxhighlight lang=sql>
-- VIEW af tavlekode oversættelsen og Mapillary rå GeoJSON
CREATE OR REPLACE VIEW proj_mapillary.trafikskilte_med_tavlekode AS
SELECT gid, value, dansk_tavlekode, tavlekode_kategori, tavlekode, first_seen, last_seen, direction, n_img_det, uniq_users, image_keys, geom 
FROM proj_mapillary.trafikskilte_ballerup_2019_11_01, proj_mapillary.mapillary_tavlekode
 WHERE  proj_mapillary.trafikskilte_ballerup_2019_11_01.value=proj_mapillary.mapillary_tavlekode.mapillary_api_name
-- Vælg i SELECT gid kolonne først så undgår man QGIS problem med unik-nøgle for et VIEW i DB-manager 
</syntaxhighlight>`


