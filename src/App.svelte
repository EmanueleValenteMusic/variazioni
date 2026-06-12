<script>
  import { cardsData } from './cards.js';
  import Card from './Card.svelte';
  import VexFlowRenderer from './VexFlowRenderer.svelte';
  import { Play, Square } from '@lucide/svelte';

  let displayCards = [];
  {
    const seen = new Set();
    const unique = [];
    for (const card of cardsData) {
      const sig = card.notes.map(n => `${n.key}-${n.duration}-${n.isRest}`).join('|');
      if (!seen.has(sig)) {
        seen.add(sig);
        unique.push(card);
      }
    }
    // Shuffle
    for (let i = unique.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [unique[i], unique[j]] = [unique[j], unique[i]];
    }
    displayCards = unique;
  }

  // The 5 slots configuration
  let slots = [
    { id: 'slot-0', card: null, row: 1, colspan: 1, showClef: true, measures: 2 },
    { id: 'slot-1', card: null, row: 1, colspan: 1, showClef: false, measures: 2 },
    { id: 'slot-2', card: null, row: 2, colspan: 2, showClef: false, measures: 4 },
    { id: 'slot-3', card: null, row: 3, colspan: 2, showClef: false, measures: 4 },
    { id: 'slot-4', card: null, row: 4, colspan: 2, showClef: false, measures: 4 },
  ];

  let validationState = {
    'slot-0': { status: '', message: '' },
    'slot-1': { status: '', message: '' },
    'slot-2': { status: '', message: '' },
    'slot-3': { status: '', message: '' },
    'slot-4': { status: '', message: '' },
  };

  function resetValidation() {
    for (let key in validationState) {
      validationState[key] = { status: '', message: '' };
    }
    validationState = validationState;
  }

  function handleDragOver(e) {
    e.preventDefault(); // allow drop
    e.dataTransfer.dropEffect = 'move';
  }

  function handleDrop(e, targetSlotId) {
    e.preventDefault();
    const cardId = e.dataTransfer.getData('text/plain');
    const sourceSlotId = e.dataTransfer.getData('source-slot');
    // Using cardsData to find the original is safe even if displayCards are randomized
    const card = cardsData.find(c => c.id === cardId);
    
    if (card) {
      const targetSlotIndex = slots.findIndex(s => s.id === targetSlotId);
      
      if (sourceSlotId && sourceSlotId !== targetSlotId) {
        // Move between slots
        const sourceSlotIndex = slots.findIndex(s => s.id === sourceSlotId);
        if (sourceSlotIndex !== -1) {
          slots[sourceSlotIndex].card = null;
        }
      }
      
      // Target slot receives the card (overwriting any previous card)
      slots[targetSlotIndex].card = card;
      slots = [...slots]; // trigger reactivity
      resetValidation();
    }
  }

  function handleDropLeftPanel(e) {
    e.preventDefault();
    const sourceSlotId = e.dataTransfer.getData('source-slot');
    if (sourceSlotId) {
      // Remove card from slot
      const sourceSlotIndex = slots.findIndex(s => s.id === sourceSlotId);
      if (sourceSlotIndex !== -1) {
        slots[sourceSlotIndex].card = null;
        slots = [...slots];
        resetValidation();
      }
    }
  }

  function returnCard(slotId) {
    const slotIndex = slots.findIndex(s => s.id === slotId);
    if (slots[slotIndex].card) {
      slots[slotIndex].card = null;
      slots = [...slots];
      resetValidation();
    }
  }

  function getCardWidth(card) {
    let totalBeats = 0;
    if (!card || !card.notes) return 280;
    card.notes.forEach(n => {
      const d = n.duration || 'q';
      if (d.includes('w')) totalBeats += 4;
      else if (d.includes('h') && d.includes('d')) totalBeats += 3;
      else if (d.includes('h')) totalBeats += 2;
      else if (d.includes('q') && d.includes('d')) totalBeats += 1.5;
      else if (d.includes('q')) totalBeats += 1;
      else if (d.includes('8')) totalBeats += 0.5;
    });
    return totalBeats <= 8 ? 280 : 580;
  }

  let panelWidth = 0;
  let mainContentHeight = 1000;
  
  // Calculate scale so that the slots always fit vertically without scrolling.
  // mainContentHeight includes 30px vertical padding. Panel has 40px vertical padding.
  // Header is ~60px. So we subtract ~130px from mainContentHeight.
  // Slots need: 4 rows of ~158px = ~632px + gaps (~60px) = 692px. (round up to 720 for safety).
  $: widthScale = panelWidth && panelWidth < 620 ? (panelWidth - 40) / 580 : 1;
  $: heightScale = mainContentHeight ? Math.max(0.1, (mainContentHeight - 130) / 720) : 1;
  $: globalScale = Math.min(widthScale, heightScale, 1);

  $: allSlotsFilled = slots.every(s => s.card !== null);

  const pitchValues = {
    'c/4': 60, 'c#/4': 61, 'd/4': 62, 'd#/4': 63, 'e/4': 64, 'f/4': 65, 'f#/4': 66, 'g/4': 67, 'g#/4': 68, 'a/4': 69, 'a#/4': 70, 'b/4': 71,
    'c/5': 72, 'c#/5': 73, 'd/5': 74, 'd#/5': 75, 'e/5': 76, 'f/5': 77, 'f#/5': 78, 'g/5': 79, 'g#/5': 80, 'a/5': 81, 'a#/5': 82, 'b/5': 83,
  };

  function getPitchValue(keyStr) {
    let cleanKey = keyStr.replace(/n/, '').toLowerCase();
    return pitchValues[cleanKey] || 0; 
  }

  function getMelodyNotes(card) {
    if (!card) return [];
    return card.notes.filter(n => !n.isRest).map(n => ({ ...n, val: getPitchValue(n.key) }));
  }

  function verifyComposition() {
    resetValidation();
    
    const s1 = slots[0].card;
    const s2 = slots[1].card;
    const s3 = slots[2].card;
    const s4 = slots[3].card;
    const s5 = slots[4].card;

    let s1Notes = getMelodyNotes(s1);
    let isS1Asc = false;
    let isS1Desc = false;

    // Slot 1
    if (s1) {
      if (s1Notes.length === 4) {
        isS1Asc = true; isS1Desc = true;
        for(let i=0; i<3; i++) {
           if (s1Notes[i].val > s1Notes[i+1].val) isS1Asc = false;
           if (s1Notes[i].val < s1Notes[i+1].val) isS1Desc = false;
        }
      }
      if (s1Notes.length !== 4 || (!isS1Asc && !isS1Desc)) {
        validationState['slot-0'] = { status: 'error', message: 'Deve contenere 4 note in modo ascendente o discendente' };
      } else {
        validationState['slot-0'] = { status: 'success', message: '' };
      }
    } else {
        validationState['slot-0'] = { status: 'error', message: 'Slot vuoto' };
    }

    // Slot 2
    if (s2) {
      if (s1) {
        let s2Notes = getMelodyNotes(s2);
        let same = s1Notes.length === s2Notes.length && s1Notes.every((n, i) => n.key === s2Notes[i].key && n.duration === s2Notes[i].duration);
        if (!same) {
          validationState['slot-1'] = { status: 'error', message: 'Deve essere uguale allo slot 1' };
        } else {
          validationState['slot-1'] = { status: 'success', message: '' };
        }
      } else {
          validationState['slot-1'] = { status: 'error', message: 'Manca slot 1 per il confronto' };
      }
    } else {
        validationState['slot-1'] = { status: 'error', message: 'Slot vuoto' };
    }

    // Slot 3
    if (s3) {
      if (s1) {
        let s3Notes = getMelodyNotes(s3);
        let startsSame = s3Notes.length >= 3 && s1Notes.length >= 3 && s3Notes[0].key === s1Notes[0].key && s3Notes[1].key === s1Notes[1].key && s3Notes[2].key === s1Notes[2].key;
        let lastNote = s3Notes[s3Notes.length - 1];
        let notG = lastNote && !lastNote.key.toLowerCase().startsWith('g');
        if (!startsSame) {
          validationState['slot-2'] = { status: 'error', message: 'Le prime 3 note devono essere uguali allo slot 1' };
        } else if (!notG) {
          validationState['slot-2'] = { status: 'error', message: 'L\'ultima nota NON deve essere SOL' };
        } else {
          validationState['slot-2'] = { status: 'success', message: '' };
        }
      } else {
          validationState['slot-2'] = { status: 'error', message: 'Manca slot 1 per il confronto' };
      }
    } else {
        validationState['slot-2'] = { status: 'error', message: 'Slot vuoto' };
    }

    // Slot 4
    if (s4) {
      if (s1 && (isS1Asc || isS1Desc)) {
        let s4Notes = getMelodyNotes(s4);
        let validOpposite = false;
        if (s4Notes.length >= 3 && s1Notes.length >= 3) {
          let s4Asc = true; let s4Desc = true;
          for(let i=0; i<2; i++) {
             if (s4Notes[i].val > s4Notes[i+1].val) s4Asc = false;
             if (s4Notes[i].val < s4Notes[i+1].val) s4Desc = false;
          }
          if (isS1Asc && s4Desc) validOpposite = true;
          if (isS1Desc && s4Asc) validOpposite = true;
        }
        let lastNote = s4Notes[s4Notes.length - 1];
        let endsCorE = lastNote && (lastNote.key.toLowerCase().startsWith('c') || lastNote.key.toLowerCase().startsWith('e'));
        
        if (!validOpposite) {
          validationState['slot-3'] = { status: 'error', message: 'Le prime 3 note devono avere moto opposto allo slot 1' };
        } else if (!endsCorE) {
          validationState['slot-3'] = { status: 'error', message: 'L\'ultima nota deve essere DO o MI' };
        } else {
          validationState['slot-3'] = { status: 'success', message: '' };
        }
      } else if (!s1) {
          validationState['slot-3'] = { status: 'error', message: 'Manca slot 1 per il confronto' };
      } else {
          validationState['slot-3'] = { status: 'error', message: 'Lo slot 1 deve avere note ascendenti o discendenti' };
      }
    } else {
        validationState['slot-3'] = { status: 'error', message: 'Slot vuoto' };
    }

    // Slot 5
    if (s5) {
      if (s3) {
        let s5Notes = getMelodyNotes(s5);
        let s3Notes = getMelodyNotes(s3);
        let startsSame = s5Notes.length >= 3 && s3Notes.length >= 3 && s5Notes[0].key === s3Notes[0].key && s5Notes[1].key === s3Notes[1].key && s5Notes[2].key === s3Notes[2].key;
        let lastNote = s5Notes[s5Notes.length - 1];
        let isG = lastNote && lastNote.key.toLowerCase().startsWith('g');
        if (!startsSame) {
          validationState['slot-4'] = { status: 'error', message: 'Le prime 3 note devono essere uguali allo slot 3' };
        } else if (!isG) {
          validationState['slot-4'] = { status: 'error', message: 'L\'ultima nota deve essere SOL' };
        } else {
          validationState['slot-4'] = { status: 'success', message: '' };
        }
      } else {
          validationState['slot-4'] = { status: 'error', message: 'Manca slot 3 per il confronto' };
      }
    } else {
        validationState['slot-4'] = { status: 'error', message: 'Slot vuoto' };
    }
  }

  let isPlayingSequence = false;
  let sequenceAudios = [];

  function stopSequence() {
    isPlayingSequence = false;
    sequenceAudios.forEach(audio => {
      audio.onended = null;
      audio.pause();
      audio.currentTime = 0;
    });
    sequenceAudios = [];
  }

  function playSequence() {
    if (!allSlotsFilled) return;
    if (isPlayingSequence) {
      stopSequence();
      return;
    }

    isPlayingSequence = true;
    sequenceAudios = [];

    for (const s of slots) {
      if (s.card) {
        const a = new Audio(s.card.audio);
        sequenceAudios.push(a);
      }
    }

    let currentIndex = 0;

    function playNext() {
      if (!isPlayingSequence) return;
      if (currentIndex >= sequenceAudios.length) {
        isPlayingSequence = false;
        return;
      }
      
      const currentAudio = sequenceAudios[currentIndex];
      currentIndex++;
      
      currentAudio.onended = playNext;
      currentAudio.onerror = (e) => {
        console.error("Audio playback error on file:", currentAudio.src);
        playNext(); // continue to next on error so it doesn't just hang silently
      };
      
      const playPromise = currentAudio.play();
      if (playPromise !== undefined) {
        playPromise.catch(err => {
          console.error("Audio playback prevented by browser:", err);
          alert("Impossibile riprodurre la sequenza. Causa: " + err.message + "\nProva a ricaricare la pagina o a cliccare sulla pagina prima di premere Play.");
          isPlayingSequence = false;
        });
      }
    }

    // Call immediately in the same tick as the button click
    playNext();
  }

