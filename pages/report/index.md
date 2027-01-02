---
title: Fatalities and Major Injuries Rundown
queries:
   - last_record: last_record.sql
   - year_end: year_end.sql
   - age_range: age_range.sql
   - has_fatal: has_fatal.sql
   - has_major: has_major.sql
sidebar_link: false
---
{#if year_end[0].show_heading}
  <span style="font-size: 1.4rem; font-weight: 700;">
    {year_end[0].year} Year-End (Preliminary)
  </span>
  <Note>
    Some crash reports arrive late, so these numbers may still change.
  </Note>
{/if}
 
{#if yoy_shown.length}
<ul class="markdown">
  {#if yoy_shown[0].is_first_week}
    <li>
      In {yoy_shown[0].current_year} there were {yoy_shown[0].current_year_sum}
      <strong>{yoy_shown[0].injury_name}</strong> among all road users,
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
      <strong>{yoy_shown[0].injury_name}</strong> among all road users in {yoy_shown[0].current_year},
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
  {#if yoy_shown[1].is_first_week}
    <li>
      In {yoy_shown[1].current_year} there were {yoy_shown[1].current_year_sum}
      <strong>{yoy_shown[1].injury_name}</strong> among all road users,
      {yoy_shown[1].difference} {yoy_shown[1].difference_text}
      (<Delta
        data={yoy_shown}
        row=1
        column="percentage_change"
        fmt="0%;-0%;0%"
        downIsGood={true}
      />)
      compared to {yoy_shown[1].compared_to}.
    </li>
  {:else}
    <li>
      As of {yoy_shown[1].max_report_date_formatted} there {yoy_shown[1].has_have} been {yoy_shown[1].current_year_sum}
      <strong>{yoy_shown[1].injury_name}</strong> among all road users in {yoy_shown[1].current_year},
      {yoy_shown[1].difference} {yoy_shown[1].difference_text}
      (<Delta
        data={yoy_shown}
        row=1
        column="percentage_change"
        fmt="0%;-0%;0%"
        downIsGood={true}
      />)
      compared to {yoy_shown[1].compared_to}.
    </li>
  {/if}
</ul>
{/if}

```sql unique_wards
select 
    NAME,
    WARD_ID
from wards.wards_2022
group by all
```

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

```sql unique_hin
select 
    GIS_ID,
    ROUTENAME
from hin.hin
group by all
```

```sql period_comp_fatal
-- Compares the selected dates with the same dates in earlier years. compare_years:
-- 1 = the prior year, 3 or 5 = the average of the prior 3 or 5 years.
-- MATERIALIZED makes DuckDB work out the dates once instead of at every mention (much faster).
WITH 
    compare AS MATERIALIZED (
        SELECT '${inputs.compare_years.value}'::INT AS n
    ),
    report_date_range AS MATERIALIZED (
        SELECT
        '${inputs.date_range.end}'::DATE + INTERVAL '1 day' AS end_date,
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
        -- would overlap, and every year inside the data (fatality records start in 2014).
        CASE
            WHEN (SELECT n FROM compare) = 1 THEN
                CASE WHEN end_date > start_date + INTERVAL '5 year'
                     THEN 'Comparisons need a date range of 5 years or less. Choose a shorter date range.' END
            WHEN end_date > start_date + INTERVAL '1 year'
                THEN 'Averages need a date range of one year or less. Choose other dates or a different comparison.'
            WHEN start_date - TO_YEARS((SELECT n FROM compare)) < DATE '2014-01-01'
                THEN 'There is not enough history for this average. Fatality records start in 2014. Choose other dates or a different comparison.'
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
    groups AS (
        SELECT DISTINCT MODE
        FROM crashes.crashes
        WHERE WARD IN ${inputs.ward_selection.value}
          AND MODE <> 'Other'
    ),
    current_period AS MATERIALIZED (
        SELECT 
            MODE,
            SUM(COUNT) AS sum_count
        FROM crashes.crashes
        WHERE 
            SEVERITY = 'Fatal'
            AND WARD IN ${inputs.ward_selection.value}
            AND MODE IN (SELECT MODE FROM groups)
            AND REPORTDATE >= (SELECT start_date FROM date_info)
            AND REPORTDATE <  (SELECT end_date   FROM date_info)
            AND AGE BETWEEN ${inputs.min_age.value}
                        AND (
                            CASE 
                                WHEN ${inputs.min_age.value} <> 0 
                                 AND ${inputs.max_age.value} = 120
                                THEN 119
                                ELSE ${inputs.max_age.value}
                            END
                        )
        GROUP BY MODE
    ),
    -- People in all the earlier periods combined
    prior_sum AS (
        SELECT 
            g.MODE,
            COALESCE(SUM(c.COUNT), 0)::BIGINT AS sum_all
        FROM groups g
        CROSS JOIN prior_windows pw
        LEFT JOIN crashes.crashes c
            ON c.MODE = g.MODE
            AND c.SEVERITY = 'Fatal'
            AND c.WARD IN ${inputs.ward_selection.value}
            AND c.REPORTDATE >= pw.window_start
            AND c.REPORTDATE <  pw.window_end
            AND c.AGE BETWEEN ${inputs.min_age.value}
                        AND (
                            CASE 
                                WHEN ${inputs.min_age.value} <> 0 
                                 AND ${inputs.max_age.value} = 120
                                THEN 119
                                ELSE ${inputs.max_age.value}
                            END
                        )
        GROUP BY g.MODE
    ),
    -- Largest remainder (Hamilton) rounding: every row gets the whole part of its
    -- average, then the rows with the largest remainders get one more until the rows
    -- add up to the rounded total. With one prior year nothing changes.
    -- Bicyclist is queued last, so it gets a unit only if unavoidable.
    prior_ranked AS (
        SELECT
            MODE,
            sum_all // n AS whole,
            ROW_NUMBER() OVER (ORDER BY (MODE = 'Bicyclist'), sum_all % n DESC, sum_all DESC, MODE) AS rn,
            (ROUND(SUM(sum_all) OVER () / n) - SUM(sum_all // n) OVER ())::BIGINT AS leftover
        FROM prior_sum, compare
    ),
    prior_period AS MATERIALIZED (
        SELECT
            MODE,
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
            (SELECT SUM(sum_count) FROM current_period) AS current_period_total,
            (SELECT SUM(sum_count) FROM prior_period)   AS prior_period_total
    )
SELECT
    g.MODE,
    COALESCE(cp.sum_count, 0) AS current_period_sum,
    pp.sum_count AS prior_period_sum,      -- empty when compare_problem is set
    COALESCE(cp.sum_count, 0) - pp.sum_count AS difference,
    CASE
        WHEN COALESCE(cp.sum_count, 0) = 0 OR COALESCE(pp.sum_count, 0) = 0 THEN NULL
        ELSE (cp.sum_count - pp.sum_count) / pp.sum_count
    END AS percentage_change,
    -- Column titles: "2026 YTD" shortens to "'26 YTD" next to an average
    (SELECT CASE WHEN n > 1 AND date_range_label NOT LIKE '%/%'
                 THEN '''' || SUBSTR(date_range_label, 3)
                 ELSE date_range_label END
     FROM date_info, compare) AS current_period_title,
    (SELECT prior_date_range_label FROM prior_date_label) AS prior_period_range,
    (SELECT compare_problem FROM offset_period) AS compare_problem,
    CASE
        WHEN COALESCE(current_period_total, 0) = 0 OR COALESCE(prior_period_total, 0) = 0 THEN NULL
        ELSE (current_period_total - prior_period_total) / prior_period_total
    END AS total_percentage_change
FROM groups g
LEFT JOIN current_period cp USING (MODE)
LEFT JOIN prior_period   pp USING (MODE)
CROSS JOIN totals
```

```sql barchart_fatal
-- Same numbers as the table above the chart. No second bar when there is no comparison.
-- MATERIALIZED is needed: without it the browser database fails on this query.
WITH comparison AS MATERIALIZED (
    SELECT * FROM ${period_comp_fatal}
)
SELECT MODE, 1 AS bar_order, current_period_title AS period_range, current_period_sum AS period_sum, current_period_sum AS segment_size
FROM comparison
UNION ALL
SELECT MODE, 2 AS bar_order, prior_period_range AS period_range, prior_period_sum AS period_sum, current_period_sum AS segment_size
FROM comparison
WHERE compare_problem IS NULL
ORDER BY bar_order, segment_size DESC, MODE
```

```sql period_comp_major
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
            WHEN '${inputs.date_range_mi.end}'::DATE 
                >= (SELECT MAX(LAST_RECORD) FROM crashes.crashes)::DATE
            THEN (SELECT MAX(LAST_RECORD) FROM crashes.crashes)::DATE + INTERVAL '1 day'
            ELSE '${inputs.date_range_mi.end}'::DATE + INTERVAL '1 day'
        END   AS end_date,
        '${inputs.date_range_mi.start}'::DATE AS start_date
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
                AND '${inputs.date_range_mi.end}'::DATE = end_date - INTERVAL '1 day'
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
    groups AS (
        SELECT DISTINCT MODE
        FROM crashes.crashes
        WHERE WARD IN ${inputs.ward_selection.value}
    ),
    current_period AS MATERIALIZED (
        SELECT 
            MODE,
            SUM(COUNT) AS sum_count
        FROM crashes.crashes
        WHERE 
            SEVERITY = 'Major'
            AND WARD IN ${inputs.ward_selection.value}
            AND MODE IN (SELECT MODE FROM groups)
            AND REPORTDATE >= (SELECT start_date FROM date_info)
            AND REPORTDATE <  (SELECT end_date   FROM date_info)
            AND AGE BETWEEN ${inputs.min_age.value}
                        AND (
                            CASE 
                                WHEN ${inputs.min_age.value} <> 0 
                                 AND ${inputs.max_age.value} = 120
                                THEN 119
                                ELSE ${inputs.max_age.value}
                            END
                        )
        GROUP BY MODE
    ),
    -- People in all the earlier periods combined
    prior_sum AS (
        SELECT 
            g.MODE,
            COALESCE(SUM(c.COUNT), 0)::BIGINT AS sum_all
        FROM groups g
        CROSS JOIN prior_windows pw
        LEFT JOIN crashes.crashes c
            ON c.MODE = g.MODE
            AND c.SEVERITY = 'Major'
            AND c.WARD IN ${inputs.ward_selection.value}
            AND c.REPORTDATE >= pw.window_start
            AND c.REPORTDATE <  pw.window_end
            AND c.AGE BETWEEN ${inputs.min_age.value}
                        AND (
                            CASE 
                                WHEN ${inputs.min_age.value} <> 0 
                                 AND ${inputs.max_age.value} = 120
                                THEN 119
                                ELSE ${inputs.max_age.value}
                            END
                        )
        GROUP BY g.MODE
    ),
    -- Largest remainder (Hamilton) rounding: every row gets the whole part of its
    -- average, then the rows with the largest remainders get one more until the rows
    -- add up to the rounded total. With one prior year nothing changes.
    -- Bicyclist is queued last, so it gets a unit only if unavoidable.
    prior_ranked AS (
        SELECT
            MODE,
            sum_all // n AS whole,
            ROW_NUMBER() OVER (ORDER BY (MODE = 'Bicyclist'), sum_all % n DESC, sum_all DESC, MODE) AS rn,
            (ROUND(SUM(sum_all) OVER () / n) - SUM(sum_all // n) OVER ())::BIGINT AS leftover
        FROM prior_sum, compare
    ),
    prior_period AS MATERIALIZED (
        SELECT
            MODE,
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
                AND '${inputs.date_range_mi.end}'::DATE = (SELECT end_date FROM date_info) - INTERVAL '1 day'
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
            (SELECT SUM(sum_count) FROM current_period) AS current_period_total,
            (SELECT SUM(sum_count) FROM prior_period)   AS prior_period_total
    )
SELECT
    g.MODE,
    COALESCE(cp.sum_count, 0) AS current_period_sum,
    pp.sum_count AS prior_period_sum,      -- empty when compare_problem is set
    COALESCE(cp.sum_count, 0) - pp.sum_count AS difference,
    CASE
        WHEN COALESCE(cp.sum_count, 0) = 0 OR COALESCE(pp.sum_count, 0) = 0 THEN NULL
        ELSE (cp.sum_count - pp.sum_count) / pp.sum_count
    END AS percentage_change,
    -- Column titles: "2026 YTD" shortens to "'26 YTD" next to an average
    (SELECT CASE WHEN n > 1 AND date_range_label NOT LIKE '%/%'
                 THEN '''' || SUBSTR(date_range_label, 3)
                 ELSE date_range_label END
     FROM date_info, compare) AS current_period_title,
    (SELECT prior_date_range_label FROM prior_date_label) AS prior_period_range,
    (SELECT compare_problem FROM offset_period) AS compare_problem,
    CASE
        WHEN COALESCE(current_period_total, 0) = 0 OR COALESCE(prior_period_total, 0) = 0 THEN NULL
        ELSE (current_period_total - prior_period_total) / prior_period_total
    END AS total_percentage_change
FROM groups g
LEFT JOIN current_period cp USING (MODE)
LEFT JOIN prior_period   pp USING (MODE)
CROSS JOIN totals
```

```sql barchart_major
-- Same numbers as the table above the chart. No second bar when there is no comparison.
-- MATERIALIZED is needed: without it the browser database fails on this query.
WITH comparison AS MATERIALIZED (
    SELECT * FROM ${period_comp_major}
)
SELECT MODE, 1 AS bar_order, current_period_title AS period_range, current_period_sum AS period_sum, current_period_sum AS segment_size
FROM comparison
UNION ALL
SELECT MODE, 2 AS bar_order, prior_period_range AS period_range, prior_period_sum AS period_sum, current_period_sum AS segment_size
FROM comparison
WHERE compare_problem IS NULL
ORDER BY bar_order, segment_size DESC, MODE
```

```sql yoy_text
-- The sentences at the top: year to date, one row for Fatal and one for Major.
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
                    THEN LEAST(DATE_TRUNC('year', CURRENT_DATE), last_record + CASE WHEN s.SEVERITY = 'Fatal' THEN INTERVAL '2 day' ELSE INTERVAL '1 day' END)
                    -- Fatalities run one day past the last record, like the date picker,
                    -- unless the last record is already yesterday's
                    WHEN s.SEVERITY = 'Fatal' AND last_record < CURRENT_DATE - 1
                    THEN last_record + INTERVAL '2 day'
                    ELSE last_record + INTERVAL '1 day'
                END AS end_excl
            FROM (VALUES ('Fatal'), ('Major')) s(SEVERITY), last_day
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

<!--
echartsOptions={{animation: false}}
-->

<Dropdown name="compare_years" title="Compare To" defaultValue="1" description="Compares the selected dates with the same dates in earlier years.">
    <DropdownOption value="1" valueLabel="Prior Year to Date"/>
    <DropdownOption value="3" valueLabel="Prior 3-Year to Date Avg"/>
    <DropdownOption value="5" valueLabel="Prior 5-Year to Date Avg"/>
</Dropdown>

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

<Dropdown
    data={unique_wards} 
    name=ward_selection
    value=WARD_ID
    title="Wards"
    multiple=true
    selectAllByDefault=true
/>

<script>
  // Keep the last sentences on screen while a new comparison loads
  let yoy_shown = [];
  $: if (yoy_text?.[1]?.compared_to) yoy_shown = Array.from(yoy_text);

  let isDesktop = false;

  onMount(() => {
    isDesktop = window.innerWidth >= 768;
    const handleResize = () => { isDesktop = window.innerWidth >= 768; };
    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
  });
</script>

<Grid cols=2>

  <!-- Column 1: Fatalities (YTD vs prior YTD) -->
  <Group>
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
      noDataThisYear={has_fatal[0].f_count === 0 && has_major[0].m_count === 0}
      title="Fatalities Date Range"
      description="By default, there is a two-day lag after the latest update"
    />
    {#if period_comp_fatal[0].compare_problem}
    <Alert status=warning>
        {period_comp_fatal[0].compare_problem}
    </Alert>
    {/if}
    <DataTable data={period_comp_fatal} totalRow sort="current_period_sum desc" wrapTitles rowShading title="Fatalities:">
      <Column id="MODE" title="Road User" description="*Limited historical coverage" wrap=true totalAgg="Total"/>
      <Column id="current_period_sum" title={`${period_comp_fatal[0].current_period_title}`}/>
      <Column id="prior_period_sum" title={`${period_comp_fatal[0].prior_period_range}`} totalAgg={period_comp_fatal[0].compare_problem ? '-' : 'sum'} description={inputs.compare_years.value === '1' ? undefined : 'Average counts are rounded using largest remainder (Hamilton) method to simplify reporting.'}/>
      <Column id="difference" contentType="delta" downIsGood title="Diff" totalAgg={period_comp_fatal[0].compare_problem ? '-' : 'sum'}/>
      <Column id="percentage_change" fmt="pct0" title="% Diff" totalAgg={period_comp_fatal[0].compare_problem ? '-' : period_comp_fatal[0].total_percentage_change} totalFmt={period_comp_fatal[0].compare_problem ? '@' : 'pct0'}/>
    </DataTable>

    <Note>
        *Motorcyclist and Scooterist: fatalities cover all years, while injury data is newer. Scooterist injuries are available from 2021 onward, and Motorcyclist pre-2021 injury coverage is being verified.
    </Note>

    <div style="font-size: 14px;">
      <b>Percentage Breakdown:</b>
    </div>
    {#if isDesktop}
      <BarChart 
        data={barchart_fatal}
        sort=false
        chartAreaHeight=80
        x=period_range
        y=period_sum
        xLabelWrap={true}
        swapXY=true
        yFmt=pct0
        series=MODE
        seriesColors={{
          "Driver":        '#2563EB',
          "Passenger":     '#38BDF8',
          "Pedestrian":    '#EC4899',
          "Bicyclist":     '#10B981',
          "Scooterist*":   '#34F5C5',
          "Motorcyclist*": '#D946EF',
          "Other":         '#94A3B8'
        }}
        labels={true}
        type=stacked100
        downloadableData=false
        downloadableImage=false
        leftPadding={10}
      /> 
      {:else}
        <BarChart 
          data={barchart_fatal}
          sort=false
          chartAreaHeight=120
          x=period_range
          y=period_sum
          xLabelWrap={true}
          swapXY=true
          yFmt=pct0
          series=MODE
          seriesColors={{
            "Driver":        '#2563EB',
            "Passenger":     '#38BDF8',
            "Pedestrian":    '#EC4899',
            "Bicyclist":     '#10B981',
            "Scooterist*":   '#34F5C5',
            "Motorcyclist*": '#D946EF',
            "Other":         '#94A3B8'
          }}
          labels={true}
          type=stacked100
          downloadableData=false
          downloadableImage=false
          leftPadding={10}
          echartsOptions={{
            legend: { type: 'plain', top: 0 },
            grid: { top: 65 }
          }}
        />
      {/if}

  </Group>

  <!-- Column 2: Major Injuries (YTD vs prior YTD) -->
  <Group>
      <DateRangePicker
        name="date_range_mi"
        start="2017-01-01"
        end={last_record?.[0]?.end_date}
        presetRanges={['Last 7 Days', 'Last 30 Days', 'Last 90 Days', 'Last 6 Months', 'Last 12 Months', 'Month to Date', 'Last Month', 'Year to Date', 'Last Year']}
        noDataThisYear={has_fatal[0].f_count === 0 && has_major[0].m_count === 0}
        title="Major Injuries Date Range"
        description="By default, there is a two-day lag after the latest update"
      />    
      {#if period_comp_major[0].compare_problem}
    <Alert status=warning>
        {period_comp_major[0].compare_problem}
    </Alert>
    {/if}
    <DataTable data={period_comp_major} totalRow sort="current_period_sum desc" wrapTitles rowShading title="Major Injuries:">
      <Column id="MODE" title="Road User" description="*Limited historical coverage" wrap=true totalAgg="Total"/>
      <Column id="current_period_sum" title={`${period_comp_major[0].current_period_title}`}/>
      <Column id="prior_period_sum" title={`${period_comp_major[0].prior_period_range}`} totalAgg={period_comp_major[0].compare_problem ? '-' : 'sum'} description={inputs.compare_years.value === '1' ? undefined : 'Average counts are rounded using largest remainder (Hamilton) method to simplify reporting.'}/>
      <Column id="difference" contentType="delta" downIsGood title="Diff" totalAgg={period_comp_major[0].compare_problem ? '-' : 'sum'}/>
      <Column id="percentage_change" fmt="pct0" title="% Diff" totalAgg={period_comp_major[0].compare_problem ? '-' : period_comp_major[0].total_percentage_change} totalFmt={period_comp_major[0].compare_problem ? '@' : 'pct0'}/>
    </DataTable>

    <Note>
         
         ‎
    </Note>

    <Note>
        "Other" applies to major injuries only.
    </Note>

    <div style="font-size: 14px;">
      <b>Percentage Breakdown:</b>
    </div>

    {#if isDesktop}
      <BarChart
        data={barchart_major}
        sort=false
        chartAreaHeight=80
        x=period_range
        y=period_sum
        xLabelWrap={true}
        swapXY=true
        yFmt=pct0
        series=MODE
        seriesColors={{
          "Driver":        '#2563EB',
          "Passenger":     '#38BDF8',
          "Pedestrian":    '#EC4899',
          "Bicyclist":     '#10B981',
          "Scooterist*":   '#34F5C5',
          "Motorcyclist*": '#D946EF',
          "Other":         '#94A3B8'
        }}
        labels={true}
        type=stacked100
        downloadableData=false
        downloadableImage=false
        leftPadding={10}
      />
      {:else}
        <BarChart
          data={barchart_major}
          sort=false
          chartAreaHeight=120
          x=period_range
          y=period_sum
          xLabelWrap={true}
          swapXY=true
          yFmt=pct0
          series=MODE
          seriesColors={{
            "Driver":        '#2563EB',
            "Passenger":     '#38BDF8',
            "Pedestrian":    '#EC4899',
            "Bicyclist":     '#10B981',
            "Scooterist*":   '#34F5C5',
            "Motorcyclist*": '#D946EF',
            "Other":         '#94A3B8'
          }}
          labels={true}
          type=stacked100
          downloadableData=false
          downloadableImage=false
          leftPadding={10}
          echartsOptions={{
            legend: { type: 'plain', top: 0 },
            grid: { top: 65 }
          }}
        />
      {/if}
  </Group>

</Grid>

<Note>
    The latest crash record in the dataset is from <Value data={last_record} column="latest_record"/> and the data was last updated on <Value data={last_record} column="latest_update"/> hrs. This lag factors into prior period comparisons.
</Note>