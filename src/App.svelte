<script>
  import { onMount } from "svelte";

  // --- state
  let name = "";
  let accent = "#7c5cff";
  let newTitle = "";
  let newTag = "📝 Task";
  let filter = "All";
  let todos = []; // { id, title, done, tag, createdAt }

  const tags = ["📝 Task", "📚 School", "🏋️ Health", "🧹 Chore", "💼 Work"];
  const KEY = "personal-todo-v1";

  // --- mounted flag to avoid overwriting storage on first render
  let mounted = false;

  // --- load data from localStorage when app starts
  onMount(() => {
    const saved = JSON.parse(localStorage.getItem(KEY) || "{}");
    name = saved.name ?? "";
    accent = saved.accent ?? accent;
    todos = saved.todos ?? [];

    // set CSS var for accent
    document.documentElement.style.setProperty("--accent", accent);

    mounted = true; // start saving only after this
  });

  // --- save whenever something changes, but only after mount
  $: if (mounted) {
    localStorage.setItem(KEY, JSON.stringify({ name, accent, todos }));
  }

  // --- helpers
  const greet = () => {
    const h = new Date().getHours();
    if (h < 12) return "Good morning";
    if (h < 18) return "Good afternoon";
    return "Good evening";
  };

  function initials(str) {
    if (!str) return "🙂";
    return str.trim().split(" ").map(s => s[0]?.toUpperCase()).slice(0, 2).join("") || "🙂";
  }

  // --- actions
  function addTodo() {
    if (!newTitle.trim()) return;
    todos = [
      { id: crypto.randomUUID(), title: newTitle.trim(), done: false, tag: newTag, createdAt: Date.now() },
      ...todos
    ];
    newTitle = "";
  }

  function toggle(id) {
    todos = todos.map(t => t.id === id ? { ...t, done: !t.done } : t);
  }

  function remove(id) {
    todos = todos.filter(t => t.id !== id);
  }

  function clearCompleted() {
    todos = todos.filter(t => !t.done);
  }

  function setAccent(e) {
    accent = e.target.value;
    document.documentElement.style.setProperty("--accent", accent);
  }

  // --- derived values
  $: filtered = todos.filter(t => {
    if (filter === "All") return true;
    if (filter === "Active") return !t.done;
    if (filter === "Done") return t.done;
    return filter === t.tag;
  });

  $: total = todos.length;
  $: done = todos.filter(t => t.done).length;
  $: pct = total ? Math.round((done / total) * 100) : 0;
</script>

<div class="wrapper">
  <!-- header / personalization -->
  <div class="header">
    <div class="badge">
      <div class="avatar">{initials(name)}</div>
      <div class="greeting">
        <div>{greet()}, <b>{name || "friend"}</b> 👋</div>
        <div class="small">
          {#if total === 0}
            let’s add your first task!
          {:else}
            {done}/{total} done • keep going!
          {/if}
        </div>
      </div>
    </div>

    <div class="controls">
      <input
        placeholder="Enter Name"
        class="tag"
        style="border-radius:10px;padding:8px 10px"
        bind:value={name}
      />
      <input class="color" type="color" bind:value={accent} on:input={setAccent} title="theme color"/>
    </div>
  </div>

  <!-- progress -->
  <div class="card">
    <div style="display:flex; align-items:center; justify-content:space-between">
      <div class="small">Progress</div>
      <div class="small">{pct}%</div>
    </div>
    <div class="progress">
      <div class="bar"><div class="fill" style="width:{pct}%"></div></div>
    </div>

    <!-- create -->
    <div class="input-row">
      <input
        type="text"
        placeholder="Add task(s)"
        bind:value={newTitle}
        on:keydown={(e) => e.key === 'Enter' && addTodo()}
      />
      <button class="add-btn" on:click={addTodo} disabled={!newTitle.trim()}>Add</button>
    </div>

    <!-- quick tags -->
    <div class="filters">
      <span class="small">Quick tag:</span>
      {#each tags as t}
        <button class="tag {newTag===t ? 'active' : ''}" on:click={() => newTag = t}>{t}</button>
      {/each}
    </div>
  </div>

  <!-- filters -->
  <div class="card" style="margin-top:12px">
    <div class="filters">
      {#each ["All","Active","Done", ...tags] as f}
        <button class="tag {filter===f ? 'active' : ''}" on:click={() => filter = f}>{f}</button>
      {/each}
      {#if done > 0}
        <button class="tag" on:click={clearCompleted}>Reset</button>
      {/if}
    </div>
  </div>

  <!-- list -->
  {#if filtered.length === 0}
    <div class="empty">
      No outgoing task(s) {filter !== "All" ? `in “${filter}”` : ""} — add one above
    </div>
  {:else}
    <div class="list">
      {#each filtered as t (t.id)}
        <div class="item {t.done ? 'completed' : ''}">
          <input type="checkbox" checked={t.done} on:change={() => toggle(t.id)} />
          <div class="item-title">
            <div>{t.title}</div>
            <div class="meta">{t.tag} • {new Date(t.createdAt).toLocaleDateString()}</div>
          </div>
          <div class="actions">
            <button class="icon-btn" on:click={() => remove(t.id)}>🗑 Delete</button>
          </div>
        </div>
      {/each}
    </div>
  {/if}
</div>

<style>
  /* any extra component-specific styles can go here */
</style>
