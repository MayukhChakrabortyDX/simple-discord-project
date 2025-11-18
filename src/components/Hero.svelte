<script lang="ts">
    import { Search } from "lucide-svelte";
</script>

<div
    class="hero h-[500px] w-full bg-center bg-cover flex flex-col justify-center items-center"
>
    <div class="h-[60px] flex justify-between items-center w-full text-white px-8">
        <p class="text-xl font-bold">Company Name</p>
        <div class="h-min flex gap-8 text-sm">
            <a href="">About Us</a><a href="">Login</a><a href="">Sign Up</a><a
                href="">Become Partner</a
            >
        </div>
    </div>

    <div
        class="grow w-full flex flex-col items-center justify-center gap-[50px]"
    >
        <h1 class="text-5xl text-white">Community Service Aggregator</h1>
        <div
            class="w-[456px] h-[50px] bg-white flex flex-row justify-center items-center"
        >
            <input
                type="text"
                class="grow px-4 outline-none border-none"
                placeholder="Search Services"
            />

            <button
                class="aspect-square h-full flex items-center justify-center"
            >
                <Search strokeWidth={1.25} />
            </button>
        </div>
    </div>
</div>

<style scoped>
    .hero {
        background-image: url("https://images.unsplash.com/photo-1668450433152-e56d7e8fe4ee?q=80&w=1064&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D");
    }
</style>
