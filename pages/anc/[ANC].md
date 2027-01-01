---
queries:
   - anc_link: anc_link.sql
   - last_record: last_record.sql
   - age_range: age_range.sql
   - has_fatal: has_fatal.sql
   - has_major: has_major.sql
---

# ANC {params.ANC}

```sql unique_mode
select 
    MODE
from crashes.crashes
group by 1
```

```sql unique_severity
select 
    SEVERITY
from crashes.crashes
group by 1
```

```sql unique_wards
select 
    WARD_ID
from wards.wards_2022
group by 1
```

```sql unique_hin
select 
    GIS_ID,
    ROUTENAME
from hin.hin
group by all
```

```sql unique_anc
select 
    ANC
from anc.anc_2023
where ANC = '${params.ANC}'
group by 1
```

```sql unique_smd
select 
    SMD
from smd.smd_2023
group by 1
```

```sql smd_map
SELECT 
    smd_2023.SMD,
    '/smd/' || smd_2023.SMD AS link,
    COALESCE(subquery.count, 0) AS count
FROM smd.smd_2023 AS smd_2023
LEFT JOIN (
    SELECT
        SMD,
        SUM(COUNT) AS count
    FROM 
        crashes.crashes
    WHERE 
        ANC = '${params.ANC}'
        AND MODE IN ${inputs.multi_mode_dd.value}
        AND SEVERITY IN ${inputs.multi_severity.value}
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
        AND SMD IS NOT NULL
    GROUP BY 
        SMD
) AS subquery
    ON smd_2023.SMD = subquery.SMD
JOIN (
    SELECT DISTINCT SMD
    FROM crashes.crashes
    WHERE ANC = '${params.ANC}'
) AS smd_anc
    ON smd_2023.SMD = smd_anc.SMD
ORDER BY smd_2023.SMD;
```

