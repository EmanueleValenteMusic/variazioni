<script>
  import { onMount, afterUpdate } from 'svelte';
  import { Renderer, Stave, StaveNote, Voice, Formatter, Dot, Accidental } from 'vexflow';

  export let notes = [];
  export let showClef = false;
  export let width = 300;
  export let height = 120;
  export let measures = 1; // Used for empty staves

  let container;

  function renderStaff() {
    if (!container) return;
    container.innerHTML = ''; // Clear previous render

    const renderer = new Renderer(container, Renderer.Backends.SVG);
    renderer.resize(width, height);
    const context = renderer.getContext();
    context.setFont('Arial', 10, '').setBackgroundFillStyle('#eed');

    // Create a stave centered vertically
    const staveY = Math.max(0, (height - 100) / 2);
    const stave = new Stave(5, staveY, width - 10);
    if (showClef) {
      stave.addClef('treble');
    }
    stave.setContext(context).draw();

    if (notes && notes.length > 0) {
      const vexNotes = [];
      const ticksPerMeasure = 16384; // Standard resolution for 4 beats in VexFlow
      let totalTicks = 0;

      notes.forEach((n) => {
        let duration = n.duration || 'q';
        let note;
        if (n.isRest) {
          note = new StaveNote({ keys: ['b/4'], duration: duration + 'r' });
        } else {
          let keys = n.keys || [n.key];
          note = new StaveNote({ keys: keys, duration: duration });
          
          // Auto-add accidentals
          keys.forEach((keyString, index) => {
            if (keyString.includes('#')) {
              note.addModifier(new Accidental('#'), index);
            } else if (keyString.match(/^[a-g]b\//i)) {
              note.addModifier(new Accidental('b'), index);
            } else if (keyString.match(/^[a-g]n\//i)) {
              note.addModifier(new Accidental('n'), index);
            }
          });
        }
        
        // Auto-add dots based on duration string (e.g., 'qd' -> 1 dot, 'qdd' -> 2 dots)
        const numDots = (duration.match(/d/g) || []).length;
        for (let i = 0; i < numDots; i++) {
          Dot.buildAndAttach([note], { all: true });
        }

        vexNotes.push(note);
        totalTicks += note.getTicks().value();
      });

      const num_beats = Math.ceil(totalTicks / ticksPerMeasure) * 4;

      const voice = new Voice({ num_beats: num_beats, beat_value: 4 });
      voice.setStrict(false);
      voice.addTickables(vexNotes);

      new Formatter().joinVoices([voice]).format([voice], width - 40);
      voice.draw(context, stave);

      // Draw manual barlines to avoid Formatter bugs with BarNote
      let currentTicks = 0;
      vexNotes.forEach((note, index) => {
        currentTicks += note.getTicks().value();
        if (currentTicks >= ticksPerMeasure && index < vexNotes.length - 1) {
          const nextNote = vexNotes[index + 1];
          // Calculate the halfway point between the end of the current note and the start of the next
          const x1 = note.getAbsoluteX() + (note.getGlyphWidth ? note.getGlyphWidth() : 15);
          const x2 = nextNote.getAbsoluteX();
          let barX = x1 + (x2 - x1) / 2;
          
          if (barX <= x1) barX = x1 + 15;

          context.fillRect(barX, stave.getYForLine(0), 1, stave.getYForLine(4) - stave.getYForLine(0));
          currentTicks = 0;
        }
      });
    } else if (measures > 1) {
      // Draw barlines for empty staves to divide into equal measures
      const startX = stave.getNoteStartX();
      const endX = stave.getX() + stave.getWidth();
      const totalWidth = endX - startX;
      const measureWidth = totalWidth / measures;
      
      for (let i = 1; i < measures; i++) {
        const barX = startX + measureWidth * i;
        context.fillRect(barX, stave.getYForLine(0), 1, stave.getYForLine(4) - stave.getYForLine(0));
      }
    }

    // Set SVG viewBox for responsive scaling
    const svg = container.querySelector('svg');
    if (svg) {
      svg.setAttribute('viewBox', `0 0 ${width} ${height}`);
      svg.style.width = '100%';
      svg.style.height = '100%';
    }
  }

  let renderTimeout;
  function scheduleRender() {
    clearTimeout(renderTimeout);
    renderTimeout = setTimeout(() => {
      requestAnimationFrame(renderStaff);
    }, 10);
  }

  onMount(() => {
    if (document.fonts && document.fonts.ready) {
      document.fonts.ready.then(scheduleRender);
    } else {
      scheduleRender();
    }
  });

  afterUpdate(() => {
    scheduleRender();
  });
</script>

<div bind:this={container} class="vexflow-container"></div>

<style>
  .vexflow-container {
    width: 100%;
    height: 100%;
    display: flex;
    justify-content: center;
    align-items: center;
    overflow: hidden;
  }
</style>
