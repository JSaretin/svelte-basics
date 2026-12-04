<!-- functionality -->
<script lang="ts">
    let userIsLoggedIn = $state(false);
    let showFrom = $state(false);

    // create a function that set userIsLoggedIn to true if the typed username is
    // "Jsaretin" and password is "1234567890"
    function displayform() {
        showFrom = true;
    }
    let Username = $state("");
    let Password = $state("");

    function checkuserIsLoggedIn() {
        if (Username == "Jsaretin" && Password == "1234567890") {
            userIsLoggedIn = true;
        }
    }
    function userLoggedOut() {
        userIsLoggedIn = false;
        showFrom = false;
        Username = "";
        Password = "";
    }

    let name = $state("John Osaretin");

    let showEditName = $state(false);

    function enableEditName() {
        showEditName = true;
    }

    function saveName() {
        showEditName = false;
    }

    // Variable
    // condition
    // loop
    // function

    let users: string[] = $state([
        "John Osaretin",
        "Precious John",
        "Kanu Christian",
        "Marry Jane",
        "John Osaretin",
        "Precious John",
        "Precious John",
        "Precious John",
        "Precious John",
        "Ada Mike",
        "John",
        "Osaretin",
    ]);

    let enteredName = $state("");
    function checkForUserWithCridentials() {
        for (let user of users) {
            if (user == enteredName) {
                userIsLoggedIn = true;
            }
        }
    }

    let showListOfUser = $state(false);

    function allowshowListOfUser() {
        showListOfUser = true;
    }

    let showNameInput = $state(false);

    function toggleShowName() {
        showNameInput = true;
    }
</script>

<!-- Display -->
<div class="max-w-2xl w-full mx-auto text-2xl">
    {#if showListOfUser}
        {#each users as user}
            {#if user == "John Osaretin"}
                <div class="text-red-700">
                    {user}
                </div>
            {:else if user == "Precious John"}
                <div class="text-blue-700">
                    {user}
                </div>
            {:else}
                <div class="text-green-400">
                    {user}
                </div>
            {/if}
        {/each}
        <button class="text-sm p-2 rounded-md bg-red-600"> hide user </button>
    {:else}
        <button
            onclick={allowshowListOfUser}
            class="text-sm p-2 rounded-md bg-green-600"
        >
            show users
        </button>
    {/if}

    {#if userIsLoggedIn}
        <div class="p-4 rounded-md bg-gray-500">
            <div class="w-40 h-40 rounded-full bg-gray-900 mx-auto"></div>

            <div
                class="mx-auto flex flex-col justify-center align-middle place-items-center mt-10"
            >
                {#if showEditName == false}
                    <h1>
                        {name}
                        <button
                            onclick={enableEditName}
                            class="bg-blue-400 text-sm p-1 text-white"
                        >
                            edit
                        </button>
                    </h1>
                {:else}
                    <div class="flex">
                        <input
                            bind:value={name}
                            type="text"
                            class="bg-gray-200"
                        />
                        <button
                            onclick={saveName}
                            class="bg-blue-400 text-sm p-1 text-white"
                        >
                            Save
                        </button>
                    </div>
                {/if}

                <p>@jsaretin</p>
            </div>
            <div class="mt-10">
                <!-- when the logout button is click, call a function that set userIsLoggedIn to false -->
                <button
                    onclick={userLoggedOut}
                    class="bg-red-600 p-2 rounded-md text-sm"
                >
                    logout
                </button>
            </div>
        </div>
    {:else}
        <div class="">
            <!-- when user click this button, call a fuction that will display the login  form -->
            <button
                onclick={displayform}
                class="bg-blue-600 p-2 rounded-md text-sm"
            >
                login
            </button>
        </div>

        {#if showFrom}
            <div class=" flex flex-col gap-4 mt-10">
                <div class="">
                    Username
                    <input
                        type="text"
                        class="bg-gray-200"
                        bind:value={Username}
                    />
                </div>
                <div class="">
                    Password
                    <input
                        type="password"
                        class="bg-gray-200"
                        bind:value={Password}
                    />
                </div>

                <!-- when  user click this button, call a function that will authenticate the user-->
                <button
                    onclick={checkuserIsLoggedIn}
                    class="bg-blue-600 p-2 w-fit rounded-md text-sm"
                >
                    authenticate
                </button>
            </div>
        {/if}
    {/if}
</div>

<div class="mt-20">
    <!-- when user click this button, call a fuction that will display the login  form -->
    <button onclick={toggleShowName} class="bg-blue-400 p-2 rounded-md text-sm">
        show name input
    </button>

    {#if showNameInput}
        <div class="mt-10 flex flex-col">
            Name
            <input
                type="text"
                class="bg-gray-200 p-2"
                bind:value={enteredName}
            />
        </div>

        <!-- when  user click this button, call a function that will authenticate the user-->
        <button
            onclick={checkForUserWithCridentials}
            class="bg-blue-600 p-2 w-fit rounded-md text-sm"
        >
            check name
        </button>
    {/if}
</div>