```sql period_comp_smd
-- Compares the selected dates with the same dates in earlier years. compare_years:
-- 1 = the prior year, 3 or 5 = the average of the prior 3 or 5 years.
-- MATERIALIZED makes DuckDB work out the dates once instead of at every mention (much faster).
WITH 
    compare AS MATERIALIZED (
        SELECT '${inputs.compare_years.value}'::INT AS n
    ),
    report_date_range AS MATERIALIZED (
        SELECT
        CASE 
            WHEN '${inputs.date_range.end}'::DATE 
                >= (SELECT MAX(LAST_RECORD) FROM crashes.crashes)::DATE
            THEN (SELECT MAX(LAST_RECORD) FROM crashes.crashes)::DATE + INTERVAL '1 day'
            ELSE '${inputs.date_range.end}'::DATE + INTERVAL '1 day'
        END   AS end_date,
        '${inputs.date_range.start}'::DATE AS start_date
    ),
    date_info AS MATERIALIZED (
        SELECT
            start_date,
            end_date,
            CASE
                -- Full calendar year → "YYYY"
                WHEN start_date = DATE_TRUNC('year', start_date)
                AND end_date   = DATE_TRUNC('year', start_date) + INTERVAL '1 year'
                THEN EXTRACT(YEAR FROM start_date)::VARCHAR
                -- Current YTD → "YYYY YTD"
                WHEN start_date = DATE_TRUNC('year', (SELECT MAX(LAST_RECORD) FROM crashes.crashes)::DATE)
                AND '${inputs.date_range.end}'::DATE = end_date - INTERVAL '1 day'
                THEN EXTRACT(YEAR FROM (end_date - INTERVAL '1 day'))::VARCHAR || ' YTD'
                -- Default formatted range
                ELSE
                    strftime(start_date, '%m/%d/%y')
                    || '-'
                    || strftime(end_date - INTERVAL '1 day', '%m/%d/%y')
            END AS date_range_label,
            (end_date - start_date) AS date_range_days
        FROM report_date_range
    ),
    offset_period AS MATERIALIZED (
        SELECT
        start_date,
        end_date,
        CASE 
            WHEN end_date > start_date + INTERVAL '4 year' THEN INTERVAL '5 year'
            WHEN end_date > start_date + INTERVAL '3 year' THEN INTERVAL '4 year'
            WHEN end_date > start_date + INTERVAL '2 year' THEN INTERVAL '3 year'
            WHEN end_date > start_date + INTERVAL '1 year' THEN INTERVAL '2 year'
            ELSE INTERVAL '1 year'
        END AS interval_offset,
        -- Message shown above the table when the comparison can't be made. The prior year
        -- works for ranges up to 5 years. Averages need one year or less, or the years
        -- would overlap, and every year inside the data (injury records start in 2017).
        CASE
            WHEN (SELECT n FROM compare) = 1 THEN
                CASE WHEN end_date > start_date + INTERVAL '5 year'
                     THEN 'Comparisons need a date range of 5 years or less. Choose a shorter date range.' END
            WHEN end_date > start_date + INTERVAL '1 year'
                THEN 'Averages need a date range of one year or less. Choose other dates or a different comparison.'
            WHEN start_date - TO_YEARS((SELECT n FROM compare)) < DATE '2017-01-01'
                THEN 'There is not enough history for this average. Injury records start in 2017. Choose other dates or a different comparison.'
        END AS compare_problem
        FROM date_info
    ),
    -- One row per earlier period: 1 for the prior year, 3 or 5 for an average
    prior_windows AS MATERIALIZED (
        SELECT
            start_date - k * interval_offset AS window_start,
            end_date   - k * interval_offset AS window_end
        FROM offset_period, (SELECT UNNEST(RANGE(1, (SELECT n + 1 FROM compare)))::INT AS k)
        WHERE compare_problem IS NULL
    ),
    unique_smd AS (
        SELECT 
            smd.SMD
        FROM 
            smd.smd_2023 smd
        JOIN 
            crashes.crashes crashes
        ON smd.SMD = crashes.SMD
        WHERE 
            crashes.ANC = '${params.ANC}'
        GROUP BY 
            smd.SMD
    ),
    current_period AS MATERIALIZED (
        SELECT 
            crashes.SMD, 
            SUM(crashes.COUNT) AS sum_count
        FROM 
            crashes.crashes 
        JOIN 
            unique_smd ua 
            ON crashes.SMD = ua.SMD
        WHERE 
            crashes.SEVERITY IN ${inputs.multi_severity.value} 
            AND crashes.MODE IN ${inputs.multi_mode_dd.value}
            AND crashes.REPORTDATE >= (SELECT start_date FROM date_info)
            AND crashes.REPORTDATE < (SELECT end_date FROM date_info)
            AND AGE BETWEEN ${inputs.min_age.value}
                                AND (
                                    CASE 
                                        WHEN ${inputs.min_age.value} <> 0 
                                        AND ${inputs.max_age.value} = 120
                                        THEN 119
                                        ELSE ${inputs.max_age.value}
                                    END
                                    )
        GROUP BY 
            crashes.SMD
    ), 
    -- People in all the earlier periods combined
    prior_sum AS (
        SELECT 
            ua.SMD, 
            COALESCE(SUM(crashes.COUNT), 0)::BIGINT AS sum_all
        FROM 
            unique_smd ua
        CROSS JOIN prior_windows pw
        LEFT JOIN crashes.crashes 
            ON crashes.SMD = ua.SMD
            AND crashes.SEVERITY IN ${inputs.multi_severity.value} 
            AND crashes.MODE IN ${inputs.multi_mode_dd.value}
            AND crashes.REPORTDATE >= pw.window_start AND crashes.REPORTDATE < pw.window_end
            AND crashes.AGE BETWEEN ${inputs.min_age.value}
                                AND (
                                    CASE 
                                        WHEN ${inputs.min_age.value} <> 0 
                                        AND ${inputs.max_age.value} = 120
                                        THEN 119
                                        ELSE ${inputs.max_age.value}
                                    END
                                    )
        GROUP BY 
            ua.SMD
    ),
    -- Largest remainder (Hamilton) rounding: every SMD gets the whole part of its
    -- average, then the SMDs with the largest remainders get one more until the SMDs
    -- add up to the rounded average for the whole ANC. With one prior year nothing changes.
    prior_ranked AS (
        SELECT
            SMD,
            sum_all // n AS whole,
            ROW_NUMBER() OVER (ORDER BY sum_all % n DESC, sum_all DESC, SMD) AS rn,
            (ROUND(SUM(sum_all) OVER () / n) - SUM(sum_all // n) OVER ())::BIGINT AS leftover
        FROM prior_sum, compare
    ),
    prior_period AS MATERIALIZED (
        SELECT
            SMD,
            whole + CASE WHEN rn <= leftover THEN 1 ELSE 0 END AS sum_count
        FROM prior_ranked
    ),
    prior_date_info AS MATERIALIZED (
        SELECT
            (SELECT start_date FROM date_info) - (SELECT interval_offset FROM offset_period) AS prior_start_date,
            (SELECT end_date   FROM date_info) - (SELECT interval_offset FROM offset_period) AS prior_end_date
    ),
    prior_date_label AS MATERIALIZED (
        SELECT
            CASE
                -- No comparison possible: don't name dates that aren't being compared
                WHEN (SELECT n FROM compare) = 1 AND (SELECT compare_problem FROM offset_period) IS NOT NULL
                THEN 'Prior Period'
                -- Averages → "'23⁃'25 Avg", "'23⁃'25 YTD Avg", or "Prior 3-Year Avg"
                WHEN (SELECT n FROM compare) > 1 THEN
                    CASE
                        WHEN (SELECT compare_problem FROM offset_period) IS NULL
                         AND (SELECT date_range_label FROM date_info) NOT LIKE '%/%'
                        THEN '''' || RIGHT((EXTRACT(YEAR FROM prior_start_date) + 1 - (SELECT n FROM compare))::INT::VARCHAR, 2)
                            || '⁃''' || RIGHT(EXTRACT(YEAR FROM prior_start_date)::INT::VARCHAR, 2)
                            || CASE WHEN (SELECT date_range_label FROM date_info) LIKE '%YTD' THEN ' YTD Avg' ELSE ' Avg' END
                        ELSE 'Prior ' || (SELECT n FROM compare)::VARCHAR || '-Year Avg'
                    END
                -- Full calendar year → "YYYY"
                WHEN prior_start_date = DATE_TRUNC('year', prior_start_date)
                AND prior_end_date   = DATE_TRUNC('year', prior_start_date) + INTERVAL '1 year'
                THEN EXTRACT(YEAR FROM prior_start_date)::VARCHAR
                -- Prior YTD → "YYYY YTD"
                WHEN (SELECT start_date FROM date_info) = DATE_TRUNC('year', (SELECT MAX(LAST_RECORD) FROM crashes.crashes)::DATE)
                AND '${inputs.date_range.end}'::DATE = (SELECT end_date FROM date_info) - INTERVAL '1 day'
                THEN EXTRACT(YEAR FROM prior_end_date)::VARCHAR || ' YTD'
                -- Default formatted range
                ELSE
                    strftime(prior_start_date, '%m/%d/%y')
                    || '-'
                    || strftime(prior_end_date - INTERVAL '1 day', '%m/%d/%y')
            END AS prior_date_range_label
        FROM prior_date_info
    ),
    totals AS (
        SELECT 
            SUM(COALESCE(cp.sum_count, 0)) AS current_period_total,
            SUM(pp.sum_count) AS prior_period_total
        FROM 
            unique_smd mas
        LEFT JOIN current_period cp ON mas.SMD = cp.SMD
        LEFT JOIN prior_period pp ON mas.SMD = pp.SMD
    )
SELECT 
    mas.SMD,
    '/smd/' || mas.SMD AS link,
    COALESCE(cp.sum_count, 0) AS current_period_sum, 
    pp.sum_count AS prior_period_sum,      -- empty when compare_problem is set
    COALESCE(cp.sum_count, 0) - pp.sum_count AS difference,
    CASE 
        WHEN COALESCE(cp.sum_count, 0) = 0 THEN NULL
        WHEN COALESCE(pp.sum_count, 0) != 0 THEN 
            ((COALESCE(cp.sum_count, 0) - COALESCE(pp.sum_count, 0)) / COALESCE(pp.sum_count, 0))
        WHEN COALESCE(pp.sum_count, 0) != 0 AND COALESCE(cp.sum_count, 0) = 0 THEN -1
        ELSE NULL 
    END AS percentage_change,
    (SELECT date_range_label FROM date_info) AS current_period_range,
    -- Table column title: "2026 YTD" shortens to "'26 YTD" next to an average
    (SELECT CASE WHEN n > 1 AND date_range_label NOT LIKE '%/%'
                 THEN '''' || SUBSTR(date_range_label, 3)
                 ELSE date_range_label END
     FROM date_info, compare) AS current_period_title,
    (SELECT compare_problem FROM offset_period) AS compare_problem,
    (SELECT prior_date_range_label FROM prior_date_label) AS prior_period_range,
    CASE 
        WHEN totals.prior_period_total != 0 THEN (
            (totals.current_period_total - totals.prior_period_total) / totals.prior_period_total
        )
        ELSE NULL
    END AS total_percentage_change
FROM unique_smd mas
LEFT JOIN current_period cp ON mas.SMD = cp.SMD
LEFT JOIN prior_period pp ON mas.SMD = pp.SMD
CROSS JOIN totals;
```

