<!-- Functional (What controls the page functionality) -->
<script lang="ts">
    const allowedStudents = ["Christian", "Precious", "Clinton"];
    let studentName = $state("");

    let isStudent = $state(false);

    function checkStudentName() {
        if (studentName == "John") {
            isStudent = true;
        } else {
            isStudent = false;
        }
    }
</script>

<!-- Display (What the user sees) -->

<div class="max-w-md mx-auto w-full bg-gray-100 p-6">
    {#if isStudent == true}
        <div class="bg-green-600">Registered student</div>
    {:else}
        <div class="bg-yellow-600">Not student</div>
    {/if}

    <!-- {#if 7>3}
    {/if} -->

    <div class="">
        <label>
            Student Name
            <input
                type="text"
                class="bg-gray-950 text-white p-2 rounded-md"
                bind:value={studentName}
            />
        </label>
        <button
            onclick={checkStudentName}
            class="bg-blue-500 p-2 rounded-md text-white w-full mt-10"
            >Check status</button
        >
    </div>
</div>
