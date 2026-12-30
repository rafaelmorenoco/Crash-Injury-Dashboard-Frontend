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

    To add a preset, add one line to PRESET_GROUPS below, then list its label in
    presetRanges on the page.
  */
  import { tick } from 'svelte';
  import { getInputContext } from '@evidence-dev/sdk/utils/svelte';

  export let name;
  export let start = '2017-01-01';        // earliest date allowed
  export let end = undefined;             // last record in the data; two days ago (ET) if missing
  export let title = undefined;           // shown above the control
  export let description = undefined;     // note shown under the date boxes
  export let presetRanges = undefined;    // labels from PRESET_GROUPS to offer; all if omitted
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
  // Each block is one group in the menu, separated by a line, as in Evidence.
  const PRESET_GROUPS = [
    {
      'Last 7 Days':    (y, m, d, e) => [ymd(y, m, d - 6), e],
      'Last 30 Days':   (y, m, d, e) => [ymd(y, m, d - 29), e],
      'Last 90 Days':   (y, m, d, e) => [ymd(y, m, d - 89), e]
    }, {
      'Last 6 Months':  (y, m) => [ymd(y, m - 6, 1), ymd(y, m, 0)],    // full months
      'Last 12 Months': (y, m) => [ymd(y, m - 12, 1), ymd(y, m, 0)]    // full months
    }, {
      'Last Month':     (y, m) => [ymd(y, m - 1, 1), ymd(y, m, 0)],
      'Last Year':      (y) => [ymd(y - 1, 1, 1), ymd(y - 1, 12, 31)]
    }, {
      'Month to Date':  (y, m, d, e) => [ymd(y, m, 1), e],
      'Year to Date':   (y, m, d, e) => [ymd(y, 1, 1), e],
      'All Time':       (y, m, d, e) => [minDate, e]
    }
  ];
  const PRESETS = Object.assign({}, ...PRESET_GROUPS);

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
  $: groups = PRESET_GROUPS
    .map((g) => Object.keys(g).filter((l) => !presetRanges || presetRanges.includes(l)))
    .filter((g) => g.length);
  $: labels = groups.flat();

  let picked;                             // preset the user chose; 'custom' for typed dates
  let applied = { start: '', end: '' };   // what the page is using
  let draft = { start: '', end: '' };     // what the boxes show
  let open = false;
  let root, dateButton, startBox;
  let menuOpen = false;
  let highlighted = -1;                   // index into labels
  const uid = `drp-${name}`;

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

  // ---- preset menu: focus stays on its button, the arrow keys move the highlight ----
  function openMenu() {
    open = false;
    menuOpen = true;
    highlighted = labels.indexOf(active);
  }
  function choose(label) {
    menuOpen = false;
    if (label) picked = label;
  }
  function onMenuKey(ev) {
    const step = { ArrowDown: 1, ArrowUp: -1 }[ev.key];
    if (!menuOpen) {
      if (step) { ev.preventDefault(); openMenu(); }
      return;                             // Enter and Space click the button, which opens it
    }
    if (ev.key === 'Tab') { menuOpen = false; return; }
    if (step) highlighted = Math.min(labels.length - 1, Math.max(0, highlighted + step));
    else if (ev.key === 'Home') highlighted = 0;
    else if (ev.key === 'End') highlighted = labels.length - 1;
    else if (ev.key === 'Escape') menuOpen = false;
    else if (ev.key === 'Enter' || ev.key === ' ') choose(labels[highlighted]);
    else return;
    ev.preventDefault();
  }

  // Opening always starts from the applied range; closing without Apply discards
  // what was typed. The boxes only report to `draft` and are never written to while
  // open: a half-typed date reads as empty, and writing that back would erase it.
  async function openPanel() {
    menuOpen = false;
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

<svelte:window on:pointerdown={(ev) => { if (!root.contains(ev.target)) open = menuOpen = false; }} />

<div class="drp print:hidden" bind:this={root}>
  {#if title}<div class="title">{title}</div>{/if}
  <div class="bar">
    <button type="button" class="dates" bind:this={dateButton} aria-expanded={open}
      aria-label={`Date range: ${long(applied.start)} to ${long(applied.end)}. Change dates`}
      on:click={() => (open ? closePanel() : openPanel())}>
      <span class="wide">{long(applied.start)} - {long(applied.end)}</span>
      <span class="narrow">{short(applied.start)} - {short(applied.end)}</span>
    </button>
    <button type="button" class="preset" role="combobox" aria-label="Preset date ranges" aria-haspopup="listbox"
      aria-expanded={menuOpen} aria-controls={`${uid}-menu`}
      aria-activedescendant={menuOpen && highlighted >= 0 ? `${uid}-${highlighted}` : undefined}
      on:click={() => (menuOpen ? choose() : openMenu())} on:keydown={onMenuKey}>
      <span>{active === 'custom' ? 'Custom' : active}</span>
      <svg width="10" height="14" fill="none" stroke="currentColor" stroke-width="1.1" aria-hidden="true">
        <path d="M2 5l3-3 3 3M2 9l3 3 3-3" /></svg>
    </button>

    {#if menuOpen}
      <div class="menu" role="listbox" id={`${uid}-menu`} aria-label="Preset date ranges">
        {#each groups as group, g}
          {#if g}<div class="line" role="presentation"></div>{/if}
          {#each group as label}
            {@const i = labels.indexOf(label)}
            <!-- keyboard use is handled by the button, which keeps the focus -->
            <!-- svelte-ignore a11y-click-events-have-key-events a11y-interactive-supports-focus -->
            <div role="option" id={`${uid}-${i}`} class="option" class:highlighted={i === highlighted}
              aria-selected={label === active} on:pointermove={() => (highlighted = i)}
              on:click={() => choose(label)}>
              {label}
              {#if label === active}
                <svg width="16" height="16" viewBox="0 0 15 15" fill="none" stroke="currentColor" stroke-width="1.1"
                  aria-hidden="true"><path d="M3.5 8l2.6 3L11.3 3.9" /></svg>
              {/if}
            </div>
          {/each}
        {/each}
      </div>
    {/if}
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
  .bar { position: relative; display: flex; height: 2rem; border: 1px solid var(--base-300, #d1d5db); border-radius: 0.375rem;
         background: var(--base-100, #fff); box-shadow: 0 1px 2px rgb(0 0 0 / 0.05); }
  .dates, .preset { height: 100%; border: 0; background-color: transparent; color: inherit;
                   font: inherit; font-weight: 500; cursor: pointer; }
  .dates { padding: 0 0.75rem; white-space: nowrap; border-radius: 0.375rem 0 0 0.375rem;
           border-right: 1px solid var(--base-300, #d1d5db); }
  .preset { display: flex; align-items: center; justify-content: space-between; width: 10rem; min-width: 0;
            padding: 0 0.75rem; border-radius: 0 0.375rem 0.375rem 0; }
  .dates:hover, .preset:hover, .dates[aria-expanded='true'] { background-color: var(--base-200, #f3f4f6); }
  .narrow { display: none; }

  /* preset menu, styled like Evidence's dropdown menus */
  .menu { position: absolute; top: calc(100% + 0.25rem); right: -1px; z-index: 1001; width: 10rem; padding: 0.25rem;
          border: 1px solid var(--base-300, #d1d5db); border-radius: 0.375rem; background: var(--base-100, #fff);
          box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1); }
  .option { display: flex; align-items: center; justify-content: space-between; height: 1.75rem;
            padding: 0 0.5rem; border-radius: 0.125rem; cursor: default; user-select: none; }
  .option.highlighted { background: var(--base-200, #f3f4f6); }
  .line { height: 1px; background: var(--base-300, #d1d5db); }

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
  .dates:focus-visible, .preset:focus-visible, .panel input:focus, .apply:focus-visible {
    outline: 2px solid var(--primary, #2563eb); outline-offset: -1px; }

  /* dark mode: Evidence puts theme-dark on <html>; this flips the browser's calendar too */
  :global(.theme-dark) .drp input { color-scheme: dark; }

  /* phones: short dates, like Evidence; 16px boxes keep iOS from zooming in on focus */
  @media (max-width: 640px) {
    .wide { display: none; }
    .narrow { display: inline; }
    .panel { grid-template-columns: 1fr; }
    .panel input, .apply { height: 2.5rem; font-size: 1rem; }
  }
</style>
