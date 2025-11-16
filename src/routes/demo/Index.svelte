<script lang="ts">
	import Button from './Button.svelte';
	import ButtonTW from './ButtonTW.svelte';
	import ButtonReset from './ButtonReset.svelte';
	import ButtonResetTW from './ButtonResetTW.svelte';
</script>

<main>
	<h1>styled button</h1>
	<button>Pico Styled Button</button>

	<h1>tailwind enhanced</h1>
	<button class="rounded-full">Tailwind Styled Button</button>

	<h1>SFC</h1>
	<Button></Button>

	<h1>SFC w/ reset</h1>
	<ButtonReset></ButtonReset>

	<h1>SFC w/ tailwind</h1>
	<ButtonTW></ButtonTW>

	<h1>SFC w/ reset w/ tailwind</h1>
	<ButtonResetTW></ButtonResetTW>
</main>
