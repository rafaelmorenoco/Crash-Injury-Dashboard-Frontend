---
title: Traffic Fatalities
queries:
   - fatality: fatality.sql
   - last_record: last_record.sql
   - age_range: age_range.sql
   - has_fatal: has_fatal.sql
sidebar_position: 1
---

```sql fatality_with_link
select *, '/memo/' || DeathCaseID as link
from ${fatality}
```

```sql unique_mode
SELECT 
    replace(MODE, '*', '') AS MODE,
FROM crashes.crashes
GROUP BY 1
```

```sql Impairment
WITH categories AS (
    SELECT * FROM (VALUES 
        ('Yes'),
        ('No'),
        ('Unknown')
    ) AS t(SuspectedImpaired)
),
filtered AS (
    SELECT
        UPPER(substr(SuspectedImpaired, 1, 1)) || LOWER(substr(SuspectedImpaired, 2)) AS SuspectedImpaired,
        COUNT AS Count
    FROM crashes.crashes
    WHERE replace(MODE, '*', '') IN ${inputs.multi_mode_dd.value}
      AND SEVERITY = 'Fatal'
      AND REPORTDATE >= ('${inputs.date_range.start}'::DATE) 
                          AND REPORTDATE < (('${inputs.date_range.end}'::DATE) + INTERVAL '1 day')
      AND AGE BETWEEN ${inputs.min_age.value}
                  AND (
                      CASE 
                          WHEN ${inputs.min_age.value} <> 0 
                           AND ${inputs.max_age.value} = 120
                          THEN 119
                          ELSE ${inputs.max_age.value}
                      END
                  )
)
SELECT
    'Suspected Impairment*' AS Impairment,
    c.SuspectedImpaired,
    COALESCE(SUM(f.Count), 0) AS Count
FROM categories c
LEFT JOIN filtered f
    ON c.SuspectedImpaired = f.SuspectedImpaired
GROUP BY c.SuspectedImpaired
ORDER BY c.SuspectedImpaired;
```

```sql Speeding
WITH categories AS (
    SELECT * FROM (VALUES 
        ('Yes'),
        ('No'),
        ('Unknown')
    ) AS t(SuspectedSpeeding)
),
filtered AS (
    SELECT
        UPPER(substr(SuspectedSpeeding, 1, 1)) || LOWER(substr(SuspectedSpeeding, 2)) AS SuspectedSpeeding,
        COUNT AS Count
    FROM crashes.crashes
    WHERE replace(MODE, '*', '') IN ${inputs.multi_mode_dd.value}
      AND SEVERITY = 'Fatal'
      AND REPORTDATE >= ('${inputs.date_range.start}'::DATE) 
                          AND REPORTDATE < (('${inputs.date_range.end}'::DATE) + INTERVAL '1 day')
      AND AGE BETWEEN ${inputs.min_age.value}
                  AND (
                      CASE 
                          WHEN ${inputs.min_age.value} <> 0 
                           AND ${inputs.max_age.value} = 120
                          THEN 119
                          ELSE ${inputs.max_age.value}
                      END
                  )
)
SELECT
    'Suspected Speeding** ' AS Speeding,
    c.SuspectedSpeeding,
    COALESCE(SUM(f.Count), 0) AS Count
FROM categories c
LEFT JOIN filtered f
    ON c.SuspectedSpeeding = f.SuspectedSpeeding
GROUP BY c.SuspectedSpeeding
ORDER BY c.SuspectedSpeeding;
```

