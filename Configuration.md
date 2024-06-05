This page provides an explanation for each variable in the `.env` file.

#### Getting measurement data 

- **SENEC_ADAPTER**

   - Specifies the operating mode. Possible values are `local` or `cloud`. Default is `local`
   - `local` is possible for SENEC.Home V2.1 and SENEC.Home V3, but **not** for SENEC.Home 4
   - `cloud` is possible for SENEC.Home V2.1, SENEC.Home V3 **and** for SENEC.Home 4

- **SENEC_HOST** (when `SENEC_ADAPTER` is `local`)

   - IP address of your SENEC device

- **SENEC_SCHEMA** (when `SENEC_ADAPTER` is `local`)

    - Schema for the connection, can be `http` or `https`, default is `https`

- **SENEC_LANGUAGE** (when `SENEC_ADAPTER` is `local`)

    - Language for the state names (can be `de` or `en` or `it`, default is `de`)

- **SENEC_USERNAME** (when `SENEC_ADAPTER` is `cloud`)

    - Username of your mein-senec.de account

- **SENEC_PASSWORD** (when `SENEC_ADAPTER` is `cloud`)

    - Password of your mein-senec.de account

- **SENEC_SYSTEM_ID** (when `SENEC_ADAPTER` is `cloud`, optional)

    - System ID if you have multiple SENEC systems
    - If missing, your first system is determined

- **SENEC_INTERVAL**

    - Interval in seconds to retrieve data from SENEC
    - Minimum value is `5` seconds for `local` mode and `30` seconds for `cloud` mode.
    - Default is `5` for local mode and `60` for cloud mode.

- **SENEC_IGNORE** (optional)

    - List of fields to be excluded from being sent to InfluxDB. This is useful if you are tracking specific fields from another source. The list should be comma-separated without any whitespace


#### Writing measurement data 

- **INFLUX_HOST**

   - Hostname of your InfluxDB installation

- **INFLUX_SCHEMA**

   - Schema for the connection, can be `http` or `https`, default is `http`

- **INFLUX_PORT**

   - Port of your InfluxDB installation (default is `8086`)

- **INFLUX_ORG**

   - Name of your organization in InfluxDB

- **INFLUX_TOKEN**

   - Token for writing data to InfluxDB

- **INFLUX_BUCKET**

   - Name of the bucket in InfluxDB where the data will be stored

- **INFLUX_MEASUREMENT**

   - Name of the measurement in InfluxDB