```sql mode_severity_selection
WITH
  -- 1. Get the total number of unique modes in the entire table
  total_modes_cte AS (
    SELECT
      COUNT(DISTINCT MODE) AS total_mode_count
    FROM
      crashes.crashes
  ),
  -- 2. Aggregate the modes, applying pluralization before aggregating
  mode_agg_cte AS (
    SELECT
      STRING_AGG(
        DISTINCT CASE
          -- If the mode ends with '*', insert 's' before it
          WHEN MODE LIKE '%*' THEN REPLACE(MODE, '*', 's*')
          -- Otherwise, just append 's'
          ELSE MODE || 's'
        END,
        ', '
        ORDER BY
          MODE ASC
      ) AS mode_list,
      COUNT(DISTINCT MODE) AS mode_count
    FROM
      crashes.crashes
    WHERE
      MODE IN ${inputs.multi_mode_dd.value}
  ),
  -- 3. Aggregate severities based on the INTERSECTION of both inputs
  severity_agg_cte AS (
    SELECT
        COUNT(DISTINCT SEVERITY) AS severity_count,
        CASE
        WHEN COUNT(DISTINCT SEVERITY) = 0 THEN ' '
        WHEN BOOL_AND(SEVERITY IN ('Fatal')) THEN 'Fatalities'
        WHEN BOOL_AND(SEVERITY IN ('Major', 'Fatal')) AND COUNT(DISTINCT SEVERITY) = 2 THEN 'Major Injuries and Fatalities'
        WHEN BOOL_AND(SEVERITY IN ('Minor', 'Major')) AND COUNT(DISTINCT SEVERITY) = 2 THEN 'Minor and Major Injuries'
        WHEN BOOL_AND(SEVERITY IN ('Minor', 'Major', 'Fatal')) AND COUNT(DISTINCT SEVERITY) = 3 THEN 'Minor and Major Injuries, Fatalities'
        ELSE STRING_AGG(
            DISTINCT CASE
            WHEN SEVERITY = 'Fatal' THEN 'Fatalities'
            WHEN SEVERITY = 'Major' THEN 'Major Injuries'
            WHEN SEVERITY = 'Minor' THEN 'Minor Injuries'
            END,
            ', '
            ORDER BY
            CASE SEVERITY
                WHEN 'Minor' THEN 1
                WHEN 'Major' THEN 2
                WHEN 'Fatal' THEN 3
            END
        )
        END AS severity_list
    FROM
        crashes.crashes
    WHERE
        MODE IN ${inputs.multi_mode_dd.value}
        AND SEVERITY IN ${inputs.multi_severity.value}
    )
-- 4. Combine results and apply final formatting logic to each column
SELECT
  CASE
    WHEN mode_count = 0 THEN ' '
    WHEN mode_count = total_mode_count THEN 'All Road Users'
    WHEN mode_count = 1 THEN mode_list
    WHEN mode_count = 2 THEN REPLACE(mode_list, ', ', ' and ')
    ELSE REGEXP_REPLACE(mode_list, ',([^,]+)$', ', and \\1')
  END AS MODE_SELECTION,
  CASE
    WHEN severity_count = 0 THEN ' '
    WHEN severity_count = 1 THEN severity_list
    WHEN severity_count = 2 THEN REPLACE(severity_list, ', ', ' and ')
    ELSE REGEXP_REPLACE(severity_list, ',([^,]+)$', ', and \\1')
    END AS SEVERITY_SELECTION
FROM
  mode_agg_cte,
  severity_agg_cte,
  total_modes_cte;
```

