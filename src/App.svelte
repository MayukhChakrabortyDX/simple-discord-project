<script lang="ts">
    import Hero from "./components/Hero.svelte";
    import ServiceCard from "./components/ServiceCard.svelte";


</script>

<Hero />

<p class="pt-16 text-3xl font-semibold w-full text-center">Popular Services</p>

<div class="w-full flex flex-wrap gap-8 px-24 pt-16">
  {#each [0, 1, 2,3 ,4, 5, 6, 7, 8, 9, 10, 11] as i}
    <ServiceCard index={i} />
  {/each}
</div>