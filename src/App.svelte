<script>
  import svelteLogo from './assets/svelte.svg'
  import viteLogo from '/vite.svg'
  import Counter from './lib/Counter.svelte'
 
  const API_URL = "https://kbeauty.rs/"

  //https://kbeauty.rs/wp-content/uploads/2026/01/Im-from-rice-tonerrice-mask-1-300x300.png
  

  const load = async () => {
	// const res = await fetch(`${API_URL}/wp-json/wc/store/v1/products`);
	const res = await fetch('http://kbeauty.rs/wp-content/uploads/2026/01/Im-from-rice-tonerrice-mask-1-300x300.png');
	const data = await res.json();
  console.log(data) 
	return { data };
};


</script>

<main>
  <div>
    <a href="https://vite.dev" target="_blank" rel="noreferrer">
      <img src={viteLogo} class="logo" alt="Vite Logo" />
    </a>
    <a href="https://svelte.dev" target="_blank" rel="noreferrer">
      <img src={svelteLogo} class="logo svelte" alt="Svelte Logo" />
    </a>
  </div>
  <h1>Vite + Svelte</h1>

  {#await load()}
    
  <div class="card">
    <Counter />
  </div>
  {/await}

  <p>
    Check out <a href="https://github.com/sveltejs/kit#readme" target="_blank" rel="noreferrer">SvelteKit</a>, the official Svelte app framework powered by Vite!
  </p>

  <p class="read-the-docs">
    Click on the Vite and Svelte logos to learn more
  </p>
</main>

<style>
  .logo {
    height: 6em;
    padding: 1.5em;
    will-change: filter;
    transition: filter 300ms;
  }
  .logo:hover {
    filter: drop-shadow(0 0 2em #646cffaa);
  }
  .logo.svelte:hover {
    filter: drop-shadow(0 0 2em #ff3e00aa);
  }
  .read-the-docs {
    color: #888;
  }
</style>
