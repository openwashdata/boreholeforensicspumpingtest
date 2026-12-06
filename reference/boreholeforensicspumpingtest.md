# boreholeforensicspumpingtest: Borehole Forensics 4 - Pumping Test

This dataset contains borehole forensic pumping test data, capturing key
parameters related to groundwater extraction, borehole performance, and
water quality assessments. It includes information on the test
conditions, water levels, pumping rates, flow measurement methods, and
water quality indicators such as pH, turbidity, and electrical
conductivity.

## Usage

``` r
boreholeforensicspumpingtest
```

## Format

A tibble with 203 rows and 44 variables

- date_of_test:

  Date the borehole pumping test was conducted.

- administrative_region:

  Geographic region where the water point is located.

- latitude:

  Latitude of the water point in decimal degrees, rounded to two decimal
  places (about 1 km).

- longitude:

  Longitude of the water point in decimal degrees, rounded to two
  decimal places (about 1 km).

- name:

  Name of the water point or borehole. A name that was the name of a
  private person is replaced by "Borehole (name withheld)".

- type_of_waterpoint:

  Classification of the water point.

- description:

  A brief description of where the water point is. Text that referred to
  the home or business of a private person is replaced by a neutral
  label, for example "Near a private house".

- type_of_test:

  Type of pumping test conducted on the borehole.

- pumping_test_possible:

  Indicates if the pumping test was successfully completed.

- pumping_test_not_possible_reason:

  Reason why the pumping test could not be completed, if applicable.

- water_point_committee_permission:

  Indicates whether the water point committee approved the test.

- district_water_office_permission:

  Indicates whether the district water office approved the test.

- static_water_level:

  Water level below the reference point before the test started (in
  meters).

- water_level_reference_point:

  Reference point used to measure the water level.

- other_water_level_reference_point:

  Additional reference point for measuring water level, if applicable.

- reference_level:

  Measurement of the reference level relative to ground level (in
  meters).

- pump_intake_depth:

  Depth of the pump intake within the borehole (in meters).

- total_hole_depth:

  Total depth of the borehole (in meters).

- was_a_water_level_logger_used:

  Indicates if a water level logger was used during the test.

- was_a_flow_meter_used:

  Indicates if a flow meter was used during the pumping test.

- other_flow_meter_used:

  Indicates if an alternative flow meter was used during the test.

- bucket_size_in_litres:

  Volume of the bucket used for manual flow measurements (in liters).

- index_1:

  Internal logical index variable for tracking purposes.

- time_in_mins:

  Indicates if time was recorded in minutes during the test.

- water_level_in_mbrp:

  Indicates if the water level was measured in meters below the
  reference point.

- flowmeter_total:

  Indicates if the total flowmeter reading was recorded.

- flow_rate_in_liters_per_second:

  Indicates if the flow rate was measured in liters per second.

- flow_rate_method:

  Indicates if the method for measuring flow rate was recorded.

- index_2:

  A second internal logical index variable for tracking purposes.

- time_of_sample_in_min:

  Indicates if the sampling time was recorded in minutes.

- ec_in_ms_per_cm:

  Indicates if electrical conductivity (EC) was measured in millisiemens
  per centimeter.

- tds_ppt:

  Indicates if total dissolved solids (TDS) were recorded in parts per
  thousand (ppt).

- temperature_in_celcius:

  Indicates if the temperature of the water was recorded in degrees
  Celsius.

- ph:

  Indicates if the pH level of the water was measured.

- turbidity_ntu:

  Indicates if turbidity was measured in nephelometric turbidity units
  (NTU).

- Imhoff_cone_cubic_centimeter_per_liter:

  Indicates if sediment concentration was measured using an Imhoff cone.

- water_level_stabilised:

  Indicates if the water level stabilized during pumping at 0.25 liters
  per second.

- dwl_at_0.25lps:

  Depth to the water level at a 0.25 liters per second pumping rate (in
  meters).

- max_pumping_rate:

  Maximum pumping rate successfully achieved during the test (in liters
  per second).

- dwl_at_max_rate:

  Depth to the water level at the maximum pumping rate (in meters).

- silt_ejected_during_test:

  Indicates whether silt was observed being ejected from the borehole
  during the test.

- borehole_passed:

  Indicates if the borehole passed the pumping test based on performance
  criteria.

- other_borehole_pass_reason:

  Additional explanation regarding the boreholes performance in the
  pumping test, if applicable.

- comments_on_pumping_test:

  Additional comments or observations regarding the pumping test.

## Details

The dataset also documents permissions granted for testing, equipment
used, and observations on borehole performance, such as whether the
water level stabilized during pumping and whether the borehole passed
the test.