<DateRangePicker
name="date_range"
start="2017-01-01"
end={last_record?.[0]?.end_date}
presetRanges={['Last 7 Days', 'Last 30 Days', 'Last 90 Days', 'Last 6 Months', 'Last 12 Months', 'Month to Date', 'Last Month', 'Year to Date', 'Last Year']}
description="By default, there is a two-day lag after the latest update"
/>

<Dropdown name="compare_years" title="Compare To" defaultValue="1" description="Compares the selected dates with the same dates in earlier years.">
    <DropdownOption value="1" valueLabel="Prior Year to Date"/>
    <DropdownOption value="3" valueLabel="Prior 3-Year to Date Avg"/>
    <DropdownOption value="5" valueLabel="Prior 5-Year to Date Avg"/>
</Dropdown>

<Dropdown
data={unique_severity}
name="multi_severity"
value="SEVERITY"
title="Severity"
multiple={true}
defaultValue={
    (() => {
    const today = new Date();
    const day = today.getDate();
    const notInFirstWeek = (day > 9);
    const noMajorFatal = (has_fatal[0].f_count === 0 && has_major[0].m_count === 0);
    const shouldIncludeMinor = notInFirstWeek && noMajorFatal;
    return shouldIncludeMinor
      ? ['Fatal', 'Major', 'Minor']
      : ['Fatal', 'Major'];
    })()
}
/>

