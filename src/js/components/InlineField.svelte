<script lang="ts">

    let {
        label,
        value = $bindable(),
        type = "text"
    } = $props<{
        label: string;
        value: string;
        type?: "text" | "email" | "textarea";
    }>();

    let isEditing = $state(false);
    let originalValue = value;
    let displayEl: HTMLElement | null = null;

    function startEdit() {
        originalValue = value;
        isEditing = true;
    }

    function commitEdit() {
        isEditing = false;
        displayEl?.focus();

    }

    function cancelEdit() {
        value = originalValue;
        isEditing = false;
        displayEl?.focus();

    }

    function handleKeydown(e: KeyboardEvent) {
        if (e.key === "Enter" && type !== "textarea") {
            e.preventDefault();
            commitEdit();
        }
        if (e.key === "Escape") {
            e.preventDefault();
            cancelEdit();
        }
    }


</script>

<div class="field">
    <div class="label">{label}</div>
    {#if isEditing}
        {#if type === "textarea"}
            <textarea bind:value onblur={commitEdit} onkeydown={handleKeydown} aria-label={label} autofocus></textarea>
        {:else}
            <input {type} bind:value onblur={commitEdit} onkeydown={handleKeydown} aria-label={label} autofocus/>
        {/if}
    {:else}
        <button class="value" type="button" onclick={startEdit} aria-label={`Edit ${label}`} bind:this={displayEl} >{value}</button>
    {/if}
</div>

<style>
  .field {
    margin-bottom: 1rem;
  }
  .label {
    font-size: 0.75rem;
    color: #666;
  }
  .value {
    cursor: pointer;
    padding: 0.25rem 0.5rem;
  }
  .value:hover {
    background: #f5f5f5;
  }
</style>
<!--         
        <button type="button" on:click={startEdit}>Edit</button>
    <input type={type} bind:value={value} />
    <button type="button" on:click={commitEdit}>Save</button>
    <button type="button" on:click={cancelEdit}>Cancel</button> -->