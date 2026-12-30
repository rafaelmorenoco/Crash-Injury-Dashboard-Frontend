<script>
  /*
    DateRangePicker: replaces Evidence's DateRange. Closed, it looks the same: one
    control, dates on the left and presets on the right. The date side opens two
    labeled boxes (Start and End), each typeable and with its own calendar.

    Writes the same shape as DateRange, so page SQL does not change:
      $inputs[name] = { start: 'YYYY-MM-DD', end: 'YYYY-MM-DD' }

    Presets apply right away. Typed or picked dates wait for Apply (or Enter), so
    the page queries run once per range instead of once per date.

    Every preset counts back from `end`, the last record in the data, not from
    today. That is why they say "to Date" and not "to Today".

    To add a preset, add one line to PRESETS below, then list its label in
    presetRanges on the page.
  */
  import { tick } from 'svelte';
  import { getInputContext } from '@evidence-dev/sdk/utils/svelte';

  export let name;
  export let start = '2017-01-01';        // earliest date allowed
  export let end = undefined;             // last record in the data; two days ago (ET) if missing
  export let title = undefined;           // shown above the control
  export let description = undefined;     // note shown under the date boxes
  export let presetRanges = undefined;    // labels from PRESETS, in display order; all if omitted
  export let defaultValue = undefined;    // a preset label; omit for the default below
  export let noDataThisYear = false;      // true: the default stays on last year (see below)

  const inputs = getInputContext();

  // ---- date math on YYYY-MM-DD strings, in UTC so time zones never shift a day ----
  const pad = (n, len = 2) => String(n).padStart(len, '0');
  const ymd = (y, m, d) => {              // m and d may overflow: day 0 = last day of prior month
    const t = new Date(Date.UTC(y, m - 1, d));
    return `${pad(t.getUTCFullYear(), 4)}-${pad(t.getUTCMonth() + 1)}-${pad(t.getUTCDate())}`;
  };
  const parts = (s) => s.split('-').map(Number);
  const isDate = (s) => {
    if (!/^\d{4}-\d{2}-\d{2}$/.test(s ?? '')) return false;
    return ymd(...parts(s)) === s;
  };
  const show = (s) => { const [y, m, d] = parts(s); return `${pad(m)}/${pad(d)}/${y}`; };
  const MONTHS = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'];
  const long = (s) => { const [y, m, d] = parts(s); return `${MONTHS[m - 1]} ${d}, ${y}`; };
  const short = (s) => { const [y, m, d] = parts(s); return `${m}/${d}/${pad(y % 100)}`; };
  const todayET = () => new Intl.DateTimeFormat('en-CA', {
    timeZone: 'America/New_York', year: 'numeric', month: '2-digit', day: '2-digit'
  }).format(new Date());

  // ---- presets: (y, m, d) is the last record's date, e is the same as a string ----
  const PRESETS = {
    'Last 7 Days':    (y, m, d, e) => [ymd(y, m, d - 6), e],
    'Last 30 Days':   (y, m, d, e) => [ymd(y, m, d - 29), e],
    'Last 90 Days':   (y, m, d, e) => [ymd(y, m, d - 89), e],
    'Last 6 Months':  (y, m) => [ymd(y, m - 6, 1), ymd(y, m, 0)],    // full months
    'Last 12 Months': (y, m) => [ymd(y, m - 12, 1), ymd(y, m, 0)],   // full months
    'Last Month':     (y, m) => [ymd(y, m - 1, 1), ymd(y, m, 0)],
    'Month to Date':  (y, m, d, e) => [ymd(y, m, 1), e],
    'Year to Date':   (y, m, d, e) => [ymd(y, 1, 1), e],
    'Last Year':      (y) => [ymd(y - 1, 1, 1), ymd(y - 1, 12, 31)],
    'All Time':       (y, m, d, e) => [minDate, e]
  };

  // Default: Year to Date, except on Jan 1-9 (ET) or while the page has no data yet
  // this year, when it shows the year that just ended. With the reporting lag the
  // last record can still be in that year, and then Year to Date already covers it.
  function defaultPreset(lastRecord, noData) {
    const [year, month, day] = parts(todayET());
    const showLastYear = (month === 1 && day <= 9) || noData;
    return showLastYear && parts(lastRecord)[0] === year ? 'Last Year' : 'Year to Date';
  }

  $: minDate = isDate(start) ? start : '2017-01-01';
  $: maxDate = isDate(end) ? end : ymd(...parts(todayET()).map((v, i) => (i === 2 ? v - 2 : v)));
  $: labels = (presetRanges ?? Object.keys(PRESETS)).filter((l) => PRESETS[l]);

  let picked;                             // preset the user chose; 'custom' for typed dates
  let applied = { start: '', end: '' };   // what the page is using
  let draft = { start: '', end: '' };     // what the boxes show
  let open = false;
  let root, dateButton, startBox;

  function presetDates(label, lo, hi) {   // lo only re-runs All Time when minDate changes
    const [s, e] = PRESETS[label](...parts(hi), hi);
    return { start: s, end: e };
  }
  function commit(next) {
    if (next.start === applied.start && next.end === applied.end) return;
    applied = { ...next };
    $inputs[name] = { ...next };
  }

  // Runs during the site build too, so pages never render without a date range.
  // Re-runs when the last record loads, but leaves typed dates alone.
  $: active = picked ?? (PRESETS[defaultValue] ? defaultValue : defaultPreset(maxDate, noDataThisYear));
  $: if (active !== 'custom') commit(presetDates(active, minDate, maxDate));

  function onPreset(event) {
    if (event.target.value === 'custom') return;
    picked = event.target.value;
    open = false;
  }

  // Opening always starts from the applied range; closing without Apply discards
  // what was typed. The boxes only report to `draft` and are never written to while
  // open: a half-typed date reads as empty, and writing that back would erase it.
  async function openPanel() {
    draft = { ...applied };
    open = true;
    await tick();
    startBox?.focus();
  }
  function closePanel() {
    open = false;
    dateButton?.focus();
  }

  $: changed = draft.start !== applied.start || draft.end !== applied.end;
  $: problem = !changed ? ''
    : !isDate(draft.start) ? 'Enter a complete start date.'
    : !isDate(draft.end) ? 'Enter a complete end date.'
    : draft.start < minDate ? `Start date can't be before ${show(minDate)}.`
    : draft.end > maxDate ? `End date can't be after ${show(maxDate)}.`
    : draft.end < draft.start ? 'End date is before the start date.'
    : '';

  function apply() {
    if (problem) return;
    if (changed) {
      picked = 'custom';
      commit(draft);
    }
    closePanel();
  }
