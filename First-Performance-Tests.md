1.Run, no custom indices, Method: Look for AttributeName

|Database/Aproach|20%|50%|70%|
|----------------|---|---|---|
|Postgres/Json|8.3s|23.6s|25.7s|
|Oracle/Json|2m 37.s|2m 51.4s|2m 6.8s|

2.Run, no custom indices, Method: Look for AttributeName

|Database/Aproach|20%|50%|70%|
|----------------|---|---|---|
|Postgres/Json|8.0s|20.1s|28.4s|
|Oracle/Json|43.2s|1m 30.3s|1m 55.3s|

3.Run, no custom indices, Methods: Look for AttributeName, value
Maybe might be running into memory constraints, cpu running at 100% during queries

|Database/Aproach|20%|50%|70%|Name - Value|10%|25%|35%|
|----------------|---|---|---|-|---|---|---|
|Postgres/Json|7.8s|19.0s|27.3s||6.6s|12.7s|12.3s|
|Oracle/Json|42.7s|1m 25.0s|1m 59.7s||30.7s|51.7|1m 5.6s|