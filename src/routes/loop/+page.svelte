<script lang="ts">
    // Functionality

    function getUser(accountNumber: number) {
        return {
            name: "",
        };
    }

    interface NextOfKin {
        name: string;
        relationship: string;
        phoneNumber: string;
    }

    interface Residence {
        address: string;
        localGov: string;
    }

    interface User {
        name: string;
        age: number;
        phoneNumber: string;
        nextOfKin: NextOfKin;
        residence: Residence;
    }

    let users: User[] = $state([
        {
            name: "John Osaretin",
            age: 18,
            phoneNumber: "09134789078",
            nextOfKin: {
                name: "Beauty Osaretin",
                phoneNumber: "09134789078",
                relationship: "Wife",
            },
            residence: {
                address: "Edo State",
                localGov: "Egor",
            },
        },
        {
            name: "Kanu Precious",
            age: 18,
            phoneNumber: "07034789078",
            nextOfKin: {
                name: "Christian Mike",
                phoneNumber: "09134789078",
                relationship: "Friend",
            },
            residence: {
                address: "Lagos State",
                localGov: "Egor",
            },
        },
    ]);

    

    let providedInfo: User = $state({
        name: "John Osaretin",
        age: 18,
        phoneNumber: "09134789078",
        nextOfKin: {
            name: "Beauty Osaretin",
            phoneNumber: "09134789078",
            relationship: "Wife",
            // school: {
            //     address: ""
            //     location: {
            //         state: ""
            //     }
            // }
        },
        residence: {
            address: "Edo State",
            localGov: "Egor",
        },
    });

    function createAccount() {
        users = [...users, { ...providedInfo }];

        // providedInfo.name = "";
        // providedInfo.age = 18;
        // providedInfo.phoneNumber = "";
        wantToCreateAccount = false;
    }


    // let names = ["John", "Mike"]

    // names = ["Precious", ...names]

    let wantToCreateAccount = $state(false);

    function showOpenAccount() {
        wantToCreateAccount = true;
    }

    let enteredName = $state("");

    let showReslt = $state(false);
    let result: User | undefined = $state(undefined);

    function searchForUser() {
        for (const user of users) {
            if (enteredName == user.name) {
                result = user;
            }
        }

        showReslt = true;
    }

    function clearResult() {
        enteredName = "";
        showReslt = false;
    }


    // let newProvide = {...providedInfo};

    // (...providedInfo)
</script>

<!-- Anything out "<script></script>" is displayed to the user -->

<!-- <div class="">
    Users

    {#each users as user}
        <div class="">
            {user.name}
        </div>
    {/each}
</div> -->

<div class="mx-auto max-w-md w-full p-4 text-3xl">
    {#if wantToCreateAccount}
        <div class="">
            User Info
            <label class="flex flex-col mt-6">
                Full Name
                <input
                    bind:value={providedInfo.name}
                    class="bg-gray-200"
                    type="text"
                />
            </label>
            <label class="flex flex-col">
                Age
                <input
                    bind:value={providedInfo.age}
                    class="bg-gray-200"
                    type="number"
                />
            </label>
            <label class="flex flex-col">
                Phone Number
                <input
                    bind:value={providedInfo.phoneNumber}
                    class="bg-gray-200"
                    type="text"
                />
            </label>
        </div>

        <div class="mt-10">
            Next Of Kin
            <label class="flex flex-col mt-6">
                Full Name
                <input
                    bind:value={providedInfo.nextOfKin.name}
                    class="bg-gray-200"
                    type="text"
                />
            </label>

            <label class="flex flex-col">
                Phone Number
                <input
                    bind:value={providedInfo.nextOfKin.phoneNumber}
                    class="bg-gray-200"
                    type="text"
                />
            </label>
            <label class="flex flex-col">
                Relationship
                <input
                    bind:value={providedInfo.nextOfKin.relationship}
                    class="bg-gray-200"
                    type="text"
                />
            </label>
        </div>
        <div class="mt-10">
            Residence
            <label class="flex flex-col mt-6">
                Address
                <input
                    bind:value={providedInfo.residence.address}
                    class="bg-gray-200"
                    type="text"
                />
            </label>
            <label class="flex flex-col">
                Local Gov
                <input
                    bind:value={providedInfo.residence.localGov}
                    class="bg-gray-200"
                    type="text"
                />
            </label>
        </div>

        <button
            onclick={createAccount}
            class="bg-blue-600 p-2 rounded-md text-white mt-10"
        >
            Create Account
        </button>
    {:else}
        <div class="">
            <button class="bg-green-600 p-1" onclick={showOpenAccount}>
                open an account
            </button>
        </div>
        {#if showReslt}
            {#if result == undefined}
                User not found
            {:else}
                <div class="mt-10">
                    Info
                    <div class="">
                        {result.name}
                    </div>
                    <div class="">
                        {result.age}
                    </div>
                    <div class="">
                        {result.phoneNumber}
                    </div>
                </div>
                <div class="mt-10">
                    Next Of Kin
                    <div class="">
                        {result.nextOfKin.name} ({result.nextOfKin
                            .relationship})
                    </div>

                    <div class="">
                        {result.nextOfKin.phoneNumber}
                    </div>
                </div>
                <div class="mt-10">
                    Residence

                    <div class="mt-6">
                        {result.residence.address} ({result.residence.localGov})
                    </div>
                </div>
            {/if}
            <button
                onclick={clearResult}
                class="bg-blue-600 p-2 rounded-md text-white mt-10"
            >
                Go back
            </button>
        {:else}
            <div class="">
                <label class="flex flex-col mt-6">
                    Account Name
                    <input
                        bind:value={enteredName}
                        class="bg-gray-200"
                        type="text"
                    />
                </label>
                <button
                    onclick={searchForUser}
                    class="bg-blue-600 p-2 rounded-md text-white mt-10"
                >
                    Find Account
                </button>
            </div>
        {/if}
    {/if}
</div>
