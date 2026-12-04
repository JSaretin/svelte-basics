<!-- functionality -->
<script lang="ts">
    let userIsLoggedIn = $state(false);
    let showFrom = $state(false);

    // create a function that set userIsLoggedIn to true if the typed username is
    // "Jsaretin" and password is "1234567890"
    function displayform() {
        showFrom = true;
    }
    let Username = $state("")
    let Password = $state("")
    
    function checkuserIsLoggedIn() {
        if (Username == "Jsaretin" && Password == "1234567890"){
           userIsLoggedIn = true; 
        }
    }
    function userLoggedOut(){
     userIsLoggedIn = false;
     showFrom = false;
     Username = ""
     Password = ""   
    }

    let name = $state("John Osaretin");

    let showEditName = $state(false);

    function enableEditName() {
        showEditName = true;
    }

    function saveName() {
        showEditName = false;
    }
</script>

<!-- Display -->
<div class="max-w-2xl w-full mx-auto text-2xl">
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
                            >edit</button
                        >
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
                            >Save</button
                        >
                    </div>
                {/if}

                <p>@jsaretin</p>
            </div>
            <div class="mt-10">
                <!-- when the logout button is click, call a function that set userIsLoggedIn to false -->
                <button onclick={userLoggedOut} class="bg-red-600 p-2 rounded-md text-sm">logout</button
                >
            </div>
        </div>
    {:else}
        <div class="">
            <!-- when user click this button, call a fuction that will display the login  form -->
            <button onclick={displayform} class="bg-blue-600 p-2 rounded-md text-sm">login</button>
        </div>

        {#if showFrom}
            <div class=" flex flex-col gap-4 mt-10">
                <div class="">
                    Username
                    <input type="text" class="bg-gray-200"bind:value={Username} />
                </div>
                <div class="">
                    Password
                    <input type="password" class="bg-gray-200"bind:value={Password} />
                </div>

                <!-- when  user click this button, call a function that will authenticate the user-->
                <button onclick={checkuserIsLoggedIn} class="bg-blue-600 p-2 w-fit rounded-md text-sm"
                    >authenticate</button
                >
            </div>
        {/if}
    {/if}
</div>
