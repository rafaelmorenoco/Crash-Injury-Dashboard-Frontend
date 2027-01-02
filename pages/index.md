---
title: DC Vision Zero Traffic Fatalities and Injuries
queries:
   - last_record: last_record.sql
   - age_range: age_range.sql
   - has_fatal: has_fatal.sql
   - has_major: has_major.sql
---

<script>
    // Keep the last sentences on screen while a new comparison loads
    let yoy_shown = [];
    $: if (yoy_text?.[1]?.compared_to) yoy_shown = Array.from(yoy_text);
</script>

{#if yoy_shown.length}

- As of {yoy_shown[0].max_report_date_formatted} there {yoy_shown[0].has_have} been {yoy_shown[0].current_year_sum} {yoy_shown[0].injury_name} among all road users in {yoy_shown[0].current_year}, {yoy_shown[0].difference} {yoy_shown[0].difference_text} (<Delta data={yoy_shown} row=0 column="percentage_change" fmt="0%;-0%;0%" downIsGood=True neutralMin=-0.00 neutralMax=0.00/>) compared to {yoy_shown[0].compared_to}.
- As of {yoy_shown[1].max_report_date_formatted} there {yoy_shown[1].has_have} been {yoy_shown[1].current_year_sum} {yoy_shown[1].injury_name} among all road users in {yoy_shown[1].current_year}, {yoy_shown[1].difference} {yoy_shown[1].difference_text} (<Delta data={yoy_shown} row=1 column="percentage_change" fmt="0%;-0%;0%" downIsGood=True neutralMin=-0.00 neutralMax=0.00/>) compared to {yoy_shown[1].compared_to}.

{/if}

```sql yoy_text
-- The two sentences at the top: year to date, one row for Fatal and one for Major.
-- compare_years: 1 = the prior year, 3 or 5 = the average of the prior 3 or 5 years.
WITH 
    compare AS (
        SELECT '${inputs.compare_years.value}'::INT AS n
    ),
    date_range AS (
        SELECT
            CASE
                -- Jan 1–9: stay on the prior year, up to the last record
                WHEN EXTRACT(MONTH FROM CURRENT_DATE) = 1
                 AND EXTRACT(DAY   FROM CURRENT_DATE) <= 9
                THEN LEAST(DATE_TRUNC('year', CURRENT_DATE), MAX(LAST_RECORD)::DATE + INTERVAL '1 day')
                -- Otherwise: through the last record
                ELSE MAX(LAST_RECORD)::DATE + INTERVAL '1 day'
            END AS end_excl
        FROM crashes.crashes
    ),
    params AS (
        SELECT
            DATE_TRUNC('year', end_excl - INTERVAL '1 day') AS year_start,
            end_excl,
            EXTRACT(YEAR FROM end_excl - INTERVAL '1 day')::INT AS current_year
        FROM date_range
    ),
    -- k = 0 is this year, 1 to n are the years it is compared with
    windows AS (
        SELECT
            k,
            year_start - TO_YEARS(k) AS window_start,
            end_excl   - TO_YEARS(k) AS window_end
        FROM params, (SELECT UNNEST(RANGE(0, (SELECT n + 1 FROM compare)))::INT AS k)
    ),
    -- Only the severities in the sentences or in the filter, to keep this fast
    matched AS (
        SELECT c.SEVERITY, w.k, c.COUNT
        FROM (
            SELECT SEVERITY, REPORTDATE, COUNT
            FROM crashes.crashes
            WHERE (SEVERITY IN ('Fatal', 'Major') OR SEVERITY IN ${inputs.multi_severity.value})
              AND REPORTDATE >= (SELECT MIN(window_start) FROM windows)
        ) c
        JOIN windows w
            ON  c.REPORTDATE >= w.window_start
            AND c.REPORTDATE <  w.window_end
    ),
    counts AS (
        SELECT
            s.SEVERITY,
            s.SEVERITY IN ${inputs.multi_severity.value} AS in_table,
            COALESCE(SUM(m.COUNT) FILTER (WHERE m.k = 0), 0)::BIGINT AS current_year_sum,
            COALESCE(SUM(m.COUNT) FILTER (WHERE m.k > 0), 0)::BIGINT AS sum_all
        FROM (VALUES ('Fatal'), ('Major'), ('Minor')) s(SEVERITY)
        LEFT JOIN matched m ON m.SEVERITY = s.SEVERITY
        GROUP BY s.SEVERITY
    ),
    -- Round the average the same way as period_comp_severity, over the severities selected
    -- in the filter, so the sentences and the table show the same number
    ranked AS (
        SELECT
            *,
            sum_all // n AS whole,
            ROW_NUMBER() OVER (PARTITION BY in_table ORDER BY sum_all % n DESC, sum_all DESC, SEVERITY) AS rn,
            (ROUND(SUM(sum_all) OVER (PARTITION BY in_table) / n)
                - SUM(sum_all // n) OVER (PARTITION BY in_table))::BIGINT AS leftover
        FROM counts, compare
    ),
    rounded AS (
        SELECT
            SEVERITY,
            current_year_sum,
            CASE WHEN in_table THEN whole + CASE WHEN rn <= leftover THEN 1 ELSE 0 END
                 ELSE ROUND(sum_all / n)::BIGINT END AS prior_sum
        FROM ranked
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
    STRFTIME(end_excl - INTERVAL '1 day', '%m/%d/%y') AS max_report_date_formatted
FROM rounded, params, compare
WHERE SEVERITY IN ('Fatal', 'Major')
ORDER BY SEVERITY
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

```sql period_comp_mode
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
    groups AS (
        SELECT DISTINCT MODE
        FROM crashes.crashes
    ),
    current_period AS MATERIALIZED (
        SELECT 
            MODE,
            SUM(COUNT) AS sum_count
        FROM crashes.crashes
        WHERE 
            SEVERITY IN ${inputs.multi_severity.value} 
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
            AND c.SEVERITY IN ${inputs.multi_severity.value} 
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

```sql barchart_mode
-- Same numbers as the table above the chart. No second bar when there is no comparison.
-- MATERIALIZED is needed: without it the browser database fails on this query.
WITH comparison AS MATERIALIZED (
    SELECT * FROM ${period_comp_mode}
)
SELECT MODE, 1 AS bar_order, current_period_title AS period_range, current_period_sum AS period_sum, current_period_sum AS segment_size
FROM comparison
UNION ALL
SELECT MODE, 2 AS bar_order, prior_period_range AS period_range, prior_period_sum AS period_sum, current_period_sum AS segment_size
FROM comparison
WHERE compare_problem IS NULL
ORDER BY bar_order, segment_size DESC, MODE
```

```sql period_comp_severity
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
    groups AS (
        SELECT DISTINCT SEVERITY
        FROM crashes.crashes
        WHERE SEVERITY IN ${inputs.multi_severity.value}
    ),
    current_period AS MATERIALIZED (
        SELECT 
            SEVERITY,
            SUM(COUNT) AS sum_count
        FROM crashes.crashes
        WHERE 
            SEVERITY IN ${inputs.multi_severity.value} 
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
        GROUP BY SEVERITY
    ),
    -- People in all the earlier periods combined
    prior_sum AS (
        SELECT 
            g.SEVERITY,
            COALESCE(SUM(c.COUNT), 0)::BIGINT AS sum_all
        FROM groups g
        CROSS JOIN prior_windows pw
        LEFT JOIN crashes.crashes c
            ON c.SEVERITY = g.SEVERITY
            AND c.SEVERITY IN ${inputs.multi_severity.value} 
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
        GROUP BY g.SEVERITY
    ),
    -- Largest remainder (Hamilton) rounding: every row gets the whole part of its
    -- average, then the rows with the largest remainders get one more until the rows
    -- add up to the rounded total. With one prior year nothing changes.
    prior_ranked AS (
        SELECT
            SEVERITY,
            sum_all // n AS whole,
            ROW_NUMBER() OVER (ORDER BY sum_all % n DESC, sum_all DESC, SEVERITY) AS rn,
            (ROUND(SUM(sum_all) OVER () / n) - SUM(sum_all // n) OVER ())::BIGINT AS leftover
        FROM prior_sum, compare
    ),
    prior_period AS MATERIALIZED (
        SELECT
            SEVERITY,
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
    g.SEVERITY,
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
LEFT JOIN current_period cp USING (SEVERITY)
LEFT JOIN prior_period   pp USING (SEVERITY)
CROSS JOIN totals
```

```sql barchart_severity
-- Same numbers as the table above the chart. No second bar when there is no comparison.
-- MATERIALIZED is needed: without it the browser database fails on this query.
WITH comparison AS MATERIALIZED (
    SELECT * FROM ${period_comp_severity}
)
SELECT SEVERITY, 1 AS bar_order, current_period_title AS period_range, current_period_sum AS period_sum, current_period_sum AS segment_size
FROM comparison
UNION ALL
SELECT SEVERITY, 2 AS bar_order, prior_period_range AS period_range, prior_period_sum AS period_sum, current_period_sum AS segment_size
FROM comparison
WHERE compare_problem IS NULL
ORDER BY bar_order, segment_size DESC, SEVERITY
```

```sql severity_selection
  -- 1. Aggregate severities based on the INTERSECTION of inputs
WITH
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
        SEVERITY IN ${inputs.multi_severity.value}
    )
-- 2. Final formatting for SEVERITY_SELECTION
SELECT
  CASE
    WHEN severity_count = 0 THEN ' '
    WHEN severity_count = 1 THEN severity_list
    WHEN severity_count = 2 THEN REPLACE(severity_list, ', ', ' and ')
    ELSE REGEXP_REPLACE(severity_list, ',([^,]+)$', ', and \\1')
    END AS SEVERITY_SELECTION
FROM
  severity_agg_cte
```

<!--
echartsOptions={{animation: false}}
-->

<DateRangePicker
name="date_range"
start="2017-01-01"
end={last_record?.[0]?.end_date}
presetRanges={['Last 7 Days', 'Last 30 Days', 'Last 90 Days', 'Last 6 Months', 'Last 12 Months', 'Month to Date', 'Last Month', 'Year to Date', 'Last Year']}
description="By default, there is a two-day lag after the latest update"
/> 

<Dropdown name="compare_years" title="Compare To" defaultValue="5" description="Compares the selected dates with the same dates in earlier years.">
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

{#if period_comp_mode[0].compare_problem}
<Alert status=warning>
    {period_comp_mode[0].compare_problem}
</Alert>
{/if}

<Grid cols=2>

  <!-- Column 1: Mode -->
  <Group>
    <DataTable data={period_comp_mode} totalRow sort="current_period_sum desc" wrapTitles rowShading title="Year Over Year Comparison of {`${severity_selection[0].SEVERITY_SELECTION}`} by Road User">
      <Column id="MODE" title="Road User" description="*Limited historical coverage" wrap=true totalAgg="Total"/>
      <Column id=current_period_sum title={`${period_comp_mode[0].current_period_title}`}/>
      <Column id=prior_period_sum title={`${period_comp_mode[0].prior_period_range}`} totalAgg={period_comp_mode[0].compare_problem ? '-' : 'sum'} description={inputs.compare_years.value === '1' ? undefined : 'Average counts are rounded using largest remainder (Hamilton) method to simplify reporting.'}/>
      <Column id=difference contentType=delta downIsGood=True title="Diff" totalAgg={period_comp_mode[0].compare_problem ? '-' : 'sum'}/>
      <Column id=percentage_change fmt=pct0 title="% Diff" totalAgg={period_comp_mode[0].compare_problem ? '-' : period_comp_mode[0].total_percentage_change} totalFmt={period_comp_mode[0].compare_problem ? '@' : 'pct0'}/>
    </DataTable>

    <div style="font-size: 14px;">
      <b>Percentage Breakdown of {`${severity_selection[0].SEVERITY_SELECTION}`} by Road User</b>
    </div>

    <BarChart 
      data={barchart_mode}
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
  </Group>

  <!-- Column 2: Severity -->
  <Group>
    <DataTable data={period_comp_severity} totalRow=true sort="current_period_sum desc" wrapTitles=true rowShading=true title="Year Over Year Comparison of {`${severity_selection[0].SEVERITY_SELECTION}`} for All Road Users">
      <Column id=SEVERITY title=Severity wrap=true totalAgg="Total"/>
      <Column id=current_period_sum title={`${period_comp_severity[0].current_period_title}`}/>
      <Column id=prior_period_sum title={`${period_comp_severity[0].prior_period_range}`} totalAgg={period_comp_severity[0].compare_problem ? '-' : 'sum'} description={inputs.compare_years.value === '1' ? undefined : 'Average counts are rounded using largest remainder (Hamilton) method to simplify reporting.'}/>
      <Column id=difference contentType=delta downIsGood=True title="Diff" totalAgg={period_comp_severity[0].compare_problem ? '-' : 'sum'}/>
      <Column id=percentage_change fmt=pct0 title="% Diff" totalAgg={period_comp_severity[0].compare_problem ? '-' : period_comp_severity[0].total_percentage_change} totalFmt={period_comp_severity[0].compare_problem ? '@' : 'pct0'}/>
    </DataTable>

    <div style="font-size: 14px;">
      <b>Percentage Breakdown of {`${severity_selection[0].SEVERITY_SELECTION}`} for All Road Users</b>
    </div>

    <BarChart 
      data={barchart_severity}
      sort=false
      chartAreaHeight=80
      x=period_range
      y=period_sum
      xLabelWrap={true}
      swapXY=true
      yFmt=pct0
      series=SEVERITY
      seriesColors={{"Minor": '#ffdf00',"Major": '#ff9412',"Fatal": '#ff5a53'}}
      labels={true}
      type=stacked100
      downloadableData=false
      downloadableImage=false
      leftPadding={10}
    /> 

    <Alert status="positive">
      <div markdown style="font-size: 14px;">

        Since the launch of Vision Zero in 2015, the District has transformed how we design and use our streets, strengthening laws, expanding education, redesigning roads and intersections, lowering speed limits, and increasing enforcement to make travel safer for everyone. Learn more: [Progress Timeline](/Progress/).

      </div>
    </Alert>
  </Group>

</Grid>

<Alert status="positive">
  <div markdown style="font-size: 14px;">

    Additionally, DDOT uses crash injury data to target engineering fixes that slow speeds, shorten crossings, and carve out safe spaces for all road users. Learn more: [Engineering for Safety](https://visionzero.dc.gov/pages/engineering).

  </div>
  <div markdown style="font-size: 14px;">

    Similarly, DDOT intentionally aligns with Vision Zero goals through safety-focused projects across all eight wards. Learn more: [Projects](https://projects.ddot.dc.gov/pages/projects).

  </div>
</Alert>

<Note>
    The latest crash record in the dataset is from <Value data={last_record} column="latest_record"/> and the data was last updated on <Value data={last_record} column="latest_update"/> hrs. This lag factors into prior period comparisons.
</Note>

<Details title="About this dashboard">

    The Traffic Fatalities and Injuries Dashboard can be used by the public to know more about injuries or fatalities product of a crash in the District of Columbia (DC).
    
    Adjust the Road User, Severity, Age and Date filters to refine the results.

</Details>

<Details title="About Road Users">

<table border="1" cellspacing="0" cellpadding="8">
    <thead>
      <tr>
        <th>Icon</th>
        <th>Road User</th>
        <th>Description</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><img src="https://raw.githubusercontent.com/rafaelmorenoco/Crash-Injury-Dashboard-Backend/main/Icons/driver.png" alt="Driver Icon" width="32"></td>
        <td>Driver</td>
        <td>A person operating a conventional or commercial motor vehicle, as defined by DMV, such as a car, truck, SUV, van, bus, or semi-truck.</td>
      </tr>
      <tr>
        <td><img src="https://raw.githubusercontent.com/rafaelmorenoco/Crash-Injury-Dashboard-Backend/main/Icons/passenger.png" alt="Passenger Icon" width="32"></td>
        <td>Passenger</td>
        <td>A person being transported in a motor vehicle while not operating it.</td>
      </tr>
      <tr>
        <td><img src="https://raw.githubusercontent.com/rafaelmorenoco/Crash-Injury-Dashboard-Backend/main/Icons/pedestrian.png" alt="Pedestrian Icon" width="32"></td>
        <td>Pedestrian</td>
        <td>A person moving on foot or using a wheelchair.</td>
      </tr>
      <tr>
        <td><img src="https://raw.githubusercontent.com/rafaelmorenoco/Crash-Injury-Dashboard-Backend/main/Icons/bicyclist.png" alt="Bicyclist Icon" width="32"></td>
        <td>Bicyclist</td>
        <td>A person riding a bicycle or motorized bicycle (e-bike).</td>
      </tr>
      <tr>
        <td><img src="https://raw.githubusercontent.com/rafaelmorenoco/Crash-Injury-Dashboard-Backend/main/Icons/motorcyclist.png" alt="Motorcyclist Icon" width="32"></td>
        <td>Motorcyclist*</td>
        <td>A person riding a motorcycle or motor-driven cycle. *Injury coverage before 2021 is being verified.</td>
      </tr>
      <tr>
        <td><img src="https://raw.githubusercontent.com/rafaelmorenoco/Crash-Injury-Dashboard-Backend/main/Icons/scooterist.png" alt="Scooterist Icon" width="32"></td>
        <td>Scooterist*</td>
        <td>A person riding a standing scooter, e-scooter, Electric Mobility Device (EMD), Personal Mobility Device (PMD). *Injuries available from 2021 onward.</td>
      </tr>
      <tr>
        <td><img src="https://raw.githubusercontent.com/rafaelmorenoco/Crash-Injury-Dashboard-Backend/main/Icons/unknown.png" alt="Other Icon" width="32"></td>
        <td>Other**</td>
        <td>Includes users of standing scooter, e-scooter, Electric Mobility Device (EMD), Personal Mobility Device (PMD), occupants of non-moving vehicles, and individuals with other or unknown classifications. Applies to major and minor injuries only.</td>
      </tr>
    </tbody>
  </table>

</Details>

<Details title="About the data">

The data come from the tables Crashes in DC and Crash Details from DC's Open Data portal (see links below), as well as internal tracking of traffic fatalities by the District Department of Transportation (DDOT) and the Metropolitan Police Department (MPD). 
    
### The data is filtered to:
        - Only keep records of crashes that occured on or after 1/1/2017
        - Only keep records of crashes that involved a fatality, a major injury, or minor injury. See section "Injury Crashes" below. 

All counts on this page are for persons injured, NOT the number of crashes. For example, one crash may involve injuries to three persons; in that case, all three persons will be counted in all the charts and indicators on this dashboard. 

Injury Crashes are defined based on information collected at the scene of the crash. See below for examples of the different types of injury categories. 

### Injury Category:

Injury categories follow the KABCO scale as defined in the [Model Minimum Uniform Crash Criteria (MMUCC) 6th Edition](https://crashstats.nhtsa.dot.gov/Api/Public/ViewPublication/813525). Data definitions of injury categories may change over time, which may cause numbers to vary among data sources. 

- **Major Injury (A)**
  - **Suspected Serious Injury (A):** any injury other than fatal that results in one or more of the following:
    - Severe laceration resulting in exposure of underlying tissues, muscle, or organs, or resulting in significant loss of blood
    - Broken or distorted extremity (arm or leg)
    - Crush injuries
    - Suspected skull, chest, or abdominal injury other than bruises or minor lacerations
    - Significant burns (second- and third-degree burns over 10 percent or more of the body)
    - Unconsciousness when taken from the crash scene
    - Paralysis
- **Minor Injury (B and C)**
  - **Suspected Minor Injury (B):** any injury evident at the scene of the crash, other than fatal or serious injuries. Examples include a lump on the head, abrasions, bruises, and minor lacerations (cuts on the skin surface with minimal bleeding and no exposure of deeper tissue or muscle).
  - **Possible Injury (C):** any injury reported or claimed that is not a fatal, suspected serious, or suspected minor injury. Examples include momentary loss of consciousness, claim of injury, limping, or complaint of pain or nausea. The person reports these injuries or their behavior indicates them, but no wounds or injuries are readily evident.

### Data Sources and Coverage

Injury data (minor and major injuries) come from MPD only. Other law enforcement agencies operating in the District investigate crashes outside MPD's jurisdiction. These include the United States Park Police (USPP), United States Capitol Police (USCP), United States Secret Service (USSS), and Metro Transit Police Department (MTPD), among others. Those crashes do not appear in MPD's database or in this dashboard. For example, USPP, not MPD, typically responds to a non-fatal crash in Rock Creek Park. **Fatality data are the exception (see [Fatalities](#fatalities))**.

Injury data are also available on DC Open Data:

- [Crashes in DC](https://opendata.dc.gov/datasets/crashes-in-dc)
- [Crash Details](https://opendata.dc.gov/datasets/crash-details-table)

Note: MPD used different injury classification criteria before adopting the KABCO scale in 2021. Injury data from 2017 onward were revised to match KABCO categories, so injury counts are comparable across all years shown in this dashboard.

### Fatalities

DDOT's Vision Zero Office manually logs fatalities into a dedicated dataset that feeds this dashboard. Each entry is based on a fatality memo from MPD's Major Crash Investigations Unit (MCIU), so the dashboard matches MPD's reported fatality counts. These memos cover all traffic fatalities within the District, regardless of which law enforcement agency handled the case. When another agency responds to a fatal crash, it notifies MCIU, which assists at the scene when possible or reviews the case after the fact. MCIU then writes a fatality memo based on that agency's findings.

These counts differ from the Fatal Injury (K) definition in NHTSA's MMUCC 6th Edition and from NHTSA's Fatality Analysis Reporting System (FARS) in two ways:

1. The District counts deaths that occur after NHTSA's 30-day threshold.
2. The District counts fatalities that do not involve a motor vehicle such as a car, truck, SUV, van, bus, semi-truck, motorcycle, among others. For example, if a collision between two bicyclists results in a death, the District counts it as a traffic fatality, but FARS does not.

</Details>