# postgresql veri tabanı kurulumu

https://www.postgresql.org/download/ adresinden postgresql indirilir ve kurulur. mekansal veri tabanı işlemleri için postgis eklentisi kurulumu yapılır.

# qgis kurulumu

# dbeaver kurulumu

# raster2psql  ile Nasıl raster veri import edilir?

raster2psql in bulunduğu dizinde cmd çalıştırılır  (detaylı dökümantasyon için : https://postgis.net/docs/using_raster_dataman.html adresine bakabilirsiniz.)

`raster2pgsql -I -s 4326 -t 200X200 "D:\sample.tif" public.sample | psql -U postgres -d postgres -h localhost -p 5432 `

komutu çalıştırılır.


# ogr2ogr ile Nasıl vektör veriler import edilir?

detaylı dökümantasyon için : https://gdal.org/programs/ogr2ogr.html

ogr2ogr -f "PostgreSQL" PG:"host=localhost user=user_1 password=***** dbname=postgres" world_boundaries.shp


# sql sorguları

-- world_boundaries katmanının sınırlarında 1 derecelik gridler oluşturma

`create table grid1 as (SELECT (ST_SquareGrid(1, ST_Transform(geom,4326))).* FROM world_boundaries)`

alter table grid1m add column z2022 float



CREATE INDEX geom_geom_idx
  ON grid1m
  USING GIST (geom);
  

with t as (select st_centroid(geom) gg from grid1m gm  )
update grid1m   set z2022=  ST_Value(b.rast , 1, a.gg) 
FROM dem2022 b,t a  
WHERE ST_Intersects(b.rast,a.gg)


alter table grid1m add column z2020 float

with t as (select st_centroid(geom) gg from grid1m gm  )
update grid1m   set z2022=  ST_Value(b.rast , 1, a.gg) 
FROM dem2020 b,t a  
WHERE ST_Intersects(b.rast,a.gg)
