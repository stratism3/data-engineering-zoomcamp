# Module 1

## Question 1
To determine the version of pip in the python:3.13 image, I executed the following commands in a new Terminal:

(1)
cd pipeline

(2)
docker run -it \
    --rm \
    --entrypoint=bash \
    python:3.13

(3)
pip --version

The output of the last command:
pip 25.3 from /usr/local/lib/python3.13/site-packages/pip (python 3.13)

## Question 3
I used the scripts parquet_data_ingest.py and csv_data_ingest.py to create the tables in the database. To run the scripts I executed the following commands:

- For the parquet file:
uv run python parquet_data_ingest.py \
  --pg-user=root \
  --pg-pass=root \
  --year=2025 \
  --month=11 \
  --pg-host=localhost \
  --pg-port=5432 \
  --pg-db=ny_taxi \
  --target-table=green_taxi_trips_2025

- For the csv file:
uv run python csv_data_ingest.py \
  --pg-user=root \
  --pg-pass=root \
  --pg-host=localhost \
  --pg-port=5432 \
  --pg-db=ny_taxi \
  --target-table=taxi_zones

SQL code:
SELECT COUNT(trip_distance)
FROM green_taxi_trips_2025
WHERE trip_distance <= 1 AND (lpep_pickup_datetime BETWEEN '2025-11-01' AND '2025-12-01');

## Question 4
SQL code:
SELECT lpep_pickup_datetime FROM green_taxi_trips_2025
WHERE trip_distance = (SELECT MAX(trip_distance) FROM green_taxi_trips_2025 WHERE trip_distance < 100);

## Question 5
I wasn't able to answer this because I got the error:

column g.pulocationid does not exist
LINE 5: JOIN taxi_zones z ON g.PULocationID = z.LocationID

I suspect that the SQL code should be something like this:

SELECT 
    z.Zone,
    SUM(g.total_amount) as total_amount_sum
FROM green_taxi_trips_2025 g
JOIN taxi_zone_lookup z ON g."PULocationID" = z."LocationID"
WHERE DATE(g.lpep_pickup_datetime) = '2025-11-18'
GROUP BY z.Zone
ORDER BY total_amount_sum DESC
LIMIT 1;