<Dropdown
    data={unique_mode} 
    name=multi_mode_dd
    value=MODE
    title="Road User"
    multiple=true
    selectAllByDefault=true
    description="*Limited historical coverage"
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

<Grid cols=2>
    <Group>
        <div style="font-size: 14px;">
            <b>{mode_severity_selection[0].SEVERITY_SELECTION} for {mode_severity_selection[0].MODE_SELECTION} by SMD within ANC {params.ANC} ({`${period_comp_smd[0].current_period_range}`})</b>
        </div>
        <!--
        <Note>
            Select an SMD to zoom in and see more details about the crashes within it.
        </Note>
        -->
        <BaseMap
            height=500
            startingZoom=14
            basemap={`https://basemaps.cartocdn.com/light_all/{z}/{x}/{y}.png?key=${import.meta.env.VITE_CARTO_KEY}`}
            attribution='© <a href="https://carto.com/attributions">CARTO</a>, © <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a>'
        >
        <Areas data={unique_hin} geoJsonUrl='https://raw.githubusercontent.com/rafaelmorenoco/Crash-Injury-Dashboard-Frontend/main/static/High_Injury_Network.geojson' geoId=GIS_ID areaCol=GIS_ID borderColor=#9d00ff color=#1C00ff00 ignoreZoom=true borderWidth=1.5
            tooltip={[
                {id: 'ROUTENAME'}
            ]}
        />
        <Areas data={smd_map} height=650 startingZoom=13 geoJsonUrl='https://raw.githubusercontent.com/rafaelmorenoco/Crash-Injury-Dashboard-Frontend/main/static/smd_2023.geojson' geoId=SMD areaCol=SMD value=count min=0 borderWidth=1.5 borderColor='#A9A9A9'
        />
        </BaseMap>
        <Note>
            The purple lines represent DC's High Injury Network
        </Note>
    </Group>
    <Group>
        {#if period_comp_smd[0].compare_problem}
        <Alert status=warning>
            {period_comp_smd[0].compare_problem}
        </Alert>
        {/if}
        <DataTable data={period_comp_smd} sort="current_period_sum desc" title="Year Over Year Comparison of {mode_severity_selection[0].SEVERITY_SELECTION} for {mode_severity_selection[0].MODE_SELECTION} by SMD within ANC {params.ANC}" wrapTitles=true rowShading=true totalRow=true >
            <Column id=SMD title="SMD" totalAgg={`ANC ${unique_anc[0].ANC} Total`}/>
            <Column id=current_period_sum title={`${period_comp_smd[0].current_period_title}`} />
            <Column id=prior_period_sum totalAgg={period_comp_smd[0].compare_problem ? '-' : 'sum'} title={`${period_comp_smd[0].prior_period_range}`} description={inputs.compare_years.value === '1' ? undefined : 'Average counts are rounded using the largest remainder (Hamilton) method, so the SMDs add up to the ANC total.'} />
            <Column id=difference title="Diff" contentType=delta downIsGood=True totalAgg={period_comp_smd[0].compare_problem ? '-' : 'sum'} />
            <Column id=percentage_change fmt='pct0' title="% Diff" totalAgg={period_comp_smd[0].compare_problem ? '-' : period_comp_smd[0].total_percentage_change} totalFmt={period_comp_smd[0].compare_problem ? '@' : 'pct0'}/> 
        </DataTable>
    </Group>
</Grid>

<Note>
    The latest crash record in the dataset is from <Value data={last_record} column="latest_record"/> and the data was last updated on <Value data={last_record} column="latest_update"/> hrs. This lag factors into prior period comparisons.
</Note>