<!-- Functionality -->

<script lang="ts">
    let result = $state(0);
    let enteredNumber = $state(0);

    function multiple() {
        result = enteredNumber * 2;
    }

    let student1 = "Mark";
    let student2 = "James";

    let student1Age = 13;

    let newStudent = $state("");
</script>

<!-- what will be shown to user -->

<!-- {#if enteredNumber > 100} -->

{#if student1 == "Marry"}
    <div class="text-2xl text-green-600">
        <p>
            Thank God {student1} came to class today
        </p>
    </div>
{:else}
    <!-- Otherwise -->
    <div class="text-2xl text-red-600">
        <p>Another day without Marry</p>
    </div>
{/if}
<div class="text-4xl max-w-2xl w-full mx-auto">
    <p>
        The students that attended today's class is: {student1},
        <span class="text-green-600"> {newStudent}</span>
        & {student2}
        {student1} is {student1Age} years old while {student2} is {student1Age *
            2} years old
    </p>
</div>

<div class="text-3xl mt-20">
    <div class="mb-10">
        {#if newStudent != ""}
            <!-- if new student is "Mike", show "Lucky student"-->
            Our new student name is: {newStudent}
            {#if newStudent == "John"}
                but, we will call him JON
            {:else}
                you are not special
            {/if}
            <!-- Otherwise, show student -->
        {/if}
    </div>

    <div class="mb-10">
        {#if newStudent == "mike"}
            welcome {newStudent}
        {:else}
            get out
        {/if}
    </div>
    <div class="flex flex-col">
        new student
        <input class="bg-gray-200" bind:value={newStudent} />
    </div>
</div>
