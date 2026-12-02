<!-- functionality -->
<script lang="ts">
    let enteredNumber1 = $state(30);
    let enteredNumber2 = $state(5);
    let result = $derived(enteredNumber1 / enteredNumber2);

    // make the test divide instead of addition

    // add new student and

    let isQualified = $state(true);

    function addNumber(a: number, b: number) {
        return a + b;
    }
</script>

<!-- Display -->

<div class="max-w-2xl w-full mx-auto text-2xl">
    <!-- if student name is "Mark" and result is higher (or greater) than 10 (ten) -->

    {#if false}
        <!-- replace "false" with your condition -->
        <div class="bg-amber-700 p-6 text-white rounded-md">
            Number is higer than 10 and student name is Mark
        </div>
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

        <div class="flex flex-col gap-2">
            Student name
            <input class="bg-gray-200" type="text" />
        </div>

        <!-- when user click this button, call a function that will check that result is greater than 10 and student name is "Mark" -->
        <button class="text-white bg-blue-500 p-2">Check status</button>
    </div>
</div>
