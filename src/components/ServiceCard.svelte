<script lang="ts">
    const { index } = $props()
</script>

<div
    class="w-[256px] h-96 bg-cover bg-center hover:scale-[1.05] transition-all"
    style="background-image: url('https://picsum.photos/512/1024?random={index}');"
>
    <div
        class="h-full w-full flex flex-col-reverse bg-linear-to-b from-transparent to-black/35"
    >
        <div class="w-full h-20 flex items-center justify-between p-2">
            <div class="flex flex-col text-sm text-white">
                <p class="underline font-bold">@username</p>
                <p class="font-bold text-[14px]">Service Name</p>
                <p>Rs. X/hour</p>
            </div>

            <button class="bg-white font-bold px-6 py-1 text-sm"> View </button>
        </div>
    </div>
</div>

<style scoped>
</style>
