<script>
  /*
    ChangeText: the "13 more ▲ (52%)" part of the sentences at the top of the pages.
    Same colors and arrows as the Diff column in the tables: up is red, down is green.
    When nothing changed it only says "no change", in gray.
  */
  export let difference = undefined;   // signed: this period minus the prior one
  export let percent = undefined;      // signed, 0.52 = 52%; left out when the prior count is 0

  $: up = difference > 0;
  $: count = Math.abs(difference).toLocaleString('en-US');
  $: percentText = percent === null || percent === undefined
    ? ''
    : ` (${Math.round(percent * 100) + 0}%)`;
</script>

{#if difference === 0}<span class="text-base-content-muted">no change</span>{:else if difference}<span
  class="whitespace-nowrap {up ? 'text-negative' : 'text-positive'}">{count} {up ? 'more' : 'fewer'} <span
  class="font-[system-ui]">{up ? '▲' : '▼'}</span></span>{percentText}{/if}