```sql HitAndRun
WITH categories AS (
    SELECT * FROM (VALUES 
        ('Yes'),
        ('No'),
        ('Unknown')
    ) AS t(HitAndRun)
),
filtered AS (
    SELECT
        UPPER(substr(HitAndRun, 1, 1)) || LOWER(substr(HitAndRun, 2)) AS HitAndRun,
        COUNT AS Count
    FROM crashes.crashes
    WHERE replace(MODE, '*', '') IN ${inputs.multi_mode_dd.value}
      AND SEVERITY = 'Fatal'
      AND REPORTDATE >= ('${inputs.date_range.start}'::DATE) 
                          AND REPORTDATE < (('${inputs.date_range.end}'::DATE) + INTERVAL '1 day')
      AND AGE BETWEEN ${inputs.min_age.value}
                  AND (
                      CASE 
                          WHEN ${inputs.min_age.value} <> 0 
                           AND ${inputs.max_age.value} = 120
                          THEN 119
                          ELSE ${inputs.max_age.value}
                      END
                  )
)
SELECT
    'Hit-and-Run                  ' AS HitAndRunLabel,
    c.HitAndRun,
    COALESCE(SUM(f.Count), 0) AS Count
FROM categories c
LEFT JOIN filtered f
    ON c.HitAndRun = f.HitAndRun
GROUP BY c.HitAndRun
ORDER BY c.HitAndRun;
```

```sql unique_hin
select 
    GIS_ID,
    ROUTENAME
from hin.hin
group by all
```

```sql unique_dc
select 
    CITY_NAME
from dc_boundary.dc_boundary
group by 1
```

```sql yoy_text
-- The sentence at the top: fatalities, year to date.
-- compare_years: 1 = the prior year, 3 or 5 = the average of the prior 3 or 5 years.
WITH 
    compare AS MATERIALIZED (
        SELECT '${inputs.compare_years.value}'::INT AS n
    ),
    last_day AS MATERIALIZED (
        SELECT MAX(LAST_RECORD)::DATE AS last_record FROM crashes.crashes
    ),
    params AS MATERIALIZED (
        SELECT
            SEVERITY,
            DATE_TRUNC('year', end_excl - INTERVAL '1 day') AS year_start,
            end_excl,
            EXTRACT(YEAR FROM end_excl - INTERVAL '1 day')::INT AS current_year
        FROM (
            SELECT
                s.SEVERITY,
                CASE
                    -- Jan 1–9: stay on the prior year, up to the last record (one more day for fatalities)
                    WHEN EXTRACT(MONTH FROM CURRENT_DATE) = 1
                     AND EXTRACT(DAY   FROM CURRENT_DATE) <= 9
                    THEN LEAST(DATE_TRUNC('year', CURRENT_DATE), last_record + INTERVAL '2 day')
                    -- Fatalities run one day past the last record, like the date picker,
                    -- unless the last record is already yesterday's
                    WHEN s.SEVERITY = 'Fatal' AND last_record < CURRENT_DATE - 1
                    THEN last_record + INTERVAL '2 day'
                    ELSE last_record + INTERVAL '1 day'
                END AS end_excl
            FROM (VALUES ('Fatal')) s(SEVERITY), last_day
        )
    ),
    -- k = 0 is this year, 1 to n are the years it is compared with
    windows AS MATERIALIZED (
        SELECT
            SEVERITY,
            k,
            year_start - TO_YEARS(k) AS window_start,
            end_excl   - TO_YEARS(k) AS window_end
        FROM params, (SELECT UNNEST(RANGE(0, (SELECT n + 1 FROM compare)))::INT AS k)
    ),
    counts AS (
        SELECT
            w.SEVERITY,
            COALESCE(SUM(c.COUNT) FILTER (WHERE w.k = 0), 0)::BIGINT AS current_year_sum,
            ROUND(COALESCE(SUM(c.COUNT) FILTER (WHERE w.k > 0), 0) / (SELECT n FROM compare))::BIGINT AS prior_sum
        FROM windows w
        LEFT JOIN crashes.crashes c
            ON  c.SEVERITY = w.SEVERITY
            AND c.REPORTDATE >= w.window_start
            AND c.REPORTDATE <  w.window_end
        GROUP BY w.SEVERITY
    ),
    -- Year-end wording: Jan 1–9 once the records reach Dec 31, or nothing recorded yet this year
    first_week AS (
        SELECT
            (EXTRACT(MONTH FROM CURRENT_DATE) = 1 AND EXTRACT(DAY FROM CURRENT_DATE) <= 9
             AND (SELECT last_record FROM last_day) >= DATE_TRUNC('year', CURRENT_DATE) - INTERVAL '1 day')
            OR (SELECT SUM(current_year_sum) = 0 FROM counts) AS is_first_week
    )
SELECT
    SEVERITY,
    current_year,
    current_year_sum,
    prior_sum,
    ABS(current_year_sum - prior_sum) AS difference,
    -- Rounded to a whole percent, so a change that shows as 0% is flat instead of up or down
    CASE WHEN prior_sum <> 0 THEN ROUND((current_year_sum - prior_sum) / prior_sum, 2) + 0 END AS percentage_change,
    CASE WHEN current_year_sum > prior_sum THEN 'more'
         WHEN current_year_sum < prior_sum THEN 'fewer'
         ELSE 'no change' END AS difference_text,
    CASE WHEN current_year_sum = 1 THEN 'has' ELSE 'have' END AS has_have,
    CASE WHEN SEVERITY = 'Fatal' AND current_year_sum = 1 THEN 'fatality'
         WHEN SEVERITY = 'Fatal' THEN 'fatalities'
         WHEN current_year_sum = 1 THEN 'major injury'
         ELSE 'major injuries' END AS injury_name,
    CASE n WHEN 1 THEN 'the same period in ' || (current_year - 1)::VARCHAR
           WHEN 3 THEN 'the last three-years-to-date average'
           ELSE 'the last five-years-to-date average' END AS compared_to,
    STRFTIME(end_excl - INTERVAL '1 day', '%m/%d/%y') AS max_report_date_formatted,
    is_first_week
FROM counts
JOIN params USING (SEVERITY), compare, first_week
ORDER BY SEVERITY
```

