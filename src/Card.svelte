<script>
  import VexFlowRenderer from './VexFlowRenderer.svelte';
  import { Play, Pause } from '@lucide/svelte';

  export let card;
  export let width = 'auto';
  export let height = 110;
  export let isDraggable = true;
  export let slotId = null;
  export let scale = 1;

  $: computedWidth = width === 'auto' ? Math.max(150, card.notes.length * 65) : width;
  $: scaledWidth = computedWidth * scale;
  $: scaledHeight = height * scale;

  let isPlaying = false;
  let audio;

  function toggleAudio(e) {
    e.stopPropagation(); // Prevent drag or other clicks
    if (!audio) {
      audio = new Audio(card.audio);
      audio.onended = () => { isPlaying = false; };
    }
    
    if (isPlaying) {
      audio.pause();
    } else {
      audio.play();
    }
    isPlaying = !isPlaying;
  }

  function handleDragStart(e) {
    if (!isDraggable) return;
    e.dataTransfer.setData('text/plain', card.id);
    if (slotId) {
      e.dataTransfer.setData('source-slot', slotId);
    }
    e.dataTransfer.effectAllowed = 'move';
  }
</script>

<div 
  role="region" aria-label="card"
  class="card" 
  draggable={isDraggable} 
  on:dragstart={handleDragStart}
  style="width: {scaledWidth}px; height: {scaledHeight}px;"
>
  <button class="play-btn" on:click={toggleAudio} type="button">
    {#if isPlaying}
      <Pause size={16} />
    {:else}
      <Play size={16} />
    {/if}
  </button>
  <div class="notation">
    <VexFlowRenderer notes={card.notes} width={computedWidth - 10} height={height} />
  </div>
</div>

<style>
  .card {
    box-sizing: border-box;
    border: 3px solid #ffb6c1;
    border-radius: 12px;
    background: #ffffff;
    cursor: grab;
    display: flex;
    flex-direction: column;
    box-shadow: 0 4px 8px rgba(255, 182, 193, 0.3);
    user-select: none;
    position: relative;
    overflow: visible;
    flex-shrink: 0;
    transition: transform 0.2s, box-shadow 0.2s;
  }
  .card:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 12px rgba(255, 182, 193, 0.4);
  }
  .card:active {
    cursor: grabbing;
    transform: scale(0.98);
  }
  .play-btn {
    position: absolute;
    top: 5px;
    right: 5px;
    z-index: 10;
    background: #ff9a9e;
    border: none;
    border-radius: 50%;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 6px;
    color: #fff;
    box-shadow: 0 2px 4px rgba(255, 154, 158, 0.4);
    transition: background 0.2s, transform 0.2s;
  }
  .play-btn:hover {
    background: #ff758c;
    transform: scale(1.1);
  }
  .notation {
    flex: 1;
    display: flex;
    justify-content: center;
    align-items: center;
    width: 100%;
    height: 100%;
    overflow: hidden;
  }
</style>
