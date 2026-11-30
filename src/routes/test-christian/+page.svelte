<!-- functionality -->
<script lang="ts">
    let enteredNumber1 = $state(500);
    let enteredNumber2 = $state(50);
    let result = $derived(enteredNumber1 / enteredNumber2);
    // make the test divide instead of addition
</script>

<!-- Display -->
<div class="max-w-2xl w-full mx-auto text-2xl">
    {#if result > 5}
        <div class="bg-yellow-500 text-white p-4 rounded-md">You won</div>
    {/if}
    <div class="font-bold text-4xl mt-10">
        <!-- display numbers -->

        {enteredNumber1} / {enteredNumber2} = {result}

        <!-- make the test divide instead of addition -->
    </div>

    <div class="flex flex-col gap-4 mt-10">
        <div class="flex flex-col gap-2">
            Number 1
            <input
                class="bg-gray-200"
                type="number"
                bind:value={enteredNumber1}
            />
        </div>
        <div class="flex flex-col gap-2">
            Number 2
            <input
                class="bg-gray-200"
                type="number"
                bind:value={enteredNumber2}
            />
        </div>
    </div>
</div>