```sql inc_map
SELECT
    REPORTDATE,
    LATITUDE,
    LONGITUDE,
    replace(MODE, '*', '') AS MODE,
    SEVERITY,
    ADDRESS,
    CCN,
    DeathCaseID,
    replace(MODE, '*', '') || ' ' || CCN || ' ' || DeathCaseID AS mode_ccn,
    CASE
        WHEN CAST(AGE AS INTEGER) = 120 THEN '-'
        ELSE CAST(CAST(AGE AS INTEGER) AS VARCHAR)
    END AS Age,
    '/memo/' || DeathCaseID AS link
FROM crashes.crashes
WHERE replace(MODE, '*', '') IN ${inputs.multi_mode_dd.value}
AND SEVERITY = 'Fatal'
AND REPORTDATE >= ('${inputs.date_range.start}'::DATE) AND REPORTDATE < (('${inputs.date_range.end}'::DATE) + INTERVAL '1 day')
AND AGE BETWEEN ${inputs.min_age.value}
                    AND (
                        CASE 
                            WHEN ${inputs.min_age.value} <> 0 
                            AND ${inputs.max_age.value} = 120
                            THEN 119
                            ELSE ${inputs.max_age.value}
                        END
                        )
GROUP BY all;
```

```sql mode_selection
WITH
  -- 0. Normalize mode values by removing '*' suffix
  clean_modes AS (
    SELECT
      REPLACE(MODE, '*', '') AS mode_clean
    FROM crashes.crashes
  ),

  -- 1. Count distinct cleaned modes in the entire table
  total_modes_cte AS (
    SELECT
      COUNT(DISTINCT mode_clean) AS total_mode_count
    FROM clean_modes
  ),

  -- 2. Aggregate the cleaned modes, always appending 's'
  mode_agg_cte AS (
    SELECT
      STRING_AGG(
        DISTINCT mode_clean || 's',
        ', '
        ORDER BY mode_clean
      ) AS mode_list,
      COUNT(DISTINCT mode_clean) AS mode_count
    FROM clean_modes
    WHERE mode_clean IN ${inputs.multi_mode_dd.value}
  )

-- 3. Final formatting logic
SELECT
  CASE
    WHEN mode_count = 0 THEN ' '
    WHEN mode_count = total_mode_count THEN 'All Road Users'
    WHEN mode_count = 1 THEN mode_list
    WHEN mode_count = 2 THEN REPLACE(mode_list, ', ', ' and ')
    ELSE REGEXP_REPLACE(mode_list, ',([^,]+)$', ', and \\1')
  END AS MODE_SELECTION
FROM
  mode_agg_cte,
  total_modes_cte;
```

