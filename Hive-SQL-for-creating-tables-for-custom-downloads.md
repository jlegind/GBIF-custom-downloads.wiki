--## VARIABLES ##

    `set tbl=bgci_export60k;`
    `set tax=treelist_2018_60k;`
    `SELECT '${hiveconf:tbl}';`
--##    
    

`DROP TABLE IF EXISTS ${hiveconf:tbl};`

`CREATE EXTERNAL TABLE ${hiveconf:tbl} (`  
`datasetkey  STRING,`  
`recordedby  STRING,`  
`eventdate  STRING,`  
`institutioncode  STRING,`  
`collectioncode   STRING,`  
`catalognumber   STRING,`  
`basisofrecord  STRING,`  
`scientificname  STRING,`  
`countrycode  STRING,`  
`locality_    STRING,`  
`continent   STRING,`  
`decimallatitude  DOUBLE,`  
`decimallongitude  DOUBLE,`  
`hasgeospatialissues BOOLEAN,`  
`elevation  INT,`  
`gbifid  INT,`  
`taxonid  STRING,`  
`specieskey  INT,`  
`recordnumber  STRING,`  
`taxonkey    INT`  
`) ROW FORMAT DELIMITED FIELDS TERMINATED BY '\t' STORED AS TEXTFILE LOCATION '/user/jlegind/${hiveconf:tbl}'`


`INSERT OVERWRITE TABLE ${hiveconf:tbl}`  
`SELECT datasetkey, recordedby, TO_DATE(FROM_UNIXTIME(CAST(eventdate/1000 AS bigint))) AS eventdate, institutioncode, collectioncode, catalognumber, basisofrecord, scientificname, countrycode, `  
`locality, continent, decimallatitude, decimallongitude, hasgeospatialissues, elevation, gbifid, taxonid, specieskey, recordnumber, taxonkey`  
`FROM prod_e.occurrence_hdfs o `  
 `JOIN (SELECT DISTINCT specieskey AS sk FROM ${hiveconf:tax} WHERE rank = 'SPECIES')t1 ON t1.sk = specieskey`  
`-- JOIN (SELECT DISTINCT specieskey AS sk FROM andrea.bgci_8000names WHERE rank_ = 'SPECIES')t1 ON t1.sk = specieskey`  
`WHERE decimallatitude IS NOT NULL AND o.hasgeospatialissues = False`  
`ORDER BY datasetkey`  
