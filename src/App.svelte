<script>
  import tasksData from "./data/tasks.json";

  // State
  $: tasks = [...tasksData];
  let statusFilter = "all"; // 'all' | 'todo' | 'in-progress' | 'done'
  let priorityFilter = "all"; // 'all' | 'low' | 'medium' | 'high'
  let sortField = "priority"; // 'dueDate' | 'priority'
  let sortOrder = "asc"; // 'asc' | 'desc'

  let prioOrdering = {
    low: 10,
    medium: 20,
    high: 30,
  };
  let sortOrdering = {
    asc: 1,
    desc: -1,
  };
  const sort = (tasks) => {
    console.log(sortOrder, "changed");
    tasks.sort((a, b) => {
      return (
        sortOrdering[sortOrder] *
        (prioOrdering[a.priority] - prioOrdering[b.priority])
      );
    });
  };
  $: sort(tasks, sortOrder)
  
  $: summary = {
    todo: summarize(tasks, "todo"),
    "in-progress": summarize(tasks,"in-progress"),
    done: summarize(tasks, "done"),
  }

  const summarize = (tasks, field)=>{
    let count = 0
    for(let task of tasks){
      if (task.status == field){
        count += 1
      }
    }
    return count
   
  }

  function rotate(status) {
    const statuses = ["todo", "in-progress", "done"];
    const index = statuses.indexOf(status);
    return statuses[(index + 1) % statuses.length];
  }


  // TODO: Implement toggleStatus function
</script>

<main>
  <h1>Task Dashboard</h1>
  <label for="statusFilter">Status: </label>
  <select id="statusFilter" bind:value={statusFilter}>
    <option value={"all"}>all</option>
    <option value={"todo"}>todo</option>
    <option value={"in-progress"}>in-progress</option>
    <option value={"done"}>done</option>
  </select>
  <label for="priorityFilter">Priority: </label>
  <select id="priorityFilter" bind:value={priorityFilter}>
    <option value={"all"}>all</option>
    <option value={"low"}>low</option>
    <option value={"medium"}>medium</option>
    <option value={"high"}>high</option>
  </select>
  <div>
    <div>Sort by:</div>
    <label for="sortField">Field: </label>
    <select on:change={sort(tasks)} id="sortField" bind:value={sortField}>
      <option value={"priority"}>priority</option>
      <option value={"dueDate"}>dueDate</option>
    </select>
  </div>
  <div>
    <label for="sortOrder">Order: </label>
    <select id="sortOrder" bind:value={sortOrder}>
      <option value={"asc"}>asc</option>
      <option value={"desc"}>desc</option>
    </select>
  </div>
  <div>
    {summary.todo} Todo | {summary['in-progress']} In Progress | {summary.done} Done
  </div>
  {#each tasks as task (task.id)}
    {#if (task.status == statusFilter || statusFilter == "all") && (task.priority == priorityFilter || priorityFilter == "all")}
      <div class="card">
        <div class="card-header">
          <span class="card-title">{task.title}</span>
          <span class="badge priority-{task.priority}">{task.priority}</span>
        </div>
        <div class="card-body">
          <div class="card-field">
            <span class="label">Status</span>
            <button
              on:click={() => (task.status = rotate(task.status))}
              class="badge status-{task.status}">{task.status}</button
            >
          </div>
          <div class="card-field">
            <span class="label">Assignee</span>
            <span>{task.assignee}</span>
          </div>
          <div class="card-field">
            <span class="label">Due</span>
            <span>{task.dueDate}</span>
          </div>
        </div>
      </div>
    {/if}
  {/each}
  <!-- TODO: Status Filter Buttons -->

  <!-- TODO: Priority Filter -->

  <!-- TODO: Sort Controls -->

  <!-- TODO: Task List -->
</main>

<style>
  main {
    max-width: 900px;
    margin: 0 auto;
    padding: 2rem;
    font-family: system-ui, sans-serif;
  }

  h1 {
    margin-bottom: 1.5rem;
  }

  .card {
    background: #fff;
    border: 1px solid #e2e8f0;
    border-radius: 10px;
    padding: 1rem 1.25rem;
    margin-bottom: 0.75rem;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.06);
    transition: box-shadow 0.15s ease;
  }

  .card:hover {
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  }

  .card-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 0.75rem;
  }

  .card-title {
    font-weight: 600;
    font-size: 1.05rem;
    color: #1a202c;
  }

  .card-body {
    display: flex;
    gap: 1.5rem;
    flex-wrap: wrap;
  }

  .card-field {
    display: flex;
    flex-direction: column;
    gap: 0.2rem;
  }

  .label {
    font-size: 0.7rem;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    color: #94a3b8;
    font-weight: 600;
  }

  .badge {
    font-size: 0.75rem;
    font-weight: 600;
    padding: 0.15rem 0.55rem;
    border-radius: 999px;
    display: inline-block;
    width: fit-content;
  }

  .priority-high {
    background: #fee2e2;
    color: #dc2626;
  }

  .priority-medium {
    background: #fef3c7;
    color: #d97706;
  }

  .priority-low {
    background: #dcfce7;
    color: #16a34a;
  }

  .status-todo {
    background: #e0e7ff;
    color: #4f46e5;
  }

  .status-in-progress {
    background: #fef3c7;
    color: #d97706;
  }

  .status-done {
    background: #dcfce7;
    color: #16a34a;
  }
</style>
