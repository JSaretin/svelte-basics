<!-- functionality -->
<script lang="ts">
    let enteredNumber1 = $state(20);
    let enteredNumber2 = $state(68);

    let result = $derived(enteredNumber1 + enteredNumber2);

    let studentName = $state("Christian")
</script>

<!-- Display -->
<div class="max-w-2xl w-full mx-auto text-2xl">
    <div class="font-bold text-4xl mt-10">
        <!-- display numbers -->
        {enteredNumber1} + {enteredNumber2} = {result}
    </div>

    <div class="font-bold text-amber-700 text-4xl mt-10">
        <!-- display numbers -->
        {enteredNumber1} + {enteredNumber2} = {enteredNumber1 + enteredNumber2}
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

<div class="max-w-2xl w-full mx-auto text-2xl">
    <div class="font-bold text-4xl mt-10">
        <!-- display name -->
         Student Name Is: {studentName}
    </div>

    <div class="flex flex-col gap-4 mt-10">
        <div class="flex flex-col gap-2">
            Student Name
            <input class="bg-gray-200" type="text" bind:value={studentName} />
        </div>
    </div>
</div>
