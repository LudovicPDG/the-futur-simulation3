<script lang="ts">
  import Header from './lib/Header.svelte';
  import Footer from './lib/Footer.svelte';
  import Background from './lib/Background.svelte';
</script>

<div class="app">
  <Header />
  <Background>
    <!-- Future simulation content goes here. -->
  </Background>
  <Footer />
</div>

<style>
  .app {
    display: flex;
    flex-direction: column;
    height: 100vh;
    height: 100dvh;
    overflow: hidden;
    background: #07070b;
    color: #e6e6ef;
  }
</style>
