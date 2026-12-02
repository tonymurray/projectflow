<script>
  import { createEventDispatcher } from 'svelte';
  import { get } from 'svelte/store';
  import {
    projects, activeProject, offline,
    addLinkToProject, addTextToProjectNote, addTodoTask, queueOperation,
  } from '../lib/store.js';
  import { isOfflineish, NetworkError } from '../lib/webdav.js';
  import Icon from './Icon.svelte';

  const dispatch = createEventDispatcher();

  // null = mode-picker screen; otherwise the project+content screen for that mode.
  // A separate dialog from ShareTarget.svelte rather than a modification of it — that
  // component infers its mode from the SHAPE of an incoming share (isFile/isUrl/else);
  // this one has no such content to infer from, since it's opened from the FAB with
  // nothing already in hand, so it needs its own explicit "what do you want to add"
  // step up front instead.
  let mode = null; // 'link' | 'note' | 'todo' | null

  let selected = $activeProject;
  let busy = false;
  let done = false;
  let queued = false;
  let errorMsg = null;

  let url = '';
  let linkTitle = '';
  let noteText = '';
  let todoTitle = '';

  $: sorted = [...$projects].sort((a, b) => a.name.localeCompare(b.name));
  $: canSubmit =
    mode === 'link' ? url.trim().length > 0 :
    mode === 'note' ? noteText.trim().length > 0 :
    mode === 'todo' ? todoTitle.trim().length > 0 :
    false;

  function onBackdrop(e) {
    if (e.target === e.currentTarget && !busy) dispatch('close');
  }

  function pickMode(m) {
    mode = m;
  }

  function back() {
    mode = null;
    done = false; queued = false; errorMsg = null;
  }

  async function submit() {
    if (!selected || busy || !canSubmit) return;
    busy = true;
    errorMsg = null;

    const op = mode === 'link'
      ? { type: 'link', projectFilename: selected.filename, projectName: selected.name, url: url.trim(), title: linkTitle.trim() || undefined }
      : mode === 'note'
      ? { type: 'note', projectFilename: selected.filename, projectName: selected.name, text: noteText.trim() }
      : { type: 'todo', action: 'add', projectFilename: selected.filename, projectName: selected.name, title: todoTitle.trim() };

    try {
      // Already known offline — skip the doomed attempt/timeout and queue right away,
      // same fail-fast convention as ShareTarget.svelte.
      if (get(offline)) throw new NetworkError('offline');
      if (mode === 'link') {
        await addLinkToProject(selected, url.trim(), linkTitle.trim() || undefined);
      } else if (mode === 'note') {
        await addTextToProjectNote(selected, noteText.trim());
      } else {
        await addTodoTask(selected, todoTitle.trim());
      }
      done = true;
    } catch (e) {
      if (isOfflineish(e)) {
        offline.set(true);
        queueOperation(op);
        queued = true;
      } else {
        errorMsg = e.message;
      }
    } finally {
      busy = false;
    }
    if (done || queued) setTimeout(() => dispatch('close'), 900);
  }
</script>

