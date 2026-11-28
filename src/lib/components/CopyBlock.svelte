<script lang="ts">
	/**
	 * A shell snippet shown as a real code block, with the command one click
	 * from the clipboard. Only the command is copied — the `$` prompt is drawn
	 * separately and never part of the text.
	 */
	type Props = {
		/** Exactly what lands in the clipboard. */
		code: string;
		/** Title in the block's header, e.g. `installer script`. */
		label?: string;
		/** Small caption under the block, e.g. the platforms it covers. */
		note?: string;
		class?: string;
	};

	let { code, label = 'shell', note, class: className = '' }: Props = $props();

	let copied = $state(false);
	let timer: ReturnType<typeof setTimeout>;

	async function copy() {
		try {
			await navigator.clipboard.writeText(code);
		} catch {
			return;
		}
		copied = true;
		clearTimeout(timer);
		timer = setTimeout(() => (copied = false), 1600);
	}
</script>

<div class="panel overflow-hidden {className}">
	<div
		class="flex items-center gap-2 border-b border-line px-3 py-1.5 font-mono text-2xs text-fog-dim"
	>
		<span class="text-gold-soft">{label}</span>
		<button
			type="button"
			onclick={copy}
			title="Copy “{code}”"
			aria-label="Copy the command to the clipboard"
			class="ml-auto shrink-0 pl-2 tracking-[0.14em] uppercase transition-colors {copied
				? 'text-jade'
				: 'text-fog-dim hover:text-gold'}"
		>
			{copied ? 'copied' : 'copy'}
		</button>
	</div>

	<pre
		class="overflow-x-auto px-4 py-3 font-mono text-[11.5px] leading-relaxed whitespace-pre-wrap text-chalk"><code><span
				class="text-gold/70 select-none"
				aria-hidden="true">$ </span>{code}</code></pre>

	{#if note}
		<p
			class="flex items-center gap-2 border-t border-line px-4 py-2 font-mono text-2xs tracking-[0.1em] text-fog-dim uppercase"
		>
			<span class="text-jade" aria-hidden="true">✓</span>
			<span>{note}</span>
		</p>
	{/if}
</div>
