<script lang="ts">
  // Basics
  import Button from "./components/Button.svelte";
  const src = "src/assets/svelte.svg";
  const htmlContent = `This is html content <b>Bold Text</b> <i>Italic Text</i>; `;
  // Reactivity
  let count = $state(0);

  const increment = () => {
    count += 1;
  };

  let numbers = $state([1, 2, 3, 4, 5]);
  let total = $derived(numbers.reduce((a, b) => a + b, 0));

  const addNumber = () => {
    numbers[numbers.length] = numbers.length + 1;
  };

  $inspect(numbers).with(console.trace)
</script>

<img {src} alt="svelte logo" />
<p class="hello">Hello Svelte!</p>
<Button text="Custom Button Text" />
<p>{@html htmlContent}</p>

<button onclick={increment}>Count: {count}</button>

<p>{numbers.join(" + ")} = {total}</p>
<button onclick={addNumber}>Add Number</button>

<style>
  .hello {
    color: red;
    font-weight: 800;
    font-size: 64px;
  }
</style>
