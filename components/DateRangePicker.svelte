<script>
  /*
    DateRangePicker: replaces Evidence's DateRange. Two labeled date boxes (Start
    and End), each typeable and with its own calendar, plus a preset menu.

    Writes the same shape as DateRange, so page SQL does not change:
      $inputs[name] = { start: 'YYYY-MM-DD', end: 'YYYY-MM-DD' }

    Presets apply right away. Typed or picked dates wait for Apply (or Enter), so
    the page queries run once per range instead of once per date.

    Every preset counts back from `end`, the last record in the data, not from
    today. That is why they say "to Date" and not "to Today".

    To add a preset, add one line to PRESETS below, then list its label in
    presetRanges on the page.
  */
  import { Info } from '@evidence-dev/core-components';
  import { getInputContext } from '@evidence-dev/sdk/utils/svelte';

  export let name;
  export let start = '2017-01-01';        // earliest date allowed
  export let end = undefined;             // last record in the data; two days ago (ET) if missing
  export let title = undefined;
  export let description = undefined;
  export let presetRanges = undefined;    // labels from PRESETS, in display order; all if omitted
  export let defaultValue = undefined;    // a preset label; omit for the default below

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

  // Default: Year to Date, except Jan 1-9 (ET), when the page shows the year that
  // just ended. With the reporting lag the last record can still be in that year,
  // and then Year to Date already covers it.
  function defaultPreset(lastRecord) {
    const [year, month, day] = parts(todayET());
    const inFirstWeek = month === 1 && day <= 9;
    return inFirstWeek && parts(lastRecord)[0] === year ? 'Last Year' : 'Year to Date';
  }

  $: minDate = isDate(start) ? start : '2017-01-01';
  $: maxDate = isDate(end) ? end : ymd(...parts(todayET()).map((v, i) => (i === 2 ? v - 2 : v)));
  $: labels = (presetRanges ?? Object.keys(PRESETS)).filter((l) => PRESETS[l]);

  let picked;                             // preset the user chose; 'custom' for typed dates
  let applied = { start: '', end: '' };   // what the page is using
  let draft = { start: '', end: '' };     // what the boxes show
  let startBox, endBox;

  function presetDates(label, lo, hi) {
    let [s, e] = PRESETS[label](...parts(hi), hi);
    if (s < lo) s = lo;                   // never reach before the data starts
    if (e < s) e = s;
    return { start: s, end: e };
  }
  // The boxes are rewritten only here, never while someone types: a half-typed date
  // reads as empty, and writing that back would erase what they typed.
  function commit(next) {
    draft = { ...next };
    if (startBox) startBox.value = next.start;
    if (endBox) endBox.value = next.end;
    if (next.start === applied.start && next.end === applied.end) return;
    applied = { ...next };
    $inputs[name] = { ...next };
  }

  // Runs during the site build too, so pages never render without a date range.
  // Re-runs when the last record loads, but leaves typed dates alone.
  $: active = picked ?? (PRESETS[defaultValue] ? defaultValue : defaultPreset(maxDate));
  $: if (active !== 'custom') commit(presetDates(active, minDate, maxDate));

  function onPreset(event) {
    if (event.target.value === 'custom') return;
    picked = event.target.value;
    commit(presetDates(picked, minDate, maxDate));   // also clears unapplied typing
  }

  $: changed = draft.start !== applied.start || draft.end !== applied.end;
  $: problem = !changed ? ''
    : !isDate(draft.start) ? 'Enter a complete start date.'
    : !isDate(draft.end) ? 'Enter a complete end date.'
    : draft.start < minDate ? `Start date can't be before ${show(minDate)}.`
    : draft.end > maxDate ? `End date can't be after ${show(maxDate)}, the latest data.`
    : draft.end < draft.start ? 'End date is before the start date.'
    : '';

  function apply() {
    if (!changed || problem) return;
    picked = 'custom';
    commit(draft);
  }
</script>

<form class="drp print:hidden" novalidate on:submit|preventDefault={apply}>
  {#if title}<div class="label">{title}</div>{/if}
  <div class="row">
    <label class="box">
      <span>Start</span>
      <input type="date" bind:this={startBox} value={applied.start} min={minDate} max={maxDate}
        on:input={(ev) => (draft.start = ev.target.value)} />
    </label>
    <label class="box">
      <span>End</span>
      <input type="date" bind:this={endBox} value={applied.end} min={minDate} max={maxDate}
        on:input={(ev) => (draft.end = ev.target.value)} />
    </label>
    {#if changed}
      <button type="submit" disabled={!!problem}>Apply</button>
    {/if}
    <select aria-label="Preset date ranges" value={active} on:change={onPreset}>
      {#if active === 'custom'}<option value="custom">Custom</option>{/if}
      {#if active !== 'custom' && !labels.includes(active)}<option value={active}>{active}</option>{/if}
      {#each labels as label}<option value={label}>{label}</option>{/each}
    </select>
    {#if description}<span class="info"><Info {description} /></span>{/if}
  </div>
  <div class="problem" role="status">{problem}</div>
</form>

<style>
  .drp { display: inline-block; vertical-align: top; margin: 0.5rem 0.5rem 1rem 0;
         max-width: 100%; font-family: var(--ui-font-family); color: var(--base-content); }
  .label { font-size: 0.875rem; margin-bottom: 0.25rem; color: var(--base-content-muted, #6b7280); }
  .row { display: flex; flex-wrap: wrap; align-items: center; gap: 0.375rem; }
  .info { display: inline-flex; }
  .box, select, button { height: 2rem; font-size: 0.75rem; font-weight: 500; border-radius: 0.375rem;
                         border: 1px solid var(--base-300, #d1d5db); background: var(--base-100, #fff); }
  .box { display: inline-flex; align-items: center; gap: 0.375rem; padding: 0 0.5rem; }
  .box span { color: var(--base-content-muted, #6b7280); }
  .box input { border: 0; padding: 0; background: transparent; color: inherit; font: inherit;
               outline: none; min-width: 7rem; }
  .box:focus-within, select:focus-visible, button:focus-visible {
    outline: 2px solid var(--primary, #2563eb); outline-offset: -1px; }
  /* same up/down caret as Evidence's dropdowns, in a gray that reads on light and dark */
  select { padding: 0 1.75rem 0 0.75rem; color: inherit; cursor: pointer; appearance: none;
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='10' height='14' fill='none' stroke='%23808080' stroke-width='1.3'%3E%3Cpath d='M2 5l3-3 3 3M2 9l3 3 3-3'/%3E%3C/svg%3E");
    background-repeat: no-repeat; background-position: right 0.6rem center; }
  button { padding: 0 0.75rem; cursor: pointer; color: #fff;
           background: var(--primary, #2563eb); border-color: var(--primary, #2563eb); }
  button:disabled { opacity: 0.45; cursor: not-allowed; }
  .problem { font-size: 0.75rem; margin-top: 0.25rem; color: var(--negative, #dc2626); }
  .problem:empty { display: none; }
  /* dark mode: Evidence puts theme-dark on <html>; this flips the browser's calendar too */
  :global(.theme-dark) .drp input, :global(.theme-dark) .drp select { color-scheme: dark; }
  /* phones: boxes stack full width; 16px text keeps iOS from zooming in on focus */
  @media (max-width: 640px) {
    .drp { display: block; margin-right: 0; }
    .box, .drp select, .drp button { flex: 1 1 100%; height: 2.5rem; font-size: 1rem; }
    .box span { min-width: 2.5rem; }
    .box input { flex: 1; }
    .drp select { flex: 1 1 0; }          /* leaves room for the info icon beside it */
  }
</style>
