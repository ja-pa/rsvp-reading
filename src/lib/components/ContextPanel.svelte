<script>
  import { afterUpdate, onMount, createEventDispatcher } from 'svelte';

  export let words = [];
  export let currentIndex = 0;
  export let wordsPerPage = 300;
  export let sections = [];
  export let highlightEnabled = true;

  const dispatch = createEventDispatcher();
  let container;
  let lastScrolledIndex = -1;
  let lastActiveEl = null;
  let rafId = null;
  let lastWordsRef = null;

  $: if (words !== lastWordsRef) {
    lastWordsRef = words;
    lastScrolledIndex = -1;
    if (lastActiveEl) {
      lastActiveEl.classList.remove('current');
      lastActiveEl = null;
    }
  }

  $: pageCount = Math.max(1, Math.ceil(words.length / Math.max(1, wordsPerPage)));
  $: pageNumber = Math.max(1, Math.min(pageCount, Math.floor(currentIndex / Math.max(1, wordsPerPage)) + 1));
  $: sectionCount = Math.max(1, sections.length || 1);
  $: currentSectionNumber = (() => {
    if (!sections.length) return 1;
    let idx = 1;
    for (let i = 0; i < sections.length; i++) {
      if (currentIndex >= sections[i].start) idx = i + 1;
    }
    return idx;
  })();

  function scrollToCurrent() {
    if (!highlightEnabled) return;
    if (!container || words.length === 0) return;
    const index = Math.max(0, Math.min(words.length - 1, currentIndex));
    const target = container.querySelector(`[data-index="${index}"]`);
    if (!target) return;
    if (index === lastScrolledIndex && lastActiveEl === target) return;

    if (lastActiveEl && lastActiveEl !== target) {
      lastActiveEl.classList.remove('current');
    }
    target.classList.add('current');
    lastActiveEl = target;
    lastScrolledIndex = index;

    if (rafId) cancelAnimationFrame(rafId);
    rafId = requestAnimationFrame(() => {
      target.scrollIntoView({ behavior: 'smooth', block: 'center' });
    });
  }

  $: if (!highlightEnabled && lastActiveEl) {
    lastActiveEl.classList.remove('current');
    lastActiveEl = null;
    lastScrolledIndex = -1;
  }

  onMount(scrollToCurrent);
  afterUpdate(scrollToCurrent);
</script>

<aside class="context-panel" aria-label="Reading context">
  <div class="context-scroll" bind:this={container}>
    {#if words.length === 0}
      <p class="context-empty">Load text to see context.</p>
    {:else}
      <div class="context-text">
        {#each words as word, i}
          <button
            type="button"
            class="context-word"
            class:current={highlightEnabled && i === currentIndex}
            data-index={i}
            on:click={() => dispatch('select', { index: i })}
          >{word}</button>
        {/each}
      </div>
    {/if}
  </div>
  <div class="context-meta">
    <div class="meta-row">Word {Math.min(currentIndex + 1, words.length)} / {words.length}</div>
    <div class="meta-row">Page {pageNumber} / {pageCount}</div>
    <div class="meta-row">Section {currentSectionNumber} / {sectionCount}</div>
  </div>
</aside>

<style>
  .context-panel {
    width: 32vw;
    max-width: 420px;
    min-width: 240px;
    height: 100%;
    border: 1px solid #222;
    border-radius: 12px;
    background: #0b0b0b;
    box-shadow: inset 0 0 0 1px #111;
    display: flex;
    flex-direction: column;
    overflow: hidden;
  }

  .context-scroll {
    flex: 1;
    overflow-y: auto;
    padding: 2.75rem 1.25rem 1rem;
    scrollbar-width: thin;
    scrollbar-color: #333 #0b0b0b;
  }

  .context-scroll::-webkit-scrollbar {
    width: 10px;
  }

  .context-scroll::-webkit-scrollbar-thumb {
    background: #333;
    border-radius: 6px;
  }

  .context-scroll::-webkit-scrollbar-track {
    background: #0b0b0b;
  }

  .context-text {
    line-height: 1.6;
    font-size: 0.95rem;
    color: #bdbdbd;
    word-break: break-word;
  }

  .context-text .context-word {
    background: transparent;
    border: none;
    padding: 0;
    margin: 0 0.35rem 0 0;
    color: inherit;
    font: inherit;
    cursor: pointer;
    transition: color 0.2s ease, background-color 0.2s ease;
  }

  .context-text .context-word:focus-visible {
    outline: 1px solid #555;
    outline-offset: 2px;
    border-radius: 4px;
  }

  .context-text .context-word.current {
    color: #fff;
    background: #ff1f1f;
    box-shadow: 0 0 0 1px #ff5c5c;
    padding: 0.05rem 0.25rem;
    border-radius: 4px;
  }

  .context-empty {
    color: #666;
    font-size: 0.9rem;
    margin: 0;
  }

  .context-meta {
    border-top: 1px solid #222;
    padding: 0.75rem 1rem;
    background: #0f0f0f;
    color: #777;
    font-size: 0.8rem;
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
  }

  .meta-row {
    white-space: nowrap;
  }

  @media (max-width: 900px) {
    .context-panel {
      width: 36vw;
      min-width: 200px;
    }
  }

  @media (max-width: 700px) {
    .context-panel {
      display: none;
    }
  }
</style>
