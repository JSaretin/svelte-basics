<script lang="ts">
	import "./layout.css";
	import favicon from "#lib/assets/favicon.svg";
	import type { LayoutProps } from "./$types";

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<div class="mb-20 text-xl text-blue-700 flex gap-10">
	<a href="/"> Home</a>
	<a href="/calculator"> Calculator</a>
	<a href="/test"> Test</a>
</div>

{@render children()}
