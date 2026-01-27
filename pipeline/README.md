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

## Question 2
Since pgadmin connects inside the container, the hostname and port pair that they should use, is: db:5432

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

SELECT lpep_pickup_datetime
FROM green_taxi_trips_2025
WHERE trip_distance = (SELECT MAX(trip_distance) FROM green_taxi_trips_2025 WHERE trip_distance < 100);

## Question 5
SQL code:

SELECT  z."Zone", SUM(g.total_amount) as total_amount_sum
FROM green_taxi_trips_2025 as g
INNER JOIN taxi_zones as z 
    ON g."PULocationID" = z."LocationID"
WHERE DATE(g.lpep_pickup_datetime) = '2025-11-18'
GROUP BY z."Zone"
ORDER BY total_amount_sum DESC
LIMIT 1;

## Question 6
SQL code:

SELECT z."Zone", MAX(g.tip_amount) as max_tip
FROM green_taxi_trips_2025 as g
INNER JOIN taxi_zones as z_pickup
    ON g."PULocationID" = z_pickup."LocationID"
INNER JOIN taxi_zones as z
    ON g."DOLocationID" = z."LocationID"
WHERE z_pickup."Zone" = 'East Harlem North'
    AND DATE(g.lpep_pickup_datetime) >= '2025-11-01'
    AND DATE(g.lpep_pickup_datetime) < '2025-12-01'
GROUP BY z."Zone"
ORDER BY max_tip DESC
LIMIT 1;
