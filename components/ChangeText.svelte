<script>
  /*
    ChangeText: the "13 more (52% ▲)" part of the sentences at the top of the pages.
    The difference carries the color, same as the Diff column in the tables: up is red,
    down is green, even is gray. The percentage and its sign are plain text, and the
    sign follows the percentage as shown: a change that rounds to 0% gets a flat "–".
  */
  export let difference = undefined;   // signed: this period minus the prior one
  export let percent = undefined;      // signed, 0.52 = 52%; left out when the prior count is 0

  $: color = difference > 0 ? 'text-negative' : difference < 0 ? 'text-positive' : 'text-base-content-muted';
  $: words = difference === 0
    ? 'no change'
    : `${Math.abs(difference).toLocaleString('en-US')} ${difference > 0 ? 'more' : 'fewer'}`;
  $: shown = Math.round(percent * 100) + 0;
  $: sign = shown > 0 ? '▲' : shown < 0 ? '▼' : '–';
</script>

{#if difference !== null && difference !== undefined}<span class="whitespace-nowrap {color}">{words}</span>{#if percent !== null && percent !== undefined}{' '}<span
  class="whitespace-nowrap">({shown}% <span class="font-[system-ui]">{sign}</span>)</span>{/if}{/if}