</script>

<div class="app-container">
  <!-- Top Panel -->
  <div class="top-panel">
    <h1>Variazioni melodiche</h1>
    <p>Crea la tua variazione della melodia When The Saints Go Marchin' In seguendo le regole compositive proposte.</p>
    <p>Trascina le card dal pannello di sinistra agli slot nel pannello centrale.<br>
    Fai doppio clic su una card in uno slot per rimuoverla e rimetterla nel pannello di sinistra.</p>
  </div>

  <div class="main-content" bind:clientHeight={mainContentHeight}>
  <!-- Left Panel -->
  <div class="panel left-panel" bind:clientWidth={panelWidth} on:dragover={handleDragOver} on:drop={handleDropLeftPanel} role="region" aria-label="left-panel">
    <h2>Frammenti Melodici</h2>
    <div class="cards-container" style="gap: {20 * globalScale}px;">
      <div class="card-group" style="gap: {10 * globalScale}px;">
        {#each displayCards as card (card.id)}
          <Card {card} width={getCardWidth(card)} height={120} scale={globalScale} />
        {/each}
      </div>
    </div>
  </div>

  <!-- Center Panel -->
  <div class="panel center-panel">
    <div class="panel-header">
      <h2>La Mia Variazione</h2>
      <div class="actions">
        <button 
          class="action-btn" 
          on:click={playSequence} 
          disabled={!allSlotsFilled}
          title={!allSlotsFilled ? "Completa tutti gli slot per riprodurre la sequenza" : "Riproduci sequenza"}
        >
          {#if isPlayingSequence}
            <Square size={16} /> Stop
          {:else}
            <Play size={16} /> Play
          {/if}
        </button>
        <button class="action-btn verify-btn" on:click={verifyComposition}>Verifica</button>
      </div>
    </div>
    <div class="slots-container" style="gap: {10 * globalScale}px; width: {580 * globalScale}px; align-items: stretch; margin-top: 0;">
      <!-- Row 1 -->
      <div class="slot-row" style="gap: {20 * globalScale}px; width: 100%;">
        <div class="slot-wrapper">
          <div 
            role="region" aria-label="slot"
            class="slot {validationState['slot-0'].status}" 
            style="width: {280 * globalScale}px; height: {120 * globalScale}px;"
            on:dragover={handleDragOver} 
            on:drop={(e) => handleDrop(e, slots[0].id)}
            on:dblclick={() => returnCard(slots[0].id)}
          >
            {#if slots[0].card}
              <Card card={slots[0].card} width={280} height={120} isDraggable={true} slotId={slots[0].id} scale={globalScale} />
            {:else}
              <div class="slot-placeholder" style="width: 100%; height: 100%;">
                 <VexFlowRenderer showClef={slots[0].showClef} width={280} height={120} measures={slots[0].measures} />
              </div>
            {/if}
          </div>
          <div class="message-container" style="height: {30 * globalScale}px; margin-top: {8 * globalScale}px;">
            {#if validationState['slot-0'].message}
              <div class="validation-message {validationState['slot-0'].status}-msg">{validationState['slot-0'].message}</div>
            {/if}
          </div>
        </div>
        
        <div class="slot-wrapper">
          <div 
            role="region" aria-label="slot"
            class="slot {validationState['slot-1'].status}" 
            style="width: {280 * globalScale}px; height: {120 * globalScale}px;"
            on:dragover={handleDragOver} 
            on:drop={(e) => handleDrop(e, slots[1].id)}
            on:dblclick={() => returnCard(slots[1].id)}
          >
            {#if slots[1].card}
              <Card card={slots[1].card} width={280} height={120} isDraggable={true} slotId={slots[1].id} scale={globalScale} />
            {:else}
              <div class="slot-placeholder" style="width: 100%; height: 100%;">
                 <VexFlowRenderer showClef={slots[1].showClef} width={280} height={120} measures={slots[1].measures} />
              </div>
            {/if}
          </div>
          <div class="message-container" style="height: {30 * globalScale}px; margin-top: {8 * globalScale}px;">
            {#if validationState['slot-1'].message}
              <div class="validation-message {validationState['slot-1'].status}-msg">{validationState['slot-1'].message}</div>
            {/if}
          </div>
        </div>
      </div>

      <!-- Row 2 -->
      <div class="slot-row" style="gap: {20 * globalScale}px;">
        <div class="slot-wrapper full-slot">
          <div 
            role="region" aria-label="slot"
            class="slot {validationState['slot-2'].status}" 
            style="width: {580 * globalScale}px; height: {120 * globalScale}px;"
            on:dragover={handleDragOver} 
            on:drop={(e) => handleDrop(e, slots[2].id)}
            on:dblclick={() => returnCard(slots[2].id)}
          >
            {#if slots[2].card}
              <Card card={slots[2].card} width={580} height={120} isDraggable={true} slotId={slots[2].id} scale={globalScale} />
            {:else}
              <div class="slot-placeholder" style="width: 100%; height: 100%;">
                 <VexFlowRenderer showClef={slots[2].showClef} width={580} height={120} measures={slots[2].measures} />
              </div>
            {/if}
          </div>
          <div class="message-container" style="height: {30 * globalScale}px; margin-top: {8 * globalScale}px;">
            {#if validationState['slot-2'].message}
              <div class="validation-message {validationState['slot-2'].status}-msg">{validationState['slot-2'].message}</div>
            {/if}
          </div>
        </div>
      </div>

      <!-- Row 3 -->
      <div class="slot-row" style="gap: {20 * globalScale}px;">
        <div class="slot-wrapper full-slot">
          <div 
            role="region" aria-label="slot"
            class="slot {validationState['slot-3'].status}" 
            style="width: {580 * globalScale}px; height: {120 * globalScale}px;"
            on:dragover={handleDragOver} 
            on:drop={(e) => handleDrop(e, slots[3].id)}
            on:dblclick={() => returnCard(slots[3].id)}
          >
            {#if slots[3].card}
              <Card card={slots[3].card} width={580} height={120} isDraggable={true} slotId={slots[3].id} scale={globalScale} />
            {:else}
              <div class="slot-placeholder" style="width: 100%; height: 100%;">
                 <VexFlowRenderer showClef={slots[3].showClef} width={580} height={120} measures={slots[3].measures} />
              </div>
            {/if}
          </div>
          <div class="message-container" style="height: {30 * globalScale}px; margin-top: {8 * globalScale}px;">
            {#if validationState['slot-3'].message}
              <div class="validation-message {validationState['slot-3'].status}-msg">{validationState['slot-3'].message}</div>
            {/if}
          </div>
        </div>
      </div>

      <!-- Row 4 -->
      <div class="slot-row" style="gap: {20 * globalScale}px;">
        <div class="slot-wrapper full-slot">
          <div 
            role="region" aria-label="slot"
            class="slot {validationState['slot-4'].status}" 
            style="width: {580 * globalScale}px; height: {120 * globalScale}px;"
            on:dragover={handleDragOver} 
            on:drop={(e) => handleDrop(e, slots[4].id)}
            on:dblclick={() => returnCard(slots[4].id)}
          >
            {#if slots[4].card}
              <Card card={slots[4].card} width={580} height={120} isDraggable={true} slotId={slots[4].id} scale={globalScale} />
            {:else}
              <div class="slot-placeholder" style="width: 100%; height: 100%;">
                 <VexFlowRenderer showClef={slots[4].showClef} width={580} height={120} measures={slots[4].measures} />
              </div>
            {/if}
          </div>
          <div class="message-container" style="height: {30 * globalScale}px; margin-top: {8 * globalScale}px;">
            {#if validationState['slot-4'].message}
              <div class="validation-message {validationState['slot-4'].status}-msg">{validationState['slot-4'].message}</div>
            {/if}
          </div>
        </div>
      </div>

    </div>
  </div>

  <!-- Right Panel -->
  <div class="panel right-panel">
    <h2>Regole Compositive</h2>
    <div class="rules-content">
      <ul>
        <li><strong>Slot 1:</strong> Solo card con 4 note (pausa esclusa) ascendenti o discendenti.</li>
        <li><strong>Slot 2:</strong> Deve contenere una card uguale allo Slot 1.</li>
        <li><strong>Slot 3:</strong> Le prime 3 note devono essere uguali allo Slot 1. L'ultima nota NON deve essere SOL.</li>
        <li><strong>Slot 4:</strong> Le prime 3 note devono avere moto opposto allo Slot 1. L'ultima nota deve essere DO o MI.</li>
        <li><strong>Slot 5:</strong> Inizia come lo Slot 3 e finisce con la nota SOL.</li>
      </ul>
    </div>
  </div>
  </div>
</div>

<style>
  @import url('https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;800&display=swap');

  :global(body) {
    margin: 0;
    font-family: 'Nunito', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    background: linear-gradient(135deg, #e0c3fc 0%, #8ec5fc 100%);
    color: #333;
  }

  .app-container {
    display: flex;
    flex-direction: column;
    height: 100vh;
    width: 100vw;
    overflow: hidden;
  }

  .top-panel {
    background: #ffffff;
    padding: 15px 25px;
    border-bottom: 3px solid #8ec5fc;
    box-shadow: 0 4px 10px rgba(0,0,0,0.08);
    text-align: left;
    flex-shrink: 0;
    z-index: 10;
  }

  .top-panel h1 {
    margin: 0 0 5px 0;
    font-size: 2.2rem;
    color: #ff6b6b;
    font-weight: 800;
    text-shadow: 1px 1px 0px #fca5a5;
  }

  .top-panel p {
    margin: 5px 0;
    color: #555;
    font-size: 1.1rem;
    line-height: 1.4;
  }

  .main-content {
    display: flex;
    flex: 1;
    overflow: hidden;
    padding: 15px;
    gap: 15px;
  }

  .panel {
    padding: 20px;
    box-sizing: border-box;
    display: flex;
    flex-direction: column;
    border-radius: 16px;
    box-shadow: 0 8px 24px rgba(0,0,0,0.06);
  }

  .left-panel {
    width: 40%;
    background: #fff0f5; /* Lavender blush */
    border: 3px solid #ffb6c1;
    overflow-y: auto;
    overflow-x: hidden;
  }

  .center-panel {
    width: 40%;
    background: #f0f8ff; /* Alice blue */
    border: 3px solid #87ceeb;
    align-items: center;
    overflow: hidden;
  }

  .right-panel {
    width: 20%;
    background: #fffff0; /* Ivory */
    border: 3px solid #eee8aa;
    overflow: hidden;
    display: flex;
    flex-direction: column;
  }

  h2 {
    margin-top: 0;
    margin-bottom: 15px;
    font-size: 1.6rem;
    color: #4a4e69;
    text-align: left;
    padding-bottom: 10px;
    border-bottom: 3px dotted rgba(0,0,0,0.1);
    font-weight: 800;
  }

  .left-panel h2 { color: #d63384; border-bottom-color: #ffb6c1; }
  .center-panel h2 { color: #0077b6; border-bottom: none; padding-bottom: 0; margin-bottom: 0; }
  .right-panel h2 { color: #d4a373; border-bottom-color: #eee8aa; }

  .panel-header {
    display: flex;
    justify-content: flex-start;
    align-items: center;
    width: 100%;
    margin-bottom: 15px;
    border-bottom: 3px dotted #87ceeb;
    padding-bottom: 10px;
    gap: 15px;
  }

  .cards-container {
    display: flex;
    flex-direction: column;
    gap: 20px;
    width: 100%;
  }

  .card-group {
    display: flex;
    flex-direction: column;
    gap: 10px;
    align-items: center;
    width: 100%;
  }

  .slots-container {
    display: flex;
    flex-direction: column;
    gap: 20px;
    width: 100%;
    max-width: 600px;
  }

  .actions {
    display: flex;
    justify-content: flex-start;
    gap: 10px;
    margin-bottom: 0;
  }

  .action-btn {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 6px;
    padding: 8px 16px;
    font-size: 1rem;
    font-weight: 800;
    color: #fff;
    background-color: #ff9a9e;
    border: none;
    border-radius: 30px;
    cursor: pointer;
    box-shadow: 0 4px 6px rgba(255, 154, 158, 0.4);
    transition: transform 0.2s, box-shadow 0.2s, background-color 0.2s;
  }
  
  .action-btn:hover:not(:disabled) {
    transform: translateY(-2px);
    box-shadow: 0 6px 12px rgba(255, 154, 158, 0.5);
    background-color: #ff758c;
  }
  
  .action-btn:disabled {
    background-color: #ced4da;
    box-shadow: none;
    cursor: not-allowed;
    opacity: 0.7;
    transform: none;
  }

  .verify-btn {
    background-color: #4facfe;
    box-shadow: 0 4px 6px rgba(79, 172, 254, 0.4);
  }

  .verify-btn:hover {
    background-color: #00f2fe;
    box-shadow: 0 6px 12px rgba(79, 172, 254, 0.5);
  }

  .slot-row {
    display: flex;
    gap: 20px;
    width: 100%;
    align-items: flex-start;
  }

  .slot-wrapper {
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  .slot {
    box-sizing: border-box;
    background: #ffffff;
    border: 3px dashed #b0c4de;
    border-radius: 12px;
    display: flex;
    justify-content: center;
    align-items: center;
    transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
    overflow: hidden;
    box-shadow: inset 0 2px 5px rgba(0,0,0,0.02);
  }

  .slot.error {
    border: 3px solid #ff6b6b;
    background-color: #ffe3e3;
    box-shadow: 0 0 10px rgba(255,107,107,0.3);
  }

  .slot.success {
    border: 3px solid #51cf66;
    background-color: #eafaea;
    box-shadow: 0 0 10px rgba(81,207,102,0.3);
  }

  .message-container {
    display: flex;
    justify-content: center;
    align-items: flex-start;
    width: 100%;
  }

  .validation-message {
    font-size: 0.95rem;
    margin: 0;
    text-align: center;
    font-weight: 800;
    padding: 4px 10px;
    border-radius: 8px;
    height: 100%;
    display: flex;
    align-items: center;
    box-sizing: border-box;
    white-space: nowrap;
  }

  .error-msg {
    color: #c92a2a;
    background: #ffe3e3;
  }

  .success-msg {
    color: #2b8a3e;
    background: #eafaea;
  }

  .slot:hover:not(.error):not(.success) {
    background: #f1f3f5;
    border-color: #87ceeb;
    transform: scale(1.02);
  }

  .slot-placeholder {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    pointer-events: none;
    opacity: 0.7;
  }

  .rules-content {
    line-height: 1.4;
    color: #444;
    display: flex;
    flex-direction: column;
    flex: 1;
    justify-content: space-evenly;
    font-size: clamp(0.95rem, 1.8vh, 1.3rem);
    overflow: hidden;
  }
  
  .rules-content ul {
    padding-left: 15px;
    margin: 0;
    display: flex;
    flex-direction: column;
    justify-content: space-evenly;
    height: 100%;
  }
  
  .rules-content li {
    margin-bottom: 6px;
    padding: 6px 8px;
    background: rgba(255, 255, 255, 0.6);
    border-radius: 8px;
    border-left: 4px solid #f6caca;
  }
  .rules-content li strong {
    color: #d4a373;
  }
</style>
