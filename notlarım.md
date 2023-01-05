# postgresql veri tabanı kurulumu

https://www.postgresql.org/download/ adresinden postgresql indirilir ve kurulur. mekansal veri tabanı işlemleri için postgis eklentisi kurulumu yapılır.

#qgis kurulumu

# raster2psql  ile Nasıl raster veri import edilir?

raster2psql in bulunduğu dizinde cmd çalıştırılır  (detaylı dökümantasyon için : https://postgis.net/docs/using_raster_dataman.html adresine bakabilirsiniz.)

`raster2pgsql -I -s 4326 -t 200X200 "D:\sample.tif" public.sample | psql -U postgres -d postgres -h localhost -p 5432 `

komutu çalıştırılır.


#ogr2ogr ile Nasıl vektör veriler import edilir?

detaylı dökümantasyon için : https://gdal.org/programs/ogr2ogr.html

ogr2ogr -f "PostgreSQL" PG:"host=localhost user=user_1 password=***** dbname=postgres" world_boundaries.shp