{#if yoy_shown.length}
<ul class="markdown">
  {#if yoy_shown[0].is_first_week}
    <li>
      In {yoy_shown[0].current_year} there were {yoy_shown[0].current_year_sum}
      {yoy_shown[0].injury_name} among all road users,
      {yoy_shown[0].difference} {yoy_shown[0].difference_text}
      (<Delta
        data={yoy_shown}
        row=0
        column="percentage_change"
        fmt="0%;-0%;0%"
        downIsGood={true}
      />)
      compared to {yoy_shown[0].compared_to}.
    </li>
  {:else}
    <li>
      As of {yoy_shown[0].max_report_date_formatted} there {yoy_shown[0].has_have} been {yoy_shown[0].current_year_sum}
      {yoy_shown[0].injury_name} among all road users in {yoy_shown[0].current_year},
      {yoy_shown[0].difference} {yoy_shown[0].difference_text}
      (<Delta
        data={yoy_shown}
        row=0
        column="percentage_change"
        fmt="0%;-0%;0%"
        downIsGood={true}
      />)
      compared to {yoy_shown[0].compared_to}.
    </li>
  {/if}
</ul>
{/if}

<DateRangePicker
  name="date_range"
  start="2014-01-01"
  end={
    (last_record && last_record[0] && last_record[0].end_date)
      ? (() => {
          const fmt = new Intl.DateTimeFormat('en-CA', {
            timeZone: 'America/New_York'
          });
          // Parse YYYY-MM-DD string explicitly
          const [year, month, day] = last_record[0].end_date.split('-').map(Number);
          const recordDate = new Date(year, month - 1, day, 12);  // noon, so the time zone can't shift the day
          // Compute yesterday
          const yesterday = new Date();
          yesterday.setDate(yesterday.getDate() - 1);
          const recordStr = fmt.format(recordDate);
          const yesterdayStr = fmt.format(yesterday);
          if (recordStr === yesterdayStr || recordStr.endsWith('-12-31')) {
            // Already yesterday, or Dec 31 (don't cross into the new year): keep it
            return recordStr;
          } else {
            // Otherwise add one day: fatalities are logged by hand within a day,
            // while the injury records lag two
            const plusOne = new Date(year, month - 1, day + 1, 12);
            return fmt.format(plusOne);
          }
        })()
      : (() => {
          const twoDaysAgo = new Date();
          twoDaysAgo.setDate(twoDaysAgo.getDate() - 2);
          return new Intl.DateTimeFormat('en-CA', {
            timeZone: 'America/New_York'
          }).format(twoDaysAgo);
        })()
  }
  presetRanges={['Last 7 Days', 'Last 30 Days', 'Last 90 Days', 'Last 6 Months', 'Last 12 Months', 'Month to Date', 'Last Month', 'Year to Date', 'Last Year']}
  noDataThisYear={has_fatal[0].f_count === 0}
/>

<Dropdown name="compare_years" title="Compare To" defaultValue="5" description="Changes what the year-to-date sentence at the top compares with. The map, table and charts are not affected.">
    <DropdownOption value="1" valueLabel="Prior Year to Date"/>
    <DropdownOption value="3" valueLabel="Prior 3-Year to Date Avg"/>
    <DropdownOption value="5" valueLabel="Prior 5-Year to Date Avg"/>
</Dropdown>

<Dropdown
    data={unique_mode} 
    name=multi_mode_dd
    value=MODE
    title="Road User"
    multiple=true
    selectAllByDefault=true
/>

<Dropdown 
    data={age_range} 
    name=min_age
    value=age_int
    title="Min Age" 
    defaultValue={0}
/>

<Dropdown 
    data={age_range} 
    name="max_age"
    value=age_int
    title="Max Age"
    order="age_int desc"
    defaultValue={120}
    description='Age 120 serves as a placeholder for missing age values in the records. However, missing values will be automatically excluded from the query if the default 0-120 range is changed by the user. To get a count of missing age values, go to the "Age Distribution" page.'
/>

<script>
  // Keep the last sentences on screen while a new comparison loads
  let yoy_shown = [];
  $: if (yoy_text?.[0]?.compared_to) yoy_shown = Array.from(yoy_text);

  let isDesktop = false;

  onMount(() => {
    isDesktop = window.innerWidth >= 768;
    const handleResize = () => { isDesktop = window.innerWidth >= 768; };
    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
  });
</script>

<Grid cols=2>
    <Group>
        <div style="font-size: 14px;">
            <b>Map of Fatalities for {`${mode_selection[0].MODE_SELECTION}`}</b>
        </div>
        <Note>
            Each point on the map represents an fatality. Fatality incidents can overlap in the same spot.
        </Note>
        <BaseMap
            height=490
            startingZoom=11
            basemap={`https://basemaps.cartocdn.com/light_all/{z}/{x}/{y}.png?key=${import.meta.env.VITE_CARTO_KEY}`}
            attribution='© <a href="https://carto.com/attributions">CARTO</a>, © <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a>'
        >
            <Points data={inc_map} lat=LATITUDE long=LONGITUDE pointName=MODE value=SEVERITY colorPalette={['#ff5a53']} ignoreZoom=true
            tooltip={[
                {id:'MODE', showColumnName:false, fmt:'id', valueClass:'text-l font-semibold'},
                {id:'DeathCaseID', showColumnName:false, fmt:'id'},
                {id:'CCN',showColumnName:false, fmt:'id'},
                {id:'REPORTDATE', showColumnName:false, fmt:'mm/dd/yy hh:mm'},
                {id:'ADDRESS', showColumnName:false, fmt:'id'}
            ]}
            />
            <Areas data={unique_hin} geoJsonUrl='https://raw.githubusercontent.com/rafaelmorenoco/Crash-Injury-Dashboard-Frontend/main/static/High_Injury_Network.geojson' geoId=GIS_ID areaCol=GIS_ID borderColor=#9d00ff color=#1C00ff00/ ignoreZoom=true borderWidth=1.2
            tooltip={[
                {id: 'ROUTENAME'}
            ]}
            />
            <Areas data={unique_dc} geoJsonUrl='https://raw.githubusercontent.com/rafaelmorenoco/Crash-Injury-Dashboard-Frontend/main/static/dc_boundary.geojson' geoId=CITY_NAME areaCol=CITY_NAME opacity=0.5 borderColor=#000000 color=#1C00ff00/ 
            />
        </BaseMap>
        <Note>
            The purple lines represent DC's High Injury Network
        </Note>
    </Group>
    <Group>
        <div style="font-size: 14px;">
            <b>Table of Fatalities for {`${mode_selection[0].MODE_SELECTION}`}</b>
        </div>
        <Note class='text-sm'>
            Select a fatality in the table to see more details about it and the post-crash follow-up.
        </Note>
        <DataTable data={inc_map} link=link wrapTitles=true rowShading=true search=true rows=5>
            {#if !isDesktop}
                <Column id=REPORTDATE title="Date" fmt='mm/dd/yy hh:mm' wrap=true/>
                <Column id=mode_ccn title="Road User - CCN - Case" wrap=true/>
                <Column id=Age/>
                <Column id=ADDRESS wrap=true/>
            {/if}
            {#if isDesktop}
                <Column id=REPORTDATE title="Date" fmt='mm/dd/yy hh:mm' wrap=true/>
                <Column id=MODE title="Road User" wrap=true/>
                <Column id=CCN title="CCN" wrap=true/>
                <Column id=DeathCaseID title="Case" wrap=true/>
                <Column id=Age/>
                <Column id=ADDRESS wrap=true/>
            {/if}
        </DataTable>
        <BarChart 
          data={Impairment}
          chartAreaHeight=35
          x=Impairment
          y=Count
          xLabelWrap={true}
          swapXY=true
          yFmt=pct0
          series=SuspectedImpaired
          labels={true}
          type=stacked100
          downloadableData=false
          downloadableImage=false
          leftPadding={10} 
          seriesOrder={['Yes','No','Unknown']}
          seriesColors={{'Yes': '#271F7F','No': '#00FFD4','Unknown': '#A9A9A9'}}
          echartsOptions={{
            grid: {bottom: 0 }
          }}
        />
        <BarChart 
          data={Speeding}
          chartAreaHeight=11
          x=Speeding
          y=Count
          xLabelWrap={true}
          swapXY=true
          yFmt=pct0
          series=SuspectedSpeeding
          labels={true}
          type=stacked100
          downloadableData=false
          downloadableImage=false
          leftPadding={10} 
          legend=false
          yAxisLabels=false
          seriesOrder={['Yes','No','Unknown']}
          seriesColors={{'Yes': '#271F7F','No': '#00FFD4','Unknown': '#A9A9A9'}}
          echartsOptions={{
            grid: { top: 0, bottom: 0 }
          }}
        />
        <BarChart 
          data={HitAndRun}
          chartAreaHeight=11
          x=HitAndRunLabel
          y=Count
          xLabelWrap={true}
          swapXY=true
          yFmt=pct0
          series=HitAndRun
          labels={true}
          type=stacked100
          downloadableData=false
          downloadableImage=false
          leftPadding={10} 
          legend=false
          yAxisLabels=false
          seriesOrder={['Yes','No','Unknown']}
          seriesColors={{'Yes': '#271F7F','No': '#00FFD4','Unknown': '#A9A9A9'}}
          echartsOptions={{
            grid: { top: 0, bottom: 0 }
          }}
        />
    </Group>
</Grid>

<Note>
    *The determination of "Suspected Impairment" is preliminary. It may apply to either party involved in a crash. If the crash is handled by USPP, the determination is set as "Unknown". If the crash is a hit-and-run, the determination is also set as "Unknown".
</Note>
<Note>
    **The determination of "Suspected Speeding" is preliminary. It may apply to either party involved in a crash. If the crash is handled by USPP, the determination is set as "Unknown".
</Note>
<Note>
    The latest crash record in the dataset is from <Value data={last_record} column="latest_record"/> and the data was last updated on <Value data={last_record} column="latest_update"/> hrs.
</Note>

<Details title="About this dashboard">

    This dashboard shows traffic fatalities in the District of Columbia and can be filtered from 2017-present. Following a fatal crash, the DDOT team visits the site and, in coordination with The Metropolitan Police Department's (MPD) Major Crash Investigation Unit, determines if there are any short-term measures that DDOT can install to improve safety for all roadway users. Starting in 2021, site visit findings and follow-up can be found in the docked window on the right for each fatality.
    
    Adjust the selection for Road User, Date Range, and Age filters to refine the results in the map nad table. All charts will update to reflect the fatalities affected by the filters. 
    
    Data are updated twice: first, as soon as the Vision Zero Office receives a fatality memo from the Metropolitan Police Department (MPD) and second, after a crash site visit has been completed by DDOT.

</Details>