<!-- svelte-ignore a11y-click-events-have-key-events -->
<!-- svelte-ignore a11y-no-static-element-interactions -->
<div class="backdrop" on:click={onBackdrop}>
  <div class="panel">
    <div class="panel-header">
      {#if mode}
        <button class="back-btn" on:click={back} disabled={busy} title="Back">‹</button>
      {/if}
      <span class="title">
        {mode === 'link' ? 'Add Link' : mode === 'note' ? 'Add Note' : mode === 'todo' ? 'Add To-Do' : 'Add to Project'}
      </span>
      <button class="close-btn" on:click={() => dispatch('close')} disabled={busy}><Icon name="close" size="1.1em" /></button>
    </div>

    <div class="content">
      {#if !mode}
        <div class="mode-grid">
          <button class="mode-btn" on:click={() => pickMode('link')}>
            <Icon name="resources" size="1.4em" />
            <span>Link</span>
          </button>
          <button class="mode-btn" on:click={() => pickMode('note')}>
            <Icon name="notes" size="1.4em" />
            <span>Note</span>
          </button>
          <button class="mode-btn" on:click={() => pickMode('todo')}>
            <Icon name="todo" size="1.4em" />
            <span>To-Do</span>
          </button>
        </div>
      {:else if done}
        <div class="status ok"><Icon name="checkmark" size="1em" /> Added</div>
      {:else if queued}
        <div class="status queued"><Icon name="share" size="1em" /> Queued — will sync when back online</div>
      {:else}
        {#if mode === 'link'}
          <input class="text-input" type="url" placeholder="https://…" bind:value={url} disabled={busy} />
          <input class="text-input" type="text" placeholder="Title (optional — defaults to the URL)" bind:value={linkTitle} disabled={busy} />
          <div class="hint">Add link to current project's resources, or choose:</div>
        {:else if mode === 'note'}
          <textarea placeholder="Note text…" bind:value={noteText} disabled={busy}></textarea>
          <div class="hint">Prepend to current project note, or choose:</div>
        {:else}
          <input class="text-input" type="text" placeholder="New task…" bind:value={todoTitle} disabled={busy} />
          <div class="hint">Current project or choose:</div>
        {/if}

        <div class="grid">
          {#each sorted as project}
            <button
              class="proj-btn"
              class:selected={selected?.filename === project.filename}
              on:click={() => selected = project}
              disabled={busy}
            >
              {project.name}
            </button>
          {/each}
        </div>

        {#if errorMsg}
          <div class="status err">{errorMsg}</div>
        {/if}
      {/if}
    </div>

    {#if mode && !done && !queued}
      <div class="actions">
        <button class="cancel-btn" on:click={() => dispatch('close')} disabled={busy}>Cancel</button>
        <button class="add-btn" on:click={submit} disabled={!selected || !canSubmit || busy}>
          {busy ? 'Adding…' : 'Add'}
        </button>
      </div>
    {/if}
  </div>
</div>

<style>
  .backdrop {
    position: fixed; inset: 0; z-index: 200;
    background: rgba(0, 0, 0, 0.65);
    display: flex; align-items: center; justify-content: center;
    padding: 16px;
  }

  .panel {
    background: var(--m3-surface-container-high); border: 1px solid var(--m3-outline);
    border-radius: var(--radius-lg); width: 100%; max-width: 480px;
    max-height: 88vh; display: flex; flex-direction: column;
    overflow: hidden;
    box-shadow: var(--elevation-2);
  }

  .panel-header {
    display: flex; align-items: center; gap: 8px;
    padding: 14px 16px; border-bottom: 1px solid var(--m3-outline-variant);
    flex-shrink: 0;
  }
  .title { flex: 1; font-size: 1rem; font-weight: 600; color: var(--t-primary); }
  .close-btn, .back-btn {
    background: none; border: none; color: var(--t-muted);
    padding: 6px; line-height: 1; border-radius: var(--radius-full);
    display: flex; align-items: center;
  }
  .back-btn { font-size: 1.4rem; line-height: 1; padding: 2px 10px; }

  .content { padding: 14px 16px; overflow-y: auto; }

  .mode-grid {
    display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px;
  }
  .mode-btn {
    display: flex; flex-direction: column; align-items: center; gap: 8px;
    background: var(--m3-surface-container); border: 1px solid var(--m3-outline);
    border-radius: var(--radius-md); color: var(--t-primary);
    padding: 18px 8px; font-size: 0.85rem; font-weight: 600;
  }

  .hint {
    font-size: 0.78rem; color: var(--t-ghost);
    margin-top: 4px; margin-bottom: 8px;
  }

  .text-input {
    width: 100%; box-sizing: border-box;
    background: var(--m3-surface-container); color: var(--t-primary);
    border: 1px solid var(--m3-outline-variant); border-radius: var(--radius-md);
    padding: 9px 12px; font-size: 0.9rem;
    margin-bottom: 8px;
  }
  .text-input:focus { outline: none; border-color: var(--m3-primary); }

  textarea {
    width: 100%; min-height: 110px; box-sizing: border-box;
    background: var(--m3-surface-container); color: var(--t-primary);
    border: 1px solid var(--m3-outline-variant); border-radius: var(--radius-md);
    padding: 10px 12px; font-size: 0.9rem; line-height: 1.5;
    resize: vertical; margin-bottom: 8px;
  }
  textarea:focus { outline: none; border-color: var(--m3-primary); }

  .grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(130px, 1fr));
    gap: 6px; margin-bottom: 12px;
  }
  .proj-btn {
    background: var(--m3-surface-container); border: 1px solid var(--m3-outline);
    border-radius: var(--radius-md); color: var(--t-sec);
    font-size: 0.85rem; padding: 10px 10px; text-align: left;
  }
  .proj-btn.selected { background: var(--m3-primary-container); color: var(--m3-on-primary-container); border-color: transparent; }

  .status { font-size: 0.85rem; padding: 6px 0; display: flex; align-items: center; gap: 6px; }
  .status.ok  { color: var(--t-saved); justify-content: center; padding: 20px 0; font-size: 1rem; }
  .status.err { color: var(--t-error); }
  .status.queued { color: var(--t-unsaved); justify-content: center; padding: 20px 0; font-size: 1rem; }

  .actions {
    display: flex; gap: 8px; justify-content: flex-end;
    flex-shrink: 0; padding: 12px 16px; border-top: 1px solid var(--m3-outline-variant);
  }
  .cancel-btn, .add-btn {
    padding: 9px 18px; border-radius: var(--radius-full); font-size: 0.88rem; border: 1px solid var(--m3-outline);
  }
  .cancel-btn { background: none; color: var(--t-muted); }
  .add-btn { background: var(--m3-primary); color: var(--m3-on-primary); border-color: transparent; font-weight: 600; }
  .add-btn:disabled { opacity: 0.5; }

  @media (min-width: 550px) {
    .title { font-size: 1.2rem; }
    .close-btn, .back-btn { font-size: 1.3rem; }
    .mode-btn { font-size: 1rem; padding: 22px 10px; }
    .text-input, textarea { font-size: 1rem; }
    .proj-btn { font-size: 1rem; padding: 12px; }
    .cancel-btn, .add-btn { font-size: 1.05rem; padding: 11px 20px; }
  }
</style>
