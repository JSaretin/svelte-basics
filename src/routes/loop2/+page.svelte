<script lang="ts">
    let fruits: string[] = $state(["Apple", "Orange"]);
</script>

<!-- variable -->
<!-- condition -->
<!-- loop -->
<!-- function -->

<div class="max-w-md w-full mx-auto">
    <div class="">
        <!-- Render all fruits -->
        <h3 class="text-2xl font-medium">Available Fruits</h3>
        <div class="">
            <!-- render a div for each fruit in the list of "fruits" -->
        </div>
    </div>

    <div class="flex gap-4 mt-20">
        <!-- First, user will enter the neme of a fruit and then click the button below. -->
        <!-- When user click the button below, call a function that add the typed fruit to our list of fruits -->
        <!-- Then empty the input -->
        <input type="text" class="bg-gray-200 p-2 rounded-md flex-1" />
        <button class="bg-blue-800 text-white p-2 rounded-md">
            Add Fruit
        </button>
    </div>
</div>
