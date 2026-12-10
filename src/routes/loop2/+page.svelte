<script lang="ts">
    let fruits = $state(["Apple", "Orange"]);
                        [0, 1, ]
    let newFruit = $state("");

    function addFruit() {
        if (newFruit.trim() !== "") {
            fruits.push(newFruit.trim());
            newFruit = "";
        }
    }
    function removeFruit(index: number) {
        fruits.splice(index, 1);
    }

    // fruits.find()
</script>

<!-- variable -->
<!-- condition -->
<!-- loop -->
<!-- function -->

<div class="max-w-md w-full mx-auto">
    <div class="">
        <!-- Render all fruits -->
        <h3 class="text-2xl font-medium">Available Fruits</h3>
        {#each fruits as fruit, index}
            <div class="">
                <p>{index} {fruit}</p>
            </div>
        {/each}
    </div>

    <div class="flex gap-4 mt-20">
        <!-- First, user will enter the neme of a fruit and then click the button below. -->
        <!-- When user click the button below, call a function that add the typed fruit to our list of fruits -->
        <!-- Then empty the input -->
        <input
            type="text"
            class="bg-gray-200 p-2 rounded-md flex-1"
            bind:value={newFruit}
        />
        <button
            onclick={addFruit}
            class="bg-blue-800 text-white p-2 rounded-md"
        >
            Add Fruit
        </button>
        <!-- <button
            onclick={removeFruit}
            class="bg-red-500 text-white p-2 rounded-md"
        >
            Remove Fruit
        </button> -->
    </div>
</div>
