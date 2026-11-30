<!-- functionality -->
<script lang="ts">
    // make the test divide instead of addition
    let n1 = $state(1);
    let n2 = $state(2);

    let result = $derived(n1 / n2);

    let n4 = $derived(`${n1} / ${n2} = ${result}`);
</script>

<!-- Display -->
<div class="max-w-2xl w-full mx-auto text-2xl">
    {#if result > 5}
        <div class="bg-green-500 text-white p-4 rounded-md">You won</div>
    {/if}
    <div class="font-bold text-4xl mt-10">
        <!-- display numbers -->
        {n4}
        <!-- make the test divide instead of addition -->
    </div>

    <div class="flex flex-col gap-4 mt-10">
        <div class="flex flex-col gap-2">
            Number 1
            <input bind:value={n1} class="bg-gray-200" type="number" />
        </div>
        <div class="flex flex-col gap-2">
            Number 2
            <input bind:value={n2} class="bg-gray-200" type="number" />
        </div>
    </div>
</div>
