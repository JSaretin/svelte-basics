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
	<!-- <a href="/calculator"> Calculator</a> -->
	<a href="/test"> Test</a>
	<!-- <a href="/test-precious"> Test Precious</a>
	<a href="/test-christian"> Test Christian</a> -->
	<a href="/conditional2"> Home Fun</a>
	<a href="/loop">Loop</a>
	<a href="/loops">Loop2</a>
	<a href="/auth-loop">Auth Loop</a>
	<!-- <a href="/conditional-precious"> Conditional Precious</a>
	<a href="/condition-test"> Condition Test</a> -->
</div>

{@render children()}
