<!-- functionality -->
<script lang="ts">
    let isLoggedIn = $state(false);
    let showLoginForm = $state(false);

    let enteredUsername = $state("");

    function showForm() {
        showLoginForm = true;
    }

    function checkLogin() {
        if (enteredUsername == "Jsaretin") {
            isLoggedIn = true;
        }
    }

    function logout() {
        isLoggedIn = false;
        enteredUsername = "";
        showLoginForm = false;
    }
</script>

<!-- Display -->

<div class="max-w-2xl w-full mx-auto text-2xl">
    <!-- <div class="">
        Entered Number is: {enteredNumber}
    </div>
    {#if numberIsHigh}
        <div class="bg-green-500 text-white p-2 rounded-md">Number is high</div>
    {/if} -->

    {#if isLoggedIn == false}
        <button class="bg-green-400 text-white p-2" onclick={showForm}>
            Login
        </button>
    {:else}
        <button onclick={logout} class="bg-red-400 text-white p-2">
            Logout
        </button>
    {/if}

    {#if isLoggedIn == false && showLoginForm == true}
        <div class="">
            <input
                type="text"
                class="bg-gray-200"
                bind:value={enteredUsername}
            />
            <button onclick={checkLogin}>login</button>
        </div>
    {/if}
</div>