</script>

<svelte:window on:pointerdown={(ev) => { if (open && !root.contains(ev.target)) open = false; }} />

<div class="drp print:hidden" bind:this={root}>
  {#if title}<div class="title">{title}</div>{/if}
  <div class="bar">
    <button type="button" class="dates" bind:this={dateButton} aria-expanded={open}
      aria-label={`Date range: ${long(applied.start)} to ${long(applied.end)}. Change dates`}
      on:click={() => (open ? closePanel() : openPanel())}>
      <span class="wide">{long(applied.start)} - {long(applied.end)}</span>
      <span class="narrow">{short(applied.start)} - {short(applied.end)}</span>
    </button>
    <select aria-label="Preset date ranges" value={active} on:change={onPreset}>
      {#if active === 'custom'}<option value="custom">Custom</option>{/if}
      {#if active !== 'custom' && !labels.includes(active)}<option value={active}>{active}</option>{/if}
      {#each labels as label}<option value={label}>{label}</option>{/each}
    </select>
  </div>

  {#if open}
    <!-- svelte-ignore a11y-no-noninteractive-element-interactions -->
    <form class="panel" aria-label="Choose dates" novalidate on:submit|preventDefault={apply}
      on:keydown={(ev) => { if (ev.key === 'Escape') closePanel(); }}>
      <label>
        <span>Start</span>
        <input type="date" bind:this={startBox} value={applied.start} min={minDate} max={maxDate}
          on:input={(ev) => (draft.start = ev.target.value)} />
      </label>
      <label>
        <span>End</span>
        <input type="date" value={applied.end} min={minDate} max={maxDate}
          on:input={(ev) => (draft.end = ev.target.value)} />
      </label>
      <button type="submit" class="apply" disabled={!changed || !!problem}>Apply</button>
      <p class="problem" role="status">{problem}</p>
      {#if description}<p class="note">{description}</p>{/if}
    </form>
  {/if}
</div>

<style>
  .drp { position: relative; display: inline-block; vertical-align: top; margin: 0.5rem 0.5rem 1rem 0;
         max-width: 100%; font-family: var(--ui-font-family); font-size: 0.75rem; color: var(--base-content); }

  .title { margin-bottom: 0.25rem; font-size: 0.875rem; line-height: 1.25rem; color: var(--base-content-muted, #6b7280); }

  /* closed: one joined control, sized like Evidence's DateRange */
  .bar { display: flex; height: 2rem; border: 1px solid var(--base-300, #d1d5db); border-radius: 0.375rem;
         background: var(--base-100, #fff); box-shadow: 0 1px 2px rgb(0 0 0 / 0.05); }
  .dates, select { height: 100%; border: 0; background-color: transparent; color: inherit;
                   font: inherit; font-weight: 500; cursor: pointer; }
  .dates { padding: 0 0.75rem; white-space: nowrap; border-radius: 0.375rem 0 0 0.375rem;
           border-right: 1px solid var(--base-300, #d1d5db); }
  /* same up/down caret as Evidence's dropdowns, in a gray that reads on light and dark */
  select { width: 10rem; min-width: 0; padding: 0 1.75rem 0 0.75rem; border-radius: 0 0.375rem 0.375rem 0; appearance: none;
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='10' height='14' fill='none' stroke='%23808080' stroke-width='1.3'%3E%3Cpath d='M2 5l3-3 3 3M2 9l3 3 3-3'/%3E%3C/svg%3E");
    background-repeat: no-repeat; background-position: right 0.6rem center; }
  .dates:hover, select:hover, .dates[aria-expanded='true'] { background-color: var(--base-200, #f3f4f6); }
  select option { background-color: var(--base-100, #fff); }
  .narrow { display: none; }

  /* open: sits above the maps, whose controls go up to z-index 1000 */
  .panel { position: absolute; top: calc(100% + 0.25rem); left: 0; z-index: 1001; width: 21rem; max-width: calc(100vw - 3rem);
           display: grid; grid-template-columns: 1fr 1fr; gap: 0.5rem; padding: 0.75rem;
           border: 1px solid var(--base-300, #d1d5db); border-radius: 0.375rem;
           background: var(--base-100, #fff); box-shadow: 0 4px 12px rgb(0 0 0 / 0.12); }
  .panel label span { display: block; margin-bottom: 0.25rem; font-weight: 500; }
  .panel input { width: 100%; height: 2rem; padding: 0 0.5rem; font: inherit; color: inherit; background: transparent;
                 border: 1px solid var(--base-300, #d1d5db); border-radius: 0.375rem; }
  .apply { grid-column: 1 / -1; height: 2rem; border: 0; border-radius: 0.375rem; font: inherit; font-weight: 500;
           cursor: pointer; color: #fff; background: var(--primary, #2563eb); }
  .apply:disabled { opacity: 0.45; cursor: not-allowed; }
  .panel p { grid-column: 1 / -1; margin: 0; line-height: 1.4; }
  .problem { color: var(--negative, #dc2626); }
  .problem:empty { display: none; }
  .note { color: var(--base-content-muted, #6b7280); }
  .dates:focus-visible, select:focus-visible, .panel input:focus, .apply:focus-visible {
    outline: 2px solid var(--primary, #2563eb); outline-offset: -1px; }

  /* dark mode: Evidence puts theme-dark on <html>; this flips the browser's calendar too */
  :global(.theme-dark) .drp input, :global(.theme-dark) .drp select { color-scheme: dark; }

  /* phones: short dates, like Evidence; 16px boxes keep iOS from zooming in on focus */
  @media (max-width: 640px) {
    .wide { display: none; }
    .narrow { display: inline; }
    .panel { grid-template-columns: 1fr; }
    .panel input, .apply { height: 2.5rem; font-size: 1rem; }
  }
</style>
