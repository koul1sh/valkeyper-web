<script>
  import Hero from "./lib/Hero.svelte";
  import Features from "./lib/Features.svelte";
  import Commands from "./lib/Commands.svelte";
  import QuickStart from "./lib/QuickStart.svelte";
  import Footer from "./lib/Footer.svelte";
</script>

<main>
  <Hero />
  <Features />
  <Commands />
  <QuickStart />
  <Footer />
</main>

<style>
  main {
    min-height: 100vh;
  }
</style